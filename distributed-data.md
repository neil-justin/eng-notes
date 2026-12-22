# Distributed data

## Configure replication

- Default to single-leader replication when writes need one order; send writes to the leader and route follower reads only where stale data is acceptable.
- When a user must see their own write or causal order, read from the leader or carry a write version and wait for the replica to catch up; test this with an artificially lagged replica.
```ts
export async function getOrder(id: string, readOwnWrites: boolean) {
  const pool = readOwnWrites ? primaryPool : replicaPool;
  return (await pool.query("SELECT * FROM orders WHERE id = $1", [id])).rows[0];
}
```
```bash
psql "$REPLICA_URL" -c "SELECT now() - pg_last_xact_replay_timestamp() AS replay_lag;"
```
- Before choosing synchronous replication, set the latency budget and test behavior with one replica unavailable; with asynchronous replication, accept that promoting a lagging follower can lose recently acknowledged writes.
```sql
ALTER SYSTEM SET synchronous_standby_names = 'ANY 1 (standby_a, standby_b)';
ALTER SYSTEM SET synchronous_commit = 'on';
SELECT pg_reload_conf();
SELECT application_name, state, sync_state FROM pg_stat_replication;
SELECT pg_is_in_recovery();
```
- Automate failover with consensus or fencing; a timeout alone can leave an old leader accepting writes after a partition, so test that it cannot.
- For multi-region writes, choose conflict handling before launch: mergeable data, explicit resolvers, or single-region writes. Do not resolve conflicts with wall-clock last-write-wins.
- For leaderless replication, set quorums so `R + W > N`, track versions, and schedule read repair or anti-entropy; quorum overlap does not prevent concurrent writes.
- Keep backups separate from replicas: schedule restores and record the last successful restore test, because replicas copy deletes and corruption.
```bash
pg_basebackup -h db-primary -D /backups/orders -Fc -Z 6
pg_verifybackup /backups/orders
pg_restore --clean --if-exists -d postgres /backups/orders
```

## Shard and route data

- Shard only after data size or write throughput exceeds one node; include cross-shard routing, rebalancing, and usually lost single-node transactions in the cost.
- Choose key-range sharding for ordered scans and hash sharding for even write distribution; use a composite key with a partition key first and sort key second to get both.
```sql
CREATE TABLE events (tenant_id bigint, event_id bigint, occurred_at timestamptz,
  PRIMARY KEY (tenant_id, event_id)) PARTITION BY HASH (tenant_id);
CREATE TABLE events_p0 PARTITION OF events FOR VALUES WITH (MODULUS 16, REMAINDER 0);
INSERT INTO events (tenant_id, event_id, occurred_at) VALUES ($1, $2, now());
CREATE INDEX ON events (tenant_id, occurred_at DESC);
```
- Replace `hash(key) % N` with many fixed partitions or consistent hashing, and move whole partitions when nodes change.
- A hash does not fix a single hot key; cache, isolate, or split that key with a suffix, then reprofile the shard load.
- Route requests through a directory, coordination service, or cached partition map; test that stale routes redirect or refresh instead of failing silently.
```sql
SELECT count(*) FROM events WHERE tenant_id = $1 AND occurred_at >= $2;
```
- For local secondary indexes, accept scatter-gather reads across shards; for global secondary indexes, accept write fan-out and possible lag. Choose by read/write mix and consistency needs.
- Use tenant sharding for isolation, export, deletion, residency, or gradual schema rollout; if a tenant outgrows one node, add intra-tenant shards, and group tiny tenants to avoid overhead.

## Handle failures and leases

- Test for partial failure with dropped or delayed packets, paused processes, and clock skew; treat a timeout as no reply, not proof that the remote node is dead.
- Keep one machine or one database while it meets the workload; distribute only for fault tolerance, geographic latency, or capacity beyond one node.
- Use monotonic clocks for timeouts and elapsed-time metrics; never compare time-of-day clocks across nodes to order events.
- Track causality with logical clocks or version vectors, and enforce ownership with fencing tokens; do not use wall-clock timestamps for either.
- On every lease grant, issue a higher fencing token; the storage layer must reject writes from older tokens in the same statement.
```ts
export async function markDone(jobId: bigint, fence: bigint) {
  const result = await prisma.job.updateMany({
    where: { id: jobId, fence },
    data: { state: "done" },
  });
  return result.count === 1;
}
```
```ts
await prisma.job.create({ data: { id: 1n, state: "claimed", fence: 34n } });
expect(await markDone(1n, 33n)).toBe(false);
expect(await markDone(1n, 34n)).toBe(true);
```
```ts
const started = performance.now();
await prisma.$queryRaw`SELECT 1`;
const elapsedMs = performance.now() - started;
```
- Majority quorums tolerate crash failures, not lying nodes. Use Byzantine fault tolerance only when nodes may be malicious or corrupted, and assume fewer than one-third are faulty.

## Choose consistency and coordination

- Keep transactions inside one shard where possible; use two-phase commit across shards only when blocking on a failed coordinator and holding participant locks is acceptable.
```sql
BEGIN;
SET LOCAL statement_timeout = '5s';
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
PREPARE TRANSACTION 'transfer-42';
-- If the coordinator dies here, the prepared transaction stays locked.
COMMIT PREPARED 'transfer-42';
```
```ts
await prisma.$transaction(async (tx) => {
  await tx.account.update({ where: { id: fromId }, data: { balance: { decrement: amount } } });
  await tx.account.update({ where: { id: toId }, data: { balance: { increment: amount } } });
}, { isolationLevel: Prisma.TransactionIsolationLevel.Serializable });
```
- For work crossing services or shards, prefer idempotent operations and asynchronous checks over cross-partition transactions.
- Use linearizability for locks, leader election, uniqueness, and race conditions that need the latest value; do not require it for every read.
- Use consensus when a fault-tolerant total order is required; every decision needs a quorum, so the minority cannot progress during a partition.
- Run leader election, locks, and cluster metadata on a consensus-backed coordination service; keep high-throughput application data in a database.
```bash
etcdctl --endpoints=https://etcd-1:2379,https://etcd-2:2379,https://etcd-3:2379 endpoint health
etcdctl --endpoints=https://etcd-1:2379,https://etcd-2:2379,https://etcd-3:2379 endpoint status --cluster -w table
etcdctl put /leader/orders node-a --lease=$LEASE_ID
etcdctl get /leader/orders
```
- Cache service-discovery routes and allow stale answers with retry; availability and latency matter more there than linearizability.
```ts
const cached = await redis.get("routes:orders");
if (cached) return JSON.parse(cached);
```
- Generate IDs from a single-node sequence only if the node is not an availability risk; when ordered IDs must survive failover, use consensus or a coordination service, not logical clocks.
```sql
CREATE SEQUENCE order_id_seq;
SELECT nextval('order_id_seq');
```
- Choose eventual consistency only for offline or geo-distributed writes; document how conflicts are detected and resolved, and test that replicas converge.
