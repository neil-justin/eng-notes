# Reliability

## Timeouts, retries, breakers

- A timeout bounds one attempt; a deadline bounds the whole request, including retries.
- Layer limits shortest to longest: `dependency timeout < attempt timeout < outbound total < request deadline`.
- Retry only transient failures (timeouts, `429`, `5xx`) and only idempotent work; bound attempts and use backoff with jitter.
- Open a circuit breaker after repeated failures, fail fast during cooldown, and let one probe through to test recovery.
- Propagate one cancellation token end to end; a deadline without cancellation abandons work without stopping it.
- Register exception handling outside the timeout middleware so expired requests map to `504`.

## Transactional outbox & jobs

- Write the domain change and the outbox row in one database transaction; the worker delivers later.
- Claim pending rows with `FOR UPDATE SKIP LOCKED` so workers take distinct rows without blocking each other.
- Assume at-least-once delivery: a crash between send and mark duplicates the message, and exactly-once behavior needs receiver idempotency.
- For long sends, commit a short lease and monotonic fence before the external call; check fence and expiry in the same `UPDATE ... WHERE`.
- Never check the fence in application code before writing; another worker can claim the row in between.
- Apply that fence to failure accounting and dead-letter moves too; a stale worker must not modify a row it no longer owns.
- Use database time and a database sequence for expiry and fences, never application clocks or GUIDs.
- The lease must exceed the slowest send; too short duplicates work, too long slows crash recovery.
- Move a message to a dead-letter table after max attempts; never retry a poison message forever.
- Replay in one transaction: reinsert into the outbox and delete the dead-letter row together.
- Alert on the age of the oldest pending message, not queue size; a small queue with one old row is still stalled.
- Persist `traceparent` on async work rows and start the worker activity with that parent to keep one trace across request and delivery.
