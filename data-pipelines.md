# Data pipelines

## Batch jobs

- When a batch job fails, fix the transformation and rerun it over the immutable input; do not patch partial output in place.
- Use batch for bounded, latency-tolerant work such as analytics, search-index builds, model training, and backfills; keep it off request and response paths.
- Before scaling a slow job, sample the key distribution: pre-aggregate, salt, or isolate hot keys to fix skew first.
- When tuning a multi-stage job, prefer an engine that pipelines operators and keeps intermediate state in memory or local disk instead of materializing every stage.
- Keep workflow orchestration separate from computation: the scheduler owns dependencies, retries, and backfills; the batch job owns the data transformation.

## Streams

- When events must be replayable or feed several consumers, publish to a partitioned log and store consumer offsets; use queue-style brokers for task distribution where messages are deleted after acknowledgment.
- Pick the partition key for ordering: events with the same key must land in one partition; expect no global ordering across partitions.
- Process a batch, write output durably through an idempotent sink keyed by event ID, then commit offsets; on restart, replay from the last committed offset.
```ts
for (const event of batch) {
  await applyIdempotently(event); // dedupe key: event.id
  await offsets.commit(event.partition, event.offset);
}
```
- Make stream state recoverable by snapshotting it or replaying the log; test recovery by killing a consumer and resuming from its checkpoint.
- Window on event timestamps, not processing timestamps; set allowed lateness or watermarks, and emit updates or retractions for late events instead of dropping them silently.
- For stream joins, co-partition inputs by join key and define which version of a changing table the join uses; test late and out-of-order events.
- Apply backpressure so slow consumers slow producers or spill to durable storage; alert on consumer lag, not only broker queue depth.
- Use log compaction to retain the latest value per key for changelogs and state snapshots; do not use it where the full event history is required.

## Integration and correctness

- Pick one source of truth per fact and treat search indexes, caches, warehouses, and ML features as derived views that can be rebuilt from the log.
- Feed derived stores from CDC or an outbox feed rather than application dual writes; consumers apply changes in order and update idempotently.
- Treat timeliness and integrity separately: a derived view may lag, but it must not lose or corrupt data. Preserve integrity with end-to-end request IDs, idempotent writes, and replay.
- Use asynchronous constraint checks only when the business can tolerate delayed rejection or reversal; keep a synchronous guard when it cannot.
- Audit derived data by recomputing results or comparing checksums across systems; logs alone do not prove correctness.
