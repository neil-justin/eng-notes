# Data systems

## Schema changes

- Keep migration files ordered and versioned, and record applied versions in the database.
```bash
npx prisma migrate deploy
npx prisma migrate status
```
- For any cross-row or uniqueness rule, add a database constraint or unique index; do not rely on an application existence check that concurrent requests can both pass.
```sql
ALTER TABLE orders ADD CONSTRAINT orders_external_id_key UNIQUE (external_id);
```
- Choose delete behavior explicitly: cascade owned child rows and restrict deletion of historical parents.
```sql
ALTER TABLE order_items ADD CONSTRAINT order_items_order_fk
FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE;
```
- Store instants in timezone-aware UTC columns; convert to local time only at presentation boundaries.
- For a breaking change, expand, backfill and dual-write, switch reads, then contract after old code is gone; never run the contract step in automatic startup migrations while old instances are live.
```sql
ALTER TABLE orders ADD COLUMN total_cents bigint;
-- Backfill in bounded batches while dual-writing both columns.
UPDATE orders SET total_cents = round(total_legacy * 100)
WHERE total_cents IS NULL AND id BETWEEN $1 AND $2;
-- After every reader uses total_cents and old code is gone.
ALTER TABLE orders DROP COLUMN total_legacy;
```
- Design persisted and messaged records for backward and forward compatibility: newer readers handle older records, older readers skip unknown fields, and schema tags are never reused or renumbered.

## Storage and keys

- Choose storage from access patterns: relational for cross-row rules, document for self-contained aggregates, and key-value for key-only lookups.
- Use B-tree storage when range scans and in-place updates dominate; use LSM storage when write throughput matters more, and budget for compaction and read amplification.
- Use row storage for transactional access to whole records; use columnar storage for analytical scans over few columns and many rows.
- Choose ID shape deliberately: random UUIDs scatter insert-heavy indexes; time-ordered UUIDv7 or Snowflake IDs keep insert locality but leak creation time, and Snowflake adds machine-ID and clock coordination. Sequential integers are compact but guessable, and changing the shape later is costly.
```prisma
model Order {
  id         BigInt   @id @default(autoincrement())
  customerId BigInt
  status     String
  totalCents BigInt
  version    Int      @default(0)
  createdAt  DateTime @default(now()) @db.Timestamptz(6)
  @@index([customerId, status, createdAt])
}
```

## Indexes and queries

- Before adding an index, run `EXPLAIN (ANALYZE, BUFFERS)` on the real query, then keep the index only if the plan uses it; add partial indexes for implied predicates, composite indexes for leading columns, and drop redundant single-column indexes.
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total_cents FROM orders
WHERE customer_id = $1 AND status = 'open'
ORDER BY created_at DESC LIMIT 50;

SET statement_timeout = '30s';
SET lock_timeout = '2s';
CREATE INDEX CONCURRENTLY idx_orders_open
ON orders (customer_id, created_at DESC) WHERE status = 'open';
```
- A sequential scan can be optimal on small tables; judge plan cost, not index existence.
- For workload tuning, sort aggregate query stats by total and mean time, then tune the queries with the largest total cost.
```sql
SELECT query, total_exec_time, mean_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;
```
- Indexes cost writes and can block creation; benchmark under load and build concurrently outside a transaction on large tables.
- Diagnose lock waits through activity and lock views; keep transactions short and set lock and statement timeouts.
```sql
SELECT pid, wait_event_type, wait_event, query FROM pg_stat_activity WHERE wait_event_type = 'Lock';
```

## Partitioning and retention

- Partition time-series tables by range on the query and retention key; queries and unique indexes must include that key, and future partitions must exist before writes arrive.
```sql
CREATE TABLE events (
  tenant_id bigint NOT NULL,
  event_id bigint NOT NULL,
  occurred_at timestamptz NOT NULL,
  PRIMARY KEY (tenant_id, event_id, occurred_at)
) PARTITION BY RANGE (occurred_at);

CREATE TABLE events_2026_12 PARTITION OF events
FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```
- Archive by detaching an expired partition, copying it in bounded batches, then dropping it; commit one batch per transaction.
```sql
ALTER TABLE events DETACH PARTITION events_2026_11;
-- Copy and verify counts, then:
DROP TABLE events_2026_11;
```
- Use a durable job row plus an advisory lock so replicas do not duplicate archive or purge work.
```sql
SELECT pg_try_advisory_lock(hashtext('events-archive'));
```

## Caching and freshness

- Build every cache key from all query-shaping inputs: filters, sort, and pagination.
```ts
const cacheKey = `orders:v${version}:${customerId}:${status}:${cursor}:${limit}`;
```
- Invalidate slices atomically with a monotonic version: read the version before the source query, tag the entry, and reject fills after a newer write; one write evicts all slices.
```ts
const version = (await redis.get("orders:version")) ?? "0";
const cacheKey = `orders:v${version}:${customerId}:${status}:${cursor}:${limit}`;
const cached = await redis.get(cacheKey);
if (cached) return res.json(JSON.parse(cached));

await prisma.$transaction(async (tx) => {
  await tx.order.update({ where: { id: orderId }, data: { status: "shipped" } });
});
await redis.incr("orders:version");
```
- Use stale-while-revalidate only when bounded staleness is acceptable; refresh in the background and fall back to the source when the cache fails.
```ts
res.json(JSON.parse(cached));
void (async () => { const fresh = await prisma.order.findMany({ where: { customerId } }); await redis.set(cacheKey, JSON.stringify(fresh), { EX: 60 }); })();
```
- Coalesce concurrent cold-key loads in-process; the cache is never the source of truth.
```ts
const inFlight = new Map<string, Promise<unknown>>();
const pending = inFlight.get(cacheKey) ?? prisma.order.findMany({ where: { customerId } });
inFlight.set(cacheKey, pending);
const rows = await pending;
inFlight.delete(cacheKey);
```

## Transactions and conflicts

- Arbitrate concurrent claims with a database constraint, conditional write, or locked transaction; an application pre-check is not a guard.
```sql
UPDATE inventory SET on_hand = on_hand - 1 WHERE sku = $1 AND on_hand > 0 RETURNING on_hand;
```
- Retry aborted serializable transactions only for transient errors and idempotent work, and reset tracked state between attempts.
```ts
await prisma.$transaction(async (tx) => {
  await tx.account.update({ where: { id: fromId }, data: { balance: { decrement: amount } } });
  await tx.account.update({ where: { id: toId }, data: { balance: { increment: amount } } });
}, { isolationLevel: Prisma.TransactionIsolationLevel.Serializable }).catch((error) => {
  if (error instanceof Prisma.PrismaClientKnownRequestError && error.code === "P2034") throw error;
});
```
- Snapshot isolation still allows write skew; use serializable isolation or explicit locks when an invariant spans multiple rows.
```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT count(*) FROM doctors WHERE on_call = true;
UPDATE doctors SET on_call = false WHERE id = $1;
COMMIT;
```
- For optimistic concurrency, expose the row version as a strong ETag, require `If-Match`, and reject stale updates with `412`; use `409` for resource conflicts.
```ts
const updated = await prisma.order.updateMany({
  where: { id: BigInt(req.params.id), version: Number(req.header("If-Match")) },
  data: { status: "shipped", version: { increment: 1 } },
});
if (updated.count === 0) return res.status(412).json({ code: "stale_version" });
return res.json({ id: req.params.id, status: "shipped" });
```
- Claim the scarce target first and take locks in a consistent order; update only when the target is available and the version matches.
```sql
SELECT * FROM inventory WHERE sku = $1 FOR UPDATE;
```
- Emit metrics and cache invalidation only after commit.
