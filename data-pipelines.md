# Data pipelines

## Batch jobs

- When a batch job fails, fix the transformation and rerun it over the immutable input; do not patch partial output in place.
```text
recompute(day):
  atomically:
    delete derived rows for day
    recompute from immutable input for day
    insert the result
```
- Use batch for bounded, latency-tolerant work such as analytics, search-index builds, model training, and backfills; keep it off request and response paths.
- Before scaling a slow job, sample the key distribution: pre-aggregate, salt, or isolate hot keys to fix skew first.
```text
before scaling a batch job:
  sample key frequency
  if one key dominates: pre-aggregate, salt, or isolate it
```
- When tuning a multi-stage job, prefer an engine that pipelines operators and keeps intermediate state in memory or local disk instead of materializing every stage.
```text
tune multi-stage job:
  prefer engine that pipelines operators
  keep intermediate state in memory or local disk
  avoid materializing every stage
```
- Keep workflow orchestration separate from computation: the scheduler owns dependencies, retries, and backfills; the batch job owns the data transformation.
```text
scheduler: owns dependencies, retries, backfills
batch job: owns one data transformation
```

## Streams

- When events must be replayable or feed several consumers, publish to a partitioned log and store consumer offsets; use queue-style brokers for task distribution where messages are deleted after acknowledgment.
- Pick the partition key for ordering: events with the same key must land in one partition; expect no global ordering across partitions.
```text
publish(event, order_id):
  send to topic "orders" with key = order_id
```
- Process a batch, write output durably through an idempotent sink keyed by event ID, then commit offsets; on restart, replay from the last committed offset.
```text
consume orders with auto_commit = false:
  for each message in batch:
    apply_once(message)        # dedupe by event_id
    commit_offset(message.offset)
    heartbeat()
```
- Make stream state recoverable by snapshotting it or replaying the log; test recovery by killing a consumer and resuming from its checkpoint.
- Window on event timestamps, not processing timestamps; set allowed lateness or watermarks, and emit updates or retractions for late events instead of dropping them silently.
```text
window_events(start, end):
  group events by event_time minute bucket
  accept late events within allowed lateness
  emit updates or retractions for late arrivals
```
- For stream joins, co-partition inputs by join key and define which version of a changing table the join uses; test late and out-of-order events.
- Apply backpressure so slow consumers slow producers or spill to durable storage; alert on consumer lag as well as broker queue depth.
```text
if consumer_lag > MAX_LAG:
  pause consumers until lag recovers
```
- Use log compaction to retain the latest value per key for changelogs and state snapshots; do not use it where the full event history is required.
```text
set topic "orders" cleanup_policy = compact
retain latest record per key, not full history
```

## Integration and correctness

- Pick one source of truth per fact and treat search indexes, caches, warehouses, and ML features as derived views that can be rebuilt from the log.
- Feed derived stores from change data capture or an outbox feed rather than application dual writes; consumers apply changes in order and update idempotently.
```text
on unpublished outbox row:
  publish change to search index idempotently
  mark outbox row published
```
- Treat timeliness and integrity separately: a derived view may lag, but it must not lose or corrupt data. Preserve integrity with end-to-end request IDs, idempotent writes, and replay.
- Use asynchronous constraint checks only when the business can tolerate delayed rejection or reversal; keep a synchronous guard when it cannot.
- Audit derived data by recomputing results or comparing checksums across systems; logs alone do not prove correctness.
```text
audit day:
  recompute count and total from source
  compare with derived view checksums
```
