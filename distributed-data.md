# Distributed data

## Configure replication

- Default to single-leader replication when writes need one order.
- Send writes to the leader; route follower reads only where stale data is acceptable.
- When a user must see their own write, read from the leader.
- When causal order matters, carry a write version and wait for the replica to catch up.
- Test read-your-writes with an artificially lagged replica.
```ts
const pool = readOwnWrites ? primaryPool : replicaPool;
const order = (await pool.query("SELECT * FROM orders WHERE id = $1", [id])).rows[0];
```
- Route a user's successive reads to the same replica, or require an applied replication position.
```bash
psql "$REPLICA_URL" -c "SELECT now() - pg_last_xact_replay_timestamp() AS replay_lag;"
```
- Place dependent writes in one partition or through one leader so replicas apply causal order.
- Set a latency budget before choosing synchronous replication, and test with one replica unavailable.
```sql
ALTER SYSTEM SET synchronous_standby_names = 'ANY 1 (standby_a, standby_b)';
ALTER SYSTEM SET synchronous_commit = 'on';
SELECT pg_reload_conf();
```
- With asynchronous replication, promoting a lagging follower can lose acknowledged writes.
- Automate failover with consensus or fencing; a timeout alone may leave an old leader accepting writes.
- Test that an old leader cannot accept writes after a partition.
- For multi-region writes, choose conflict handling before launch: mergeable data, explicit resolvers, or single-region writes.
- Never resolve conflicts with wall-clock last-write-wins.
- For leaderless replication, set `R + W > N`, track versions, and schedule read repair or anti-entropy.
- Quorum overlap does not prevent concurrent writes.
- Keep backups separate from replicas; replicas copy deletes and corruption.
- Schedule restores and record the last successful restore test.
```bash
pg_basebackup -h db-primary -D /backups/orders -Fc -Z 6
pg_verifybackup /backups/orders
pg_restore --clean --if-exists -d postgres /backups/orders
```

## Shard and route data

- Shard only after data size or write throughput exceeds one node.
- Include cross-shard routing, rebalancing, and lost transactions in the sharding cost.
- Choose key-range sharding for ordered scans, hash for even distribution, or a composite key for both.
```sql
CREATE TABLE events (tenant_id bigint, event_id bigint, occurred_at timestamptz,
  PRIMARY KEY (tenant_id, event_id)) PARTITION BY HASH (tenant_id);
CREATE INDEX ON events (tenant_id, occurred_at DESC);
```
- Replace `hash(key) % N` with fixed partitions or consistent hashing; move whole partitions on node changes.
- A hash does not fix a single hot key; cache, isolate, or split that key with a suffix, then reprofile load.
- Route requests through a directory, coordination service, or cached partition map.
- Test that stale routes redirect or refresh instead of failing silently.
- Local secondary indexes accept scatter-gather reads; global indexes accept write fan-out and lag.
- Use tenant sharding for isolation, export, deletion, residency, or schema rollout.
- Add intra-tenant shards when a tenant outgrows one node, and group tiny tenants.

## Handle failures and leases

- Test partial failure with dropped or delayed packets, paused processes, and clock skew.
- Treat a timeout as no reply, not proof the node is dead.
- Keep one machine or database while it meets the workload; distribute only for fault tolerance, latency, or capacity.
- Use monotonic clocks for timeouts and elapsed time; never compare wall clocks across nodes to order events.
- Track causality with logical clocks or version vectors, and ownership with fencing tokens.
- On every lease grant, issue a higher fencing token; storage must reject older tokens in the same statement.
- Majority quorums tolerate crash failures, not lying nodes.
- Use Byzantine fault tolerance only when nodes may be malicious; assume fewer than one-third are faulty.

## Choose consistency and coordination

- Keep transactions inside one shard where possible.
- Use two-phase commit across shards only if coordinator blocking and held participant locks are acceptable.
```sql
BEGIN;
SET LOCAL statement_timeout = '5s';
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
PREPARE TRANSACTION 'transfer-42'; -- COMMIT PREPARED 'transfer-42' only after coordinator recovers
```
- For work crossing services or shards, prefer idempotent operations and asynchronous checks.
- Use linearizability for locks, leader election, uniqueness, and races needing the latest value.
- Do not require linearizability for every read.
- Use consensus when a fault-tolerant total order is required; the minority cannot progress during a partition.
- Run leader election, locks, and cluster metadata on a consensus-backed service; keep app data in a database.
```bash
etcdctl --endpoints=https://etcd-1:2379,https://etcd-2:2379,https://etcd-3:2379 endpoint health
etcdctl --endpoints=https://etcd-1:2379,https://etcd-2:2379,https://etcd-3:2379 put /leader/orders node-a --lease=$LEASE_ID
```
- Cache service-discovery routes and allow stale answers with retry.
```ts
const cached = await redis.get("routes:orders");
if (cached) return JSON.parse(cached);
```
- Generate IDs from a single-node sequence only if that node is not an availability risk.
- When ordered IDs must survive failover, use consensus or a coordination service, not logical clocks.
```sql
CREATE SEQUENCE order_id_seq;
SELECT nextval('order_id_seq');
```
- Choose eventual consistency only for offline or geo-distributed writes; document conflict handling.
- Test that replicas converge.
- Choose consistency per feature during partitions: reject writes that could double-charge or oversell.
- Serve possibly stale catalog or session data when availability matters more.
