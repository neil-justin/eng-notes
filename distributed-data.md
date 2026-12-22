# Distributed data

## Configure replication

- Default to single-leader replication when writes need one order; send writes to the leader and route follower reads only where stale data is acceptable.
- When a user must see their own write or causal order, read from the leader or carry a write version and wait for the replica to catch up; test this with an artificially lagged replica.
- Before choosing synchronous replication, set the latency budget and test behavior with one replica unavailable; with asynchronous replication, accept that promoting a lagging follower can lose recently acknowledged writes.
- Automate failover with consensus or fencing, not only a timeout; test that an old leader cannot keep accepting writes after a partition.
- For multi-region writes, choose conflict handling before launch: mergeable data, explicit resolvers, or single-region writes. Do not resolve conflicts with wall-clock last-write-wins.
- For leaderless replication, set quorums so `R + W > N`, track versions, and schedule read repair or anti-entropy; quorum overlap does not prevent concurrent writes.
- Keep backups separate from replicas: schedule restores and record the last successful restore test, because replicas copy deletes and corruption.

## Shard and route data

- Shard only after data size or write throughput exceeds one node; include cross-shard routing, rebalancing, and usually lost single-node transactions in the cost.
- Choose key-range sharding for ordered scans and hash sharding for even write distribution; use a composite key with a partition key first and sort key second to get both.
- Replace `hash(key) % N` with many fixed partitions or consistent hashing, and move whole partitions when nodes change.
- A hash does not fix a single hot key; cache, isolate, or split that key with a suffix, then reprofile the shard load.
- Route requests through a directory, coordination service, or cached partition map; test that stale routes redirect or refresh instead of failing silently.
- For local secondary indexes, accept scatter-gather reads across shards; for global secondary indexes, accept write fan-out and possible lag. Choose by read/write mix and consistency needs.
- Use tenant sharding for isolation, export, deletion, residency, or gradual schema rollout; if a tenant outgrows one node, add intra-tenant shards, and group tiny tenants to avoid overhead.

## Handle failures and leases

- Test for partial failure with dropped or delayed packets, paused processes, and clock skew; treat a timeout as no reply, not proof that the remote node is dead.
- Keep one machine or one database while it meets the workload; distribute only for fault tolerance, geographic latency, or capacity beyond one node.
- Use monotonic clocks for timeouts and elapsed-time metrics; never compare time-of-day clocks across nodes to order events.
- Track causality with logical clocks or version vectors, and enforce ownership with fencing tokens; do not use wall-clock timestamps for either.
- On every lease grant, issue a higher fencing token; the storage layer must reject writes from older tokens in the same statement.
```sql
-- Every worker write must carry the current fencing token.
UPDATE jobs SET state = 'done'
WHERE id = $id AND fence = $token;
```
- Majority quorums tolerate crash failures, not lying nodes. Use Byzantine fault tolerance only when nodes may be malicious or corrupted, and assume fewer than one-third are faulty.

## Choose consistency and coordination

- Keep transactions inside one shard where possible; use two-phase commit across shards only when blocking on a failed coordinator and holding participant locks is acceptable.
- For work crossing services or shards, prefer idempotent operations and asynchronous checks over cross-partition transactions.
- Use linearizability for locks, leader election, uniqueness, and race conditions that need the latest value; do not require it for every read.
- Use consensus when a fault-tolerant total order is required; every decision needs a quorum, so the minority cannot progress during a partition.
- Run leader election, locks, and cluster metadata on a coordination service such as ZooKeeper or etcd; keep high-throughput application data in a database.
- Cache service-discovery routes and allow stale answers with retry; availability and latency matter more there than linearizability.
- Generate IDs from a single-node sequence only if the node is not an availability risk; when ordered IDs must survive failover, use consensus or a coordination service, not logical clocks.
- Choose eventual consistency only for offline or geo-distributed writes; document how conflicts are detected and resolved, and test that replicas converge.
