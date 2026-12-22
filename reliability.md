# Reliability

## Bound calls and retries

- Bound one attempt with a timeout and the whole request with a deadline; keep inner limits shorter than outer ones: `dependency timeout < attempt timeout < outbound total < request deadline`.
- Retry only transient failures (timeouts, `429`, `5xx`) and only idempotent work; cap attempts and add backoff with jitter.
```ts
const deadline = performance.now() + 2_000;
for (let attempt = 0; attempt < 3; attempt++) {
  const remaining = deadline - performance.now();
  if (remaining <= 0) throw new DeadlineExceeded();
  try {
    return await callWithTimeout(work, Math.min(500, remaining));
  } catch (error) {
    if (!isTransient(error) || attempt === 2) throw error;
    await sleep(backoffWithJitter(attempt));
  }
}
throw new DeadlineExceeded();
```
- Open a circuit breaker after repeated failures, fail fast during cooldown, and let one probe through to test recovery.
- Propagate one cancellation token end to end; a deadline without cancellation abandons work without stopping it.
- Register exception handling outside the timeout middleware so expired requests map to `504`.

## Deliver jobs from an outbox

- Write the domain change and the outbox row in one database transaction; let the worker deliver it later.
- Claim pending rows with `FOR UPDATE SKIP LOCKED` so workers take distinct rows without blocking each other.
```sql
UPDATE outbox
SET state = 'sending', lease_until = now() + interval '30 seconds', fence = fence + 1
WHERE id = (
  SELECT id FROM outbox
  WHERE state = 'pending' AND available_at <= now()
  ORDER BY id
  LIMIT 1
  FOR UPDATE SKIP LOCKED
)
RETURNING id, fence, payload;
```
- Assume at-least-once delivery: a crash between send and mark duplicates the message, so exactly-once behavior needs receiver idempotency.
- For long sends, commit a short lease and monotonic fence before the external call; check fence and expiry in the same `UPDATE ... WHERE`, never in a separate application check, because another worker can claim the row in between.
- Apply the fence to failure accounting and dead-letter moves too; a stale worker must not modify a row it no longer owns.
- Use database time and a database sequence for expiry and fences, never application clocks or GUIDs.
- The lease must exceed the slowest send; too short duplicates work, too long slows crash recovery.
- Move a message to a dead-letter table after max attempts; never retry a poison message forever.
- Replay in one transaction: reinsert into the outbox and delete the dead-letter row together.
- Alert on the age of the oldest pending message, not queue size; a small queue with one old row is still stalled.
- Persist `traceparent` on async work rows and start the worker activity with that parent to keep one trace across request and delivery.
