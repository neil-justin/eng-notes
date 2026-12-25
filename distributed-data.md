# Distributed data

## Configure replication

- Default to single-leader replication when writes need one order.
- Send writes to the leader and route follower reads only where stale data is acceptable.
- When a user must see their own write or causal order, read from the leader or carry a write version and wait for the replica to catch up.
```ts
const pool = readOwnWrites ? primaryPool : replicaPool;
const order = (await pool.query("SELECT * FROM orders WHERE id = $1", [id])).rows[0];
```
- Test read-your-writes with an artificially lagged replica.
- Route a user's successive reads to the same replica, or require an applied replication position, so results do not move backwards.
```bash
psql "$REPLICA_URL" -c "SELECT now() - pg_last_xact_replay_timestamp() AS replay_lag;"
```
- Place writes that depend on each other in one partition or through one leader so replicas apply them in causal order and replies never appear before their questions.
- Before choosing synchronous replication, set the latency budget.
```sql
ALTER SYSTEM SET synchronous_standby_names = 'ANY 1 (standby_a, standby_b)';
ALTER SYSTEM SET synchronous_commit = 'on';
SELECT pg_reload_conf();
```
- Test behavior with one replica unavailable.
- With asynchronous replication, accept that promoting a lagging follower can lose recently acknowledged writes.
- Automate failover with consensus or fencing.
- A timeout alone can leave an old leader accepting writes after a partition, so test that it cannot.
- For multi-region writes, choose conflict handling before launch: mergeable data, explicit resolvers, or single-region writes.
- Do not resolve conflicts with wall-clock last-write-wins.
- For leaderless replication, set quorums so `R + W > N`.
- Track versions.
- Schedule read repair or anti-entropy.
- Quorum overlap does not prevent concurrent writes.
- Keep backups separate from replicas: replicas copy deletes and corruption.
- Schedule restores and record the last successful restore test.
```bash
pg_basebackup -h db-primary -D /backups/orders -Fc -Z 6
pg_verifybackup /backups/orders
pg_restore --clean --if-exists -d postgres /backups/orders
```

## Shard and route data

- Shard only after data size or write throughput exceeds one node.
- Include cross-shard routing, rebalancing, and usually lost single-node transactions in the cost.
- Choose key-range sharding for ordered scans.
- Choose hash sharding for even write distribution.
- Use a composite key with a partition key first and sort key second to get both.
```sql
CREATE TABLE events (tenant_id bigint, event_id bigint, occurred_at timestamptz,
  PRIMARY KEY (tenant_id, event_id)) PARTITION BY HASH (tenant_id);
CREATE INDEX ON events (tenant_id, occurred_at DESC);
```
- Replace `hash(key) % N` with many fixed partitions or consistent hashing.
- Move whole partitions when nodes change.
- A hash does not fix a single hot key.
- Cache, isolate, or split that key with a suffix, then reprofile the shard load.
- Route requests through a directory, coordination service, or cached partition map.
- Test that stale routes redirect or refresh instead of failing silently.
- For local secondary indexes, accept scatter-gather reads across shards.
- For global secondary indexes, accept write fan-out and possible lag.
- Choose by read/write mix and consistency needs.
- Use tenant sharding for isolation, export, deletion, residency, or gradual schema rollout.
- If a tenant outgrows one node, add intra-tenant shards.
- Group tiny tenants to avoid overhead.

## Handle failures and leases

- Test for partial failure with dropped or delayed packets, paused processes, and clock skew.
- Treat a timeout as no reply, not proof that the remote node is dead.
- Keep one machine or one database while it meets the workload.
- Distribute only for fault tolerance, geographic latency, or capacity beyond one node.
- Use monotonic clocks for timeouts and elapsed-time metrics.
```ts
const started = performance.now();
const elapsedMs = performance.now() - started;
```
- Never compare time-of-day clocks across nodes to order events.
- Track causality with logical clocks or version vectors.
- Enforce ownership with fencing tokens.
- Do not use wall-clock timestamps for either.
- On every lease grant, issue a higher fencing token.
```sql
UPDATE jobs SET fence = fence + 1 WHERE id = $1 RETURNING fence;
```
- The storage layer must reject writes from older tokens in the same statement.
```sql
UPDATE jobs SET state = 'done' WHERE id = $1 AND fence = $2;
```
- Majority quorums tolerate crash failures, not lying nodes.
- Use Byzantine fault tolerance only when nodes may be malicious or corrupted.
- Assume fewer than one-third are faulty.

## Choose consistency and coordination

- Keep transactions inside one shard where possible.
- Use two-phase commit across shards only when blocking on a failed coordinator and holding participant locks is acceptable.
```sql
BEGIN;
SET LOCAL statement_timeout = '5s';
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
PREPARE TRANSACTION 'transfer-42'; -- COMMIT PREPARED 'transfer-42' only after coordinator recovers
```
- For work crossing services or shards, prefer idempotent operations and asynchronous checks over cross-partition transactions.
- Use linearizability for locks, leader election, uniqueness, and race conditions that need the latest value.
- Do not require linearizability for every read.
- Use consensus when a fault-tolerant total order is required.
- Every decision needs a quorum, so the minority cannot progress during a partition.
- Run leader election, locks, and cluster metadata on a consensus-backed coordination service.
```bash
etcdctl --endpoints=https://etcd-1:2379,https://etcd-2:2379,https://etcd-3:2379 endpoint health
etcdctl --endpoints=https://etcd-1:2379,https://etcd-2:2379,https://etcd-3:2379 put /leader/orders node-a --lease=$LEASE_ID
```
- Keep high-throughput application data in a database.
- Cache service-discovery routes and allow stale answers with retry.
```ts
const cached = await redis.get("routes:orders");
if (cached) return JSON.parse(cached);
```
- Availability and latency matter more than linearizability there.
- Generate IDs from a single-node sequence only if the node is not an availability risk.
```sql
CREATE SEQUENCE order_id_seq;
SELECT nextval('order_id_seq');
```
- When ordered IDs must survive failover, use consensus or a coordination service, not logical clocks.
- Choose eventual consistency only for offline or geo-distributed writes.
- Document how conflicts are detected and resolved.
- Test that replicas converge.
- Choose consistency per feature during partitions: reject writes that could double-charge or oversell.
- Serve possibly stale catalog or session data when availability matters more.
