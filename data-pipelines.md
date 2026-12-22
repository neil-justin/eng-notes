# Data pipelines

## Batch jobs

- When a batch job fails, fix the transformation and rerun it over the immutable input; do not patch partial output in place.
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
- Use batch for bounded, latency-tolerant work such as analytics, search-index builds, model training, and backfills; keep it off request and response paths.
- Before scaling a slow job, sample the key distribution: pre-aggregate, salt, or isolate hot keys to fix skew first.
```sql
SELECT key, count(*) FROM events GROUP BY key ORDER BY count(*) DESC LIMIT 20;
```
- When tuning a multi-stage job, prefer an engine that pipelines operators and keeps intermediate state in memory or local disk instead of materializing every stage.
- Keep workflow orchestration separate from computation: the scheduler owns dependencies, retries, and backfills; the batch job owns the data transformation.

## Streams

- When events must be replayable or feed several consumers, publish to a partitioned log and store consumer offsets; use queue-style brokers for task distribution where messages are deleted after acknowledgment.
- Pick the partition key for ordering: events with the same key must land in one partition; expect no global ordering across partitions.
```ts
await producer.send({ topic: "orders", messages: [{ key: String(orderId), value: JSON.stringify(event) }] });
```
- Process a batch, write output durably through an idempotent sink keyed by event ID, then commit offsets; on restart, replay from the last committed offset.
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
- Make stream state recoverable by snapshotting it or replaying the log; test recovery by killing a consumer and resuming from its checkpoint.
- Window on event timestamps, not processing timestamps; set allowed lateness or watermarks, and emit updates or retractions for late events instead of dropping them silently.
```sql
SELECT date_trunc('minute', occurred_at) AS window_start, count(*) AS order_events
FROM order_events
WHERE occurred_at >= $1::timestamptz AND occurred_at < $2::timestamptz
GROUP BY 1 ORDER BY 1;
```
- For stream joins, co-partition inputs by join key and define which version of a changing table the join uses; test late and out-of-order events.
- Apply backpressure so slow consumers slow producers or spill to durable storage; alert on consumer lag as well as broker queue depth.
```ts
if (consumerLag > MAX_LAG) consumer.pause([{ topic: "orders" }]);
```
- Use log compaction to retain the latest value per key for changelogs and state snapshots; do not use it where the full event history is required.
```bash
kafka-configs.sh --bootstrap-server kafka:9092 --alter --entity-type topics --entity-name orders --add-config cleanup.policy=compact
```

## Integration and correctness

- Pick one source of truth per fact and treat search indexes, caches, warehouses, and ML features as derived views that can be rebuilt from the log.
- Feed derived stores from change data capture or an outbox feed rather than application dual writes; consumers apply changes in order and update idempotently.
```ts
const batch = await prisma.outbox.findMany({ where: { publishedAt: null }, orderBy: { id: "asc" }, take: 100 });
for (const row of batch) {
  await search.index({ index: "orders", id: String(row.aggregateId), document: row.payload });
  await prisma.outbox.update({ where: { id: row.id }, data: { publishedAt: new Date() } });
}
```
- Treat timeliness and integrity separately: a derived view may lag, but it must not lose or corrupt data. Preserve integrity with end-to-end request IDs, idempotent writes, and replay.
- Use asynchronous constraint checks only when the business can tolerate delayed rejection or reversal; keep a synchronous guard when it cannot.
- Audit derived data by recomputing results or comparing checksums across systems; logs alone do not prove correctness.
```sql
SELECT count(*) AS rows, sum(total_cents) AS total FROM daily_sales WHERE day = $1;
SELECT count(*) AS rows, sum(total_cents) AS total FROM orders WHERE created_at::date = $1 AND status = 'paid';
```
