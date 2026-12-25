# Reliability

## Bound calls and retries

- Bound one attempt with a timeout and the whole request with a deadline.
- Keep inner limits shorter than outer ones: `dependency timeout < attempt timeout < outbound total < request deadline`.
- Retry only transient failures (timeouts, `429`, `5xx`) and only idempotent work.
```ts
const res = await pRetry(() => fetch("https://payments.example.com/charge", { method: "POST", body, signal: AbortSignal.timeout(2_000) })
  .then((r) => { if (r.status === 429 || r.status >= 500) throw new Error(`retry ${r.status}`); return r; }),
  { retries: 2, minTimeout: 100, maxTimeout: 500, randomize: true });
```
- Cap attempts and add backoff with jitter.
- Test retry behavior by attempt count, reset callback count, and cancellation during backoff; do not assert exact wall-clock delays, since a timing-only change can survive without a real correctness gap.
- Open a circuit breaker after repeated failures, fail fast during cooldown, and let one probe through to test recovery.
```ts
const breaker = new CircuitBreaker(charge, { timeout: 500, errorThresholdPercentage: 50, resetTimeout: 30_000 });
```
- Reuse outbound connections through a keep-alive pool.
- A fresh HTTPS connection pays DNS, TCP, and TLS setup before the first request, so per-call clients multiply latency and sockets.
- Cap queues and concurrency, and shed low-priority work when full.
- An unbounded backlog grows memory and turns overload into timeouts.
- When capacity is full, let requests wait only in a queue bounded by waiter count and wait time, then shed with `503`.
```ts
if (waiting >= MAX_WAITING) res.status(503).set("Retry-After", "1").end();
```
- Keep the wait inside the request deadline.
- When replicas share a concurrency cap, hold each admitted slot as a lease with an expiry longer than the request deadline, and remove it in `finally`.
```ts
const lease = crypto.randomUUID();
await redis.zAdd("inflight", { score: Date.now() + LEASE_MS, value: lease });
try { return await handle(req, res); } finally { await redis.zRem("inflight", lease); }
```
- A crashed process frees its slot on lease expiry.
- When the shared limiter store is unavailable, fall back to an in-process limit instead of failing open to unlimited.
- Document that each replica enforces the full limit until the store returns.
- Isolate each dependency with a dedicated connection pool or worker limit; one slow dependency can then exhaust only its share of capacity.
- Cap retries at one layer.
- Retries that multiply across client, gateway, and service outlive deadlines and amplify outages.
- Propagate one cancellation token end to end.
```ts
const controller = new AbortController();
req.on("close", () => controller.abort());
```
- A deadline without cancellation abandons work without stopping it.
- Register exception handling outside the timeout middleware so expired requests map to `504`.
```ts
if (err instanceof TimeoutError) return res.status(504).json({ code: "timeout" });
return res.status(500).json({ code: "internal_error" });
```

## Deliver jobs from an outbox

- Write the domain change and the outbox row in one database transaction; let the worker deliver it later.
```ts
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({ data: input });
  await tx.outbox.create({ data: { aggregateId: order.id, event: "order.created", payload: { orderId: order.id } } });
});
```
- Claim pending rows with `FOR UPDATE SKIP LOCKED` so workers take distinct rows without blocking each other.
```sql
UPDATE outbox SET state = 'sending', lease_until = now() + interval '30 seconds', fence = fence + 1
WHERE id = (SELECT id FROM outbox WHERE state = 'pending' AND available_at <= now()
  ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED)
RETURNING id, fence, payload;
```
- Assume at-least-once delivery: a crash between send and mark duplicates the message.
- Exactly-once behavior needs receiver idempotency.
```ts
await prisma.processedMessage.createMany({ data: [{ messageId: message.id }], skipDuplicates: true });
```
- For long sends, commit a short lease and a monotonic fence before the external call.
- Check fence and expiry in the same `UPDATE ... WHERE`, never in a separate application check; another worker can claim the row in between.
```sql
UPDATE outbox SET state = 'sent' WHERE id = $1 AND fence = $2 AND lease_until > now();
```
- Apply the fence to failure accounting and dead-letter moves.
- A stale worker must not modify a row it no longer owns.
```ts
const failed = await prisma.outbox.updateMany({
  where: { id, fence, state: "sending", leaseUntil: { gt: new Date() } }, data: { attempts: { increment: 1 }, state: "pending" },
});
if (failed.count === 0) return; // stale worker cannot record failure or move to dead-letter
```
- Use database time and a database sequence for expiry and fences, never application clocks or GUIDs.
```sql
SELECT nextval('outbox_fence_seq');
SELECT now() + interval '30 seconds' AS lease_until;
```
- Set the lease longer than the slowest send.
- Too short a lease duplicates work.
- Too long a lease slows crash recovery.
- Move a message to a dead-letter table after max attempts.
- Never retry a poison message forever.
```ts
if (attempts >= MAX_ATTEMPTS) await prisma.$transaction([
  prisma.outbox.update({ where: { id }, data: { state: "dead_letter" } }),
  prisma.deadLetter.create({ data: { originalId: id, payload } }),
]);
```
- Replay in one transaction: reinsert into the outbox and delete the dead-letter row together.
```ts
await prisma.$transaction([
  prisma.outbox.create({ data: { aggregateId, event, payload } }),
  prisma.deadLetter.delete({ where: { id: deadLetterId } }),
]);
```
- Alert on the age of the oldest pending message, not queue size; a small queue with one old row is still stalled.
```sql
SELECT max(now() - created_at) AS oldest_pending_age FROM outbox WHERE state = 'pending';
```
- Persist `traceparent` on async work rows and start the worker activity with that parent to keep one trace across request and delivery.
```ts
const carrier: Record<string, string> = {};
propagation.inject(context.active(), carrier);
await prisma.outbox.create({ data: { aggregateId, event, payload, traceparent: carrier.traceparent } });
```

## Schedule failure drills

- Put the dependency failure modes a service must survive on a recurring CI schedule with a manual trigger.
```yaml
on:
  schedule: [{ cron: "41 4 * * 1" }]
  workflow_dispatch: {}
```
- Abort a drill when baseline health already fails.
- Drill database loss and a blackholed dependency separately.
- Assert liveness stays up, readiness flips with breaker state, recovery closes the breaker, and a hung call returns `504` inside the deadline.
- Treat a failed recovery as a failure, not a reason to lengthen waits; record each run with date, trigger, result, and the next review.
