# Reliability

## Bound calls and retries

- Give each request one deadline, keep dependency and attempt timeouts shorter than it, and retry only transient failures on idempotent work.
```ts
const signal = AbortSignal.timeout(2_000);
const response = await pRetry(
  () => fetch("https://payments.example.com/charge", { method: "POST", body, signal }),
  { retries: 2, minTimeout: 100, maxTimeout: 500 },
);
```
- Open a circuit breaker after repeated failures, let one probe through, and map expired requests to `504` at the boundary.
```ts
if (err instanceof TimeoutError) return res.status(504).json({ code: "timeout" });
return res.status(500).json({ code: "internal_error" });
```

## Deliver from an outbox

- Write the domain change and the outbox row in one Prisma transaction, then let a worker claim pending rows with `FOR UPDATE SKIP LOCKED`.
```ts
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({ data: input });
  await tx.outbox.create({ data: { aggregateId: order.id, event: "order.created", payload: { orderId: order.id } } });
});
```
```sql
UPDATE outbox SET state = 'sending', lease_until = now() + interval '30 seconds', fence = fence + 1
WHERE id = (SELECT id FROM outbox WHERE state = 'pending' AND available_at <= now()
  ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED)
RETURNING id, fence, payload;
```
- Commit a short lease and monotonic fence before an external send, and check both in the same update that records the result; a stale worker must never mark a row it no longer owns.
```ts
const done = await prisma.outbox.updateMany({
  where: { id, fence, state: "sending", leaseUntil: { gt: new Date() } },
  data: { state: "sent" },
});
if (done.count === 0) return; // another worker owns the row now
```
- Assume at-least-once delivery: redelivery needs receiver idempotency, and a crash between send and mark duplicates the message.
- Use database time and a sequence for expiry and fences, keep the lease above the slowest send, and move poison messages to a dead-letter table after max attempts.
- Replay outbox and dead-letter changes in one transaction, alert on the age of the oldest pending message rather than queue size, and persist `traceparent` on async rows.
