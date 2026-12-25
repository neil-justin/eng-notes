# Data pipelines

## Batch jobs

- When a batch job fails, fix the transformation and rerun it over the immutable input.
```sql
BEGIN;
DELETE FROM daily_sales WHERE day = $1::date;
INSERT INTO daily_sales (day, total_cents, order_count) SELECT $1::date, sum(total_cents), count(*) FROM orders WHERE created_at::date = $1 AND status = 'paid';
COMMIT;
```
- Do not patch partial output in place.
- Use batch for bounded, latency-tolerant work such as analytics, search-index builds, model training, and backfills.
- Keep batch work off request and response paths.
- Before scaling a slow job, sample the key distribution: pre-aggregate, salt, or isolate hot keys to fix skew first.
```sql
SELECT key, count(*) FROM events GROUP BY key ORDER BY count(*) DESC LIMIT 20;
```
- When tuning a multi-stage job, prefer an engine that pipelines operators and keeps intermediate state in memory or local disk instead of materializing every stage.
- Keep workflow orchestration separate from computation: the scheduler owns dependencies, retries, and backfills; the batch job owns the data transformation.

## Queues and workers

- Move slow or failure-prone side effects off the request path: validate synchronously, enqueue the job, and return `202` with a job ID.
```ts
const job = await jobQueue.add("process-record", { recordId: input.id });
res.status(202).json({ jobId: job.id });
```
- Use a queue when one worker should handle each job.
- Use pub/sub when every subscriber needs its own copy of an event.
- Acknowledge a job only after its side effect completes.
- Set the visibility timeout above the slowest job.
- Keep handlers idempotent for redelivery.

## Streams

- When events must be replayable or feed several consumers, publish to a partitioned log and store consumer offsets.
- Use queue-style brokers for task distribution where messages are deleted after acknowledgment.
- Pick the partition key for ordering: events with the same key must land in one partition.
```ts
await producer.send({ topic: "orders", messages: [{ key: String(orderId), value: JSON.stringify(event) }] });
```
- Expect no global ordering across partitions.
- Process a batch, write output durably through an idempotent sink keyed by event ID, then commit offsets.
```ts
await consumer.run({ eachBatchAutoResolve: false, eachBatch: async ({ batch, resolveOffset, heartbeat }) => {
  for (const m of batch.messages) { await applyOnce(m.value.toString()); resolveOffset(m.offset); await heartbeat(); }
}});
```
- On restart, replay from the last committed offset.
- Make stream state recoverable by snapshotting it or replaying the log.
- Test recovery by killing a consumer and resuming from its checkpoint.
- Window on event timestamps, not processing timestamps.
```sql
SELECT date_trunc('minute', occurred_at) AS window, count(*) FROM order_events
WHERE occurred_at >= $1 AND occurred_at < $2 GROUP BY 1;
```
- Set allowed lateness or watermarks.
- Emit updates or retractions for late events instead of dropping them silently.
- For stream joins, co-partition inputs by join key and define which version of a changing table the join uses.
- Test stream joins with late and out-of-order events.
- Apply backpressure so slow consumers slow producers or spill to durable storage.
```ts
if (consumerLag > MAX_LAG) consumer.pause([{ topic: "orders" }]);
```
- Alert on consumer lag as well as broker queue depth.
- Use log compaction to retain the latest value per key for changelogs and state snapshots.
```bash
kafka-configs.sh --bootstrap-server kafka:9092 --alter --entity-type topics --entity-name orders --add-config cleanup.policy=compact
```
- Do not use log compaction where the full event history is required.

## Integration and correctness

- Pick one source of truth per fact and treat search indexes, caches, warehouses, and ML features as derived views that can be rebuilt from the log.
- Feed derived stores from change data capture or an outbox feed rather than application dual writes.
```ts
for (const row of await prisma.outbox.findMany({ where: { publishedAt: null }, orderBy: { id: "asc" }, take: 100 })) {
  await fetch(`https://search.example.com/orders/_doc/${row.aggregateId}`, { method: "PUT", body: JSON.stringify(row.payload) });
  await prisma.outbox.update({ where: { id: row.id }, data: { publishedAt: new Date() } });
}
```
- Consumers apply changes in order and update idempotently.
- Treat timeliness and integrity separately: a derived view may lag, but it must not lose or corrupt data.
- Preserve integrity with end-to-end request IDs, idempotent writes, and replay.
- Use asynchronous constraint checks only when the business can tolerate delayed rejection or reversal.
- Keep a synchronous guard when the business cannot tolerate delayed rejection or reversal.
- Audit derived data by recomputing results or comparing checksums across systems.
```sql
SELECT count(*), sum(total_cents) FROM daily_sales WHERE day = $1;
SELECT count(*), sum(total_cents) FROM orders WHERE created_at::date = $1 AND status = 'paid';
```
- Logs alone do not prove correctness.
