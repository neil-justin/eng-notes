# Data pipelines

## Batch jobs

- When a batch job fails, fix the transformation and rerun over the immutable input; do not patch partial output.
```sql
BEGIN;
DELETE FROM daily_sales WHERE day = $1::date;
INSERT INTO daily_sales (day, total_cents, order_count) SELECT $1::date, sum(total_cents), count(*) FROM orders WHERE created_at::date = $1 AND status = 'paid';
COMMIT;
```
- Use batch for bounded, latency-tolerant work such as analytics, index builds, model training, and backfills.
- Keep batch work off request and response paths.
- Before scaling a slow job, fix key skew with pre-aggregation, salting, or isolating hot keys.
```sql
SELECT key, count(*) FROM events GROUP BY key ORDER BY count(*) DESC LIMIT 20;
```
- Prefer engines that pipeline operators and keep intermediate state local instead of materializing every stage.
- Keep orchestration separate: the scheduler owns dependencies, retries, and backfills; the job owns transformation.

## Queues and workers

- Move slow or failure-prone side effects off the request path: validate, enqueue, and return `202` with a job ID.
```ts
const job = await jobQueue.add("process-record", { recordId: input.id });
res.status(202).json({ jobId: job.id });
```
- Use a queue when one worker handles each job; use pub/sub when every subscriber needs its own copy of an event.
- Acknowledge a job only after its side effect completes.
- Set the visibility timeout above the slowest job and keep handlers idempotent for redelivery.

## Streams

- Publish to a partitioned log with consumer offsets when events must be replayable or feed several consumers.
- Pick the partition key for ordering; same key lands in one partition. Expect no global ordering.
```ts
await producer.send({ topic: "orders", messages: [{ key: String(orderId), value: JSON.stringify(event) }] });
```
- Process a batch, write output through an idempotent sink keyed by event ID, then commit offsets.
- On restart, replay from the last committed offset.
```ts
await consumer.run({ eachBatchAutoResolve: false, eachBatch: async ({ batch, resolveOffset, heartbeat }) => {
  for (const m of batch.messages) { await applyOnce(m.value.toString()); resolveOffset(m.offset); await heartbeat(); }
}});
```
- Make stream state recoverable by snapshotting or replaying, and test recovery by killing a consumer.
- Window on event timestamps, not processing timestamps; set allowed lateness or watermarks.
```sql
SELECT date_trunc('minute', occurred_at) AS window, count(*) FROM order_events
WHERE occurred_at >= $1 AND occurred_at < $2 GROUP BY 1;
```
- Emit updates or retractions for late events instead of dropping them.
- For stream joins, co-partition by join key and define which version of a changing table the join uses.
- Test stream joins with late and out-of-order events.
- Apply backpressure so slow consumers slow producers or spill to durable storage.
```ts
if (consumerLag > MAX_LAG) consumer.pause([{ topic: "orders" }]);
```
- Alert on consumer lag and broker queue depth.
- Use log compaction for changelogs and state snapshots; not where full event history is required.
```bash
kafka-configs.sh --bootstrap-server kafka:9092 --alter --entity-type topics --entity-name orders --add-config cleanup.policy=compact
```

## Integration and correctness

- Pick one source of truth per fact; treat search indexes, caches, warehouses, and features as rebuildable derived views.
- Feed derived stores from CDC or an outbox feed rather than application dual writes.
```ts
for (const row of await prisma.outbox.findMany({ where: { publishedAt: null }, orderBy: { id: "asc" }, take: 100 })) {
  await fetch(`https://search.example.com/orders/_doc/${row.aggregateId}`, { method: "PUT", body: JSON.stringify(row.payload) });
  await prisma.outbox.update({ where: { id: row.id }, data: { publishedAt: new Date() } });
}
```
- Consumers apply changes in order and update idempotently.
- Treat timeliness and integrity separately: views may lag but must not lose or corrupt data.
- Preserve integrity with end-to-end request IDs, idempotent writes, and replay.
- Use asynchronous constraint checks only when the business tolerates delayed rejection or reversal.
- Audit derived data by recomputing or comparing checksums; logs alone do not prove correctness.
```sql
SELECT count(*), sum(total_cents) FROM daily_sales WHERE day = $1;
SELECT count(*), sum(total_cents) FROM orders WHERE created_at::date = $1 AND status = 'paid';
```
