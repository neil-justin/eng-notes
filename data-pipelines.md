# Data pipelines

## Batch

- Batch jobs read bounded, immutable input and write derived output; recovery means fixing the code and recomputing, not patching partial output.
- Use batch for throughput and recomputation such as analytics, search indexes, model training, and backfills; keep it off request and response paths.
- Shuffle and sort by key is the expensive step; dataflow engines cut I/O by pipelining work and keeping intermediate state in memory or local disk.
- Skewed keys overload a few reducers; pre-aggregate, salt, or isolate hot keys before scaling the cluster.
- Separate workflow orchestration from data computation: the scheduler owns dependencies, retries, and backfills; the batch engine owns data movement.

## Streams

- A log retains immutable events in order per partition, so consumers can replay from a stored offset to rebuild state.
- Partitioning gives per-key ordering and parallelism, not global ordering; events that share a key belong in the same partition.
- Use log-based brokers for replay, multiple independent consumers, and derived views; use queue-style brokers for task distribution where old messages are deleted after acknowledgment.
- Checkpoint consumer offsets only after output is durable, and make sinks idempotent so replay or redelivery does not duplicate effects.
- Stream state must be recoverable: snapshot it or rebuild it by replaying the log; a long-running stream job cannot rerun from the beginning.
- Event time differs from processing time: window on event timestamps, and handle late events with allowed lateness, watermarks, or retractions instead of dropping them silently.
- Stream joins need state and matching partitions; co-partition inputs by join key and define which point in time the join uses for changing tables.
- Apply backpressure so slow consumers slow producers or spill to durable storage; monitor consumer lag, not just broker queue depth.
- Use log compaction to keep the latest value per key for changelogs and state snapshots, not full event history.

## Integration and correctness

- Designate one source of truth per fact and treat search indexes, caches, warehouses, and ML features as derived views that can be rebuilt from the log.
- Prefer CDC or an outbox feed from the source database over application dual writes; consumers apply changes in order and update derived stores idempotently.
- Timeliness and integrity are separate: a derived view may lag, but it must not lose or corrupt data. Keep integrity with end-to-end request IDs, idempotent writes, and replay.
- Asynchronous constraint checks scale better than distributed transactions, but the business must tolerate delayed rejection or reversal; keep a synchronous guard when it cannot.
- Audit derived data by recomputing results or comparing checksums across systems; logs alone do not prove correctness.
