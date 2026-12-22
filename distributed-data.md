# Distributed data

## Replicate with explicit semantics

- Make commits wait for a synchronous standby when losing an acknowledged write is unacceptable, then route reads that must see fresh writes to the primary.
```sql
ALTER SYSTEM SET synchronous_standby_names = 'ANY 1 (standby_a, standby_b)';
ALTER SYSTEM SET synchronous_commit = 'on';
SELECT pg_reload_conf();
```
- Keep backups separate from replicas; replicas copy deletes, so test restoring a backup.
```bash
pg_basebackup -h db-primary -D /backups/orders -Fc -Z 6
pg_restore --clean --if-exists -d postgres /backups/orders
```

## Shard by tenant

- Shard by the key most queries use; keep the tenant key in primary keys and avoid cross-tenant joins on the hot path.
```sql
CREATE TABLE events (tenant_id bigint, event_id bigint, occurred_at timestamptz,
  PRIMARY KEY (tenant_id, event_id)) PARTITION BY HASH (tenant_id);
CREATE TABLE events_p0 PARTITION OF events FOR VALUES WITH (MODULUS 16, REMAINDER 0);
```

## Fence leases and test failure

- Lease expiry does not stop a paused worker; grant a higher fencing token and check it atomically on every write.
```ts
export async function markDone(jobId: bigint, fence: bigint) {
  const result = await prisma.job.updateMany({
    where: { id: jobId, fence },
    data: { state: "done" },
  });
  return result.count === 1;
}
```
- Test fencing with a stale token instead of sleeping and hoping the old worker died.
```ts
await prisma.job.create({ data: { id: 1n, state: "claimed", fence: 34n } });
expect(await markDone(1n, 33n)).toBe(false);
expect(await markDone(1n, 34n)).toBe(true);
```
- Measure durations with a monotonic clock; use logical clocks or version vectors for cross-node causality, never wall-clock timestamps.
```ts
const started = performance.now();
await prisma.$queryRaw`SELECT 1`;
const elapsedMs = performance.now() - started;
```

## Avoid blocking coordination

- Keep transactions inside one shard; when two-phase commit is unavoidable, prepared transactions hold locks until the coordinator resolves them.
```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
PREPARE TRANSACTION 'transfer-42';

-- If the coordinator dies here, the prepared transaction stays locked.
COMMIT PREPARED 'transfer-42';
```
- Use consensus-backed coordination such as etcd for leader election and locks; a three-node cluster tolerates one failure, a five-node cluster tolerates two.
```bash
etcdctl --endpoints=https://etcd-1:2379,https://etcd-2:2379,https://etcd-3:2379 endpoint health
```
