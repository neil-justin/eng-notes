# Reliability

## Timeouts, retries, breakers

- A timeout bounds one attempt; a deadline bounds the whole request including retries.
- Make attempt timeout shorter than the deadline so a hung call fails first.
- Retry only transient failures (timeouts, `429`, `5xx`) and only idempotent work.
- Bound attempts and use backoff with jitter.
- A circuit breaker opens after repeated failures, fails fast during cooldown, then lets one probe through.
- Propagate one cancellation token end to end; a deadline without cancellation abandons work without stopping it.
- Register exception handling outside the timeout middleware so expired requests map to `504`.
- Layer limits shortest to longest: dependency timeout < attempt timeout < outbound total < request deadline.

## Transactional outbox & jobs

- Write the domain change and the outbox row in one database transaction; deliver later from a worker.
- Claim pending rows with `FOR UPDATE SKIP LOCKED` so competing workers claim distinct rows without blocking each other.
- Delivery is at-least-once: a crash between send and mark duplicates; exactly-once requires receiver idempotency.
- For long sends use a short lease and a monotonic fencing token committed before external work; check token and expiry in the same `UPDATE ... WHERE`.
- Never check lease or token in application code before writing; another worker can claim between check and write.
- Use database time and a database sequence for expiry and tokens, never application clocks or GUIDs.
- Lease must exceed the slowest send; too short duplicates work, too long slows crash recovery.
- Fencing still gives at-least-once delivery, not exactly-once.
- Move a repeatedly failing message to a dead-letter table after max attempts; never retry poison messages forever.
- Apply fenced failure accounting so a stale worker cannot park or dead-letter a row it no longer owns.
- Replay is one transaction: reinsert into the outbox and delete the dead-letter row together.
- Alert on age of the oldest pending message, not queue size; a small queue with one old row is still stalled.
- Persist `traceparent` on async work rows and start the worker activity with that parent to keep one trace across request and delivery.
