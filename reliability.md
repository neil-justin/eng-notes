# Reliability

## Bound calls and retries

- Bound one attempt with a timeout and the whole request with a deadline; keep inner limits shorter than outer ones: `dependency timeout < attempt timeout < outbound total < request deadline`.
```text
request deadline > outbound total > attempt timeout > dependency timeout
```
- Retry only transient failures (timeouts, `429`, `5xx`) and only idempotent work; cap attempts and add backoff with jitter.
```text
retry(work):
  if not idempotent: fail
  if failure not transient (timeout, 429, 5xx): fail
  for attempt up to cap:
    await work; on success return
    wait backoff + jitter
```
- Open a circuit breaker after repeated failures, fail fast during cooldown, and let one probe through to test recovery.
```text
circuit breaker:
  closed → open after repeated failures
  open: fail fast during cooldown
  half-open: allow one probe; close on success
```
- Propagate one cancellation token end to end; a deadline without cancellation abandons work without stopping it.
```text
on request accepted:
  create cancellation token tied to request
  pass token to every dependency call
on client disconnect: cancel token
```
- Register exception handling outside the timeout middleware so expired requests map to `504`.
```text
wrap timeout middleware inside error handler
on timeout error: return 504
on other error: return 500
```

## Deliver jobs from an outbox

- Write the domain change and the outbox row in one database transaction; let the worker deliver it later.
```text
on domain change:
  atomically:
    write domain row
    write outbox row with event payload
  worker delivers later
```
- Claim pending rows with `FOR UPDATE SKIP LOCKED` so workers take distinct rows without blocking each other.
```text
claim():
  atomically:
    select one pending available row FOR UPDATE SKIP LOCKED
    set state = sending, lease_until = now() + lease, fence += 1
  return row
```
- Assume at-least-once delivery: a crash between send and mark duplicates the message, so exactly-once behavior needs receiver idempotency.
```text
on receive message:
  dedupe by message id in receiver store
  apply effect once
```
- For long sends, commit a short lease and monotonic fence before the external call; check fence and expiry in the same `UPDATE ... WHERE`, never in a separate application check, because another worker can claim the row in between.
```text
claim: commit short lease and monotonic fence before call
on finish:
  update row where id = id and fence = fence and lease_until > now()
  if 0 rows updated: stale worker, stop
```
- Apply the fence to failure accounting and dead-letter moves too; a stale worker must not modify a row it no longer owns.
```text
on failure or dead-letter update:
  filter by id, fence, lease_until > now()
  if no row updates: stale worker, stop
```
- Use database time and a database sequence for expiry and fences, never application clocks or GUIDs.
```text
expiry ← database now() + lease
fence ← nextval(outbox_fence_seq)
never use app clock or GUID
```
- The lease must exceed the slowest send; too short duplicates work, too long slows crash recovery.
```text
lease > slowest expected send
short lease → duplicate work; long lease → slow recovery
```
- Move a message to a dead-letter table after max attempts; never retry a poison message forever.
```text
on delivery failure:
  increment attempts
  if attempts >= max_attempts: move to dead-letter
  else: schedule retry
```
- Replay in one transaction: reinsert into the outbox and delete the dead-letter row together.
```text
on replay(dead_letter):
  atomically:
    insert outbox row
    delete dead_letter row
```
- Alert on the age of the oldest pending message, not queue size; a small queue with one old row is still stalled.
```text
alert if max(now() - created_at) over pending outbox rows exceeds threshold
do not alert on queue size alone
```
- Persist `traceparent` on async work rows and start the worker activity with that parent to keep one trace across request and delivery.
```text
on request: inject traceparent into carrier; store on outbox row
on worker delivery: start activity with stored traceparent as parent
```
