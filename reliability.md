# Reliability

## Bound calls and retries

- Bound one attempt with a timeout and the request with a deadline.
- Keep inner limits shorter: `dependency < attempt < outbound < request deadline`.
- Retry only transient failures (`429`, `5xx`, timeouts) and only idempotent work.
- Cap attempts and add backoff with jitter.
```ts
const res = await pRetry(() => fetch("https://payments.example.com/charge", { method: "POST", body, signal: AbortSignal.timeout(2_000) })
  .then((r) => { if (r.status === 429 || r.status >= 500) throw new Error(`retry ${r.status}`); return r; }),
  { retries: 2, minTimeout: 100, maxTimeout: 500, randomize: true });
```
- Test retries by attempt count, reset count, and cancellation during backoff, not exact delays.
- Open a circuit breaker after repeated failures; fail fast during cooldown and let one probe test recovery.
```ts
const breaker = new CircuitBreaker(charge, { timeout: 500, errorThresholdPercentage: 50, resetTimeout: 30_000 });
```
- Reuse outbound connections through a keep-alive pool; fresh HTTPS connections pay DNS, TCP, and TLS setup.
- Cap queues and concurrency, and shed low-priority work when full; unbounded backlogs turn overload into timeouts.
- Queue waiters by count and wait time, then shed with `503` and `Retry-After`; keep the wait inside the deadline.
```ts
if (waiting >= MAX_WAITING) res.status(503).set("Retry-After", "1").end();
```
- Share a concurrency cap across replicas with leases expiring after the request deadline.
- Remove each lease in `finally`; a crashed process frees its slot on expiry.
```ts
const lease = crypto.randomUUID();
await redis.zAdd("inflight", { score: Date.now() + LEASE_MS, value: lease });
try { return await handle(req, res); } finally { await redis.zRem("inflight", lease); }
```
- When the shared limiter store is down, fall back to an in-process limit, not unlimited.
- Isolate each dependency with a dedicated connection pool or worker limit.
- Cap retries at one layer; multiplied retries outlive deadlines and amplify outages.
- Propagate one cancellation token end to end; a deadline without cancellation abandons work.
```ts
const controller = new AbortController();
req.on("close", () => controller.abort());
```
- Register exception handling outside the timeout middleware so expired requests map to `504`.
```ts
if (err instanceof TimeoutError) return res.status(504).json({ code: "timeout" });
return res.status(500).json({ code: "internal_error" });
```

## Deliver jobs from an outbox

- Write the domain change and outbox row in one transaction; the worker delivers later.
```ts
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({ data: input });
  await tx.outbox.create({ data: { aggregateId: order.id, event: "order.created", payload: { orderId: order.id } } });
});
```
- Claim pending rows with `FOR UPDATE SKIP LOCKED`.
```sql
UPDATE outbox SET state = 'sending', lease_until = now() + interval '30 seconds', fence = fence + 1
WHERE id = (SELECT id FROM outbox WHERE state = 'pending' AND available_at <= now()
  ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED)
RETURNING id, fence, payload;
```
- Assume at-least-once delivery; exactly-once behavior needs receiver idempotency.
```ts
await prisma.processedMessage.createMany({ data: [{ messageId: message.id }], skipDuplicates: true });
```
- For long sends, commit a short lease and monotonic fence before the call.
- Check fence and expiry in the same `UPDATE ... WHERE`, never a separate app check.
```sql
UPDATE outbox SET state = 'sent' WHERE id = $1 AND fence = $2 AND lease_until > now();
```
- Apply the fence to failure accounting and dead-letter moves; stale workers must not modify rows.
```ts
const failed = await prisma.outbox.updateMany({
  where: { id, fence, state: "sending", leaseUntil: { gt: new Date() } }, data: { attempts: { increment: 1 }, state: "pending" },
});
if (failed.count === 0) return; // stale worker cannot record failure or move to dead-letter
```
- Use database time and a database sequence for expiry and fences, never app clocks or GUIDs.
```sql
SELECT nextval('outbox_fence_seq');
SELECT now() + interval '30 seconds' AS lease_until;
```
- Set the lease longer than the slowest send; too short duplicates, too long slows recovery.
- Move a message to dead-letter after max attempts; never retry a poison message forever.
```ts
if (attempts >= MAX_ATTEMPTS) await prisma.$transaction([
  prisma.outbox.update({ where: { id }, data: { state: "dead_letter" } }),
  prisma.deadLetter.create({ data: { originalId: id, payload } }),
]);
```
- Replay in one transaction: reinsert into outbox and delete the dead-letter row together.
```ts
await prisma.$transaction([
  prisma.outbox.create({ data: { aggregateId, event, payload } }),
  prisma.deadLetter.delete({ where: { id: deadLetterId } }),
]);
```
- Alert on the age of the oldest pending message, not queue size.
```sql
SELECT max(now() - created_at) AS oldest_pending_age FROM outbox WHERE state = 'pending';
```
- Persist `traceparent` on async work rows to keep one trace across request and delivery.
```ts
const carrier: Record<string, string> = {};
propagation.inject(context.active(), carrier);
await prisma.outbox.create({ data: { aggregateId, event, payload, traceparent: carrier.traceparent } });
```

## Schedule failure drills

- Put dependency failure modes on a recurring CI schedule with a manual trigger.
```yaml
on:
  schedule: [{ cron: "41 4 * * 1" }]
  workflow_dispatch: {}
```
- Abort a drill when baseline health already fails.
- Drill database loss and a blackholed dependency separately.
- Assert liveness stays up, readiness follows breaker state, recovery closes the breaker, and hung calls return `504`.
- Treat failed recovery as failure; record date, trigger, result, and next review.
