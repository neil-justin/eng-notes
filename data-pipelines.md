# Data pipelines

## Recompute batch partitions

- Make a batch job idempotent per partition: replace only the target day inside one transaction so a rerun never leaves partial output.
```sql
BEGIN;
DELETE FROM daily_sales WHERE day = $1::date;
INSERT INTO daily_sales (day, total_cents, order_count)
SELECT $1::date, sum(total_cents), count(*)
FROM orders
WHERE created_at >= $1::timestamptz AND created_at < $1::timestamptz + interval '1 day'
  AND status = 'paid'
GROUP BY 1;
COMMIT;
```
- Bound batch input by time or key range, run it through a workflow scheduler, and sample hot keys before scaling; large shuffles and skewed keys cost more than the compute.

## Consume streams idempotently

- Commit consumer offsets only after the state change is durable, and dedupe by event ID so redelivery is harmless.
```ts
const OrderEvent = z.object({ id: z.string(), orderId: z.string(), occurredAt: z.coerce.date() });

async function applyOnce(raw: string) {
  const event = OrderEvent.parse(JSON.parse(raw));
  await prisma.$transaction(async (tx) => {
    await tx.processedEvent.create({ data: { eventId: event.id } });
    await tx.order.update({ where: { id: BigInt(event.orderId) }, data: { status: "paid" } });
  }).catch((error) => {
    if (!(error instanceof Prisma.PrismaClientKnownRequestError && error.code === "P2002")) throw error;
  });
}
```
```ts
await consumer.subscribe({ topic: "orders", fromBeginning: true });
await consumer.run({
  eachBatchAutoResolve: false,
  eachBatch: async ({ batch, resolveOffset, heartbeat }) => {
    for (const message of batch.messages) {
      if (message.value) await applyOnce(message.value.toString());
      resolveOffset(message.offset);
      await heartbeat();
    }
  },
});
```

## Window on event time

- Window by the event's timestamp rather than arrival time, and decide explicitly whether late events update the window or go to a side output.
```sql
SELECT date_trunc('minute', occurred_at) AS window_start, count(*) AS order_events
FROM order_events
WHERE occurred_at >= $1::timestamptz AND occurred_at < $2::timestamptz
GROUP BY 1 ORDER BY 1;
```
- Key events by the entity you join on; events with the same key belong in the same partition, and there is no global ordering across partitions.

## Rebuild derived views

- Treat search indexes, caches, and analytics tables as derived views fed from a log; rebuild a view after a bug instead of repairing rows by hand.
```ts
const batch = await prisma.outbox.findMany({ where: { publishedAt: null }, orderBy: { id: "asc" }, take: 100 });
for (const row of batch) {
  await search.index({ index: "orders", id: String(row.aggregateId), document: row.payload });
  await prisma.outbox.update({ where: { id: row.id }, data: { publishedAt: new Date() } });
}
```
- Preserve integrity across derived views with end-to-end request IDs and idempotent consumers; accept that a view may lag, but not that it loses or duplicates effects.
