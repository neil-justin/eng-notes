# Data systems

## Schema changes

- Keep migration files ordered and versioned, record applied versions in the database, and add a new forward migration instead of editing one already applied to a shared database.
```bash
npx prisma migrate deploy
```
- In CI, fail when the ORM model differs from the committed migration snapshot.
- Lint new migrations for destructive Up operations such as dropping a table or column or deleting rows.
- Require explicit reviewed exceptions and skip Down methods.
- For any cross-row or uniqueness rule, add a database constraint or unique index; do not rely on an application existence check that concurrent requests can both pass.
```sql
ALTER TABLE orders ADD CONSTRAINT orders_external_id_key UNIQUE (external_id);
```
- Choose delete behavior explicitly: cascade owned child rows and restrict deletion of historical parents.
```sql
ALTER TABLE order_items ADD CONSTRAINT order_items_order_fk
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE;
ALTER TABLE invoices ADD CONSTRAINT invoices_order_fk
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT;
```
- Store instants in timezone-aware UTC columns; convert to local time only for calendar-day boundaries and display.
- For a breaking change, expand, backfill and dual-write, switch reads, then contract after old code is gone; never run the contract step in automatic startup migrations while old instances are live.
```sql
ALTER TABLE orders ADD COLUMN total_cents bigint;
-- backfill and dual-write; switch reads; after old code is gone:
ALTER TABLE orders DROP COLUMN total_legacy;
```
- Design persisted and messaged records for backward and forward compatibility: newer readers handle older records, older readers skip unknown fields, and schema tags are never reused or renumbered.

## Storage and keys

- Choose storage from access patterns: relational by default for cross-row rules and ad-hoc queries, document for self-contained aggregates, key-value for key-only lookups, wide-column for write-heavy preplanned time-series queries, and graph for multi-hop relationships.
- When a relational workload slows, exhaust indexes, read replicas, caching, and denormalization before adding another datastore; each store adds backups, monitoring, and on-call cost.
- Use B-tree storage when range scans and in-place updates dominate.
- Use LSM storage when write throughput matters more, and budget for compaction and read amplification.
- Use row storage for transactional access to whole records.
- Use columnar storage for analytical scans over few columns and many rows.
- Choose ID shape deliberately: random UUIDs scatter insert-heavy indexes.
- Time-ordered UUIDv7 or Snowflake IDs keep insert locality but leak creation time, and Snowflake adds machine-ID and clock coordination.
- Sequential integers are compact but guessable, and changing the shape later is costly.

## Indexes and queries

- Before adding an index, run `EXPLAIN (ANALYZE, BUFFERS)` on the real query, then keep the index only if the plan uses it.
```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT id, total_cents FROM orders WHERE customer_id = $1 AND status = 'open';
SET lock_timeout = '2s';
CREATE INDEX CONCURRENTLY idx_orders_open ON orders (customer_id, created_at DESC) WHERE status = 'open';
DROP INDEX CONCURRENTLY IF EXISTS idx_orders_status;
```
- Add partial indexes for implied predicates and composite indexes for leading columns.
- Drop redundant single-column indexes.
- A sequential scan can be optimal on small tables; judge plan cost, not index existence.
- Give retention cutoffs their own index on the timestamp column.
```sql
CREATE INDEX CONCURRENTLY idx_events_occurred_at ON events (occurred_at);
```
- An index keyed first by subject cannot serve a global cutoff delete.
- Index foreign key columns used by joins and cascading deletes.
```sql
CREATE INDEX idx_invoices_customer_id ON invoices (customer_id);
```
- Postgres does not create these indexes automatically.
- `EXPLAIN ANALYZE` executes the statement; wrap writes in a transaction you roll back, and use plain `EXPLAIN` for unsafe cases.
```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS) DELETE FROM sessions WHERE expires_at < now();
ROLLBACK;
```
- Compare estimated rows with actual rows under `EXPLAIN ANALYZE`; a large mismatch means stale statistics, so run `ANALYZE` on the table before trusting the plan.
```sql
ANALYZE invoices;
```
- For workload tuning, sort aggregate query stats by total and mean time, then tune the queries with the largest total cost.
```sql
SELECT query, total_exec_time, mean_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20;
```
- Indexes cost writes and can block creation; benchmark under load and build concurrently outside a transaction on large tables.
- Diagnose lock waits through activity and lock views.
```sql
SELECT pid, wait_event_type, wait_event, query FROM pg_stat_activity WHERE wait_event_type = 'Lock';
```
- Keep transactions short and set lock and statement timeouts.

## Partitioning and retention

- Partition time-series tables by range on the query and retention key; queries and unique indexes must include that key, and future partitions must exist before writes arrive.
```sql
CREATE TABLE events (tenant_id bigint, event_id bigint, occurred_at timestamptz,
  PRIMARY KEY (tenant_id, event_id, occurred_at)) PARTITION BY RANGE (occurred_at);
CREATE TABLE events_2026_12 PARTITION OF events FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```
- Keep reads and writes on the parent table; updating the partition key moves the row to the matching child.
```sql
UPDATE events SET occurred_at = '2027-01-02T00:00:00Z'
  WHERE tenant_id = 1 AND event_id = 2;
```
- Archive by detaching an expired partition, copying it in bounded batches, then dropping it; commit one batch per transaction.
```sql
ALTER TABLE events DETACH PARTITION events_2026_11;
-- copy in bounded batches and verify counts, then:
DROP TABLE events_2026_11;
```
- Use a durable job row plus an advisory lock so replicas do not duplicate archive or purge work.
```sql
UPDATE archive_jobs SET state = 'running' WHERE day = $1 AND state = 'pending' RETURNING id;
SELECT pg_try_advisory_lock(hashtext('events-archive'));
```

## Caching and freshness

- Build every cache key from all query-shaping inputs: filters, sort, and pagination.
```ts
const cacheKey = `orders:v${version}:${customerId}:${status}:${cursor}:${limit}`;
```
- Invalidate slices atomically with a monotonic version: read the version before the source query, tag the entry, and reject fills after a newer write; one write evicts all slices.
```ts
const version = await redis.get("orders:version") ?? "0";
const key = `orders:v${version}:${customerId}:${status}:${cursor}:${limit}`;
await prisma.$transaction(async (tx) => tx.order.update({ where: { id }, data: { status: "shipped" } }));
await redis.incr("orders:version");
```
- Use stale-while-revalidate only when bounded staleness is acceptable; refresh in the background and fall back to the source when the cache fails.
```ts
const cached = await redis.get(cacheKey).catch(() => null);
if (!cached) return res.json(await prisma.order.findMany({ where: { customerId } }));
res.json(JSON.parse(cached));
void prisma.order.findMany({ where: { customerId } }).then((rows) => redis.set(cacheKey, JSON.stringify(rows), { EX: 60 })).catch(() => {});
```
- Give every cache entry a TTL.
- After a write, delete the cached key rather than updating it.
```ts
await prisma.product.update({ where: { id }, data: input });
await redis.del(`product:${id}`);
```
- The next read rebuilds from the source, and a missed invalidation costs at most one stale window.
- Use write-through only when reads cannot tolerate any staleness and write volume is low; it slows every write and fills the cache with cold entries.
- Coalesce concurrent cold-key loads in-process; the cache is never the source of truth.
```ts
const inFlight = new Map<string, Promise<unknown>>();
const pending = inFlight.get(cacheKey) ?? prisma.order.findMany({ where: { customerId } });
inFlight.set(cacheKey, pending);
const rows = await pending; // inFlight.delete(cacheKey) after settle
```

## Cache at the edge

- Give content-hashed static assets a long `immutable` cache and serve `index.html` with `no-cache`.
```http
Cache-Control: public, max-age=31536000, immutable
```
- Keep previous hashed files so open sessions can still load chunks during a deploy.
- Mark per-user responses `private` or `no-store` and bypass the CDN.
```http
Cache-Control: private, no-store
```
- Only responses identical for every caller belong in a shared cache.
- Tag cached responses with surrogate keys or version their URLs so one purge can invalidate related objects; avoid enumerating every URL.

## Transactions and conflicts

- Arbitrate concurrent claims with a database constraint, conditional write, or locked transaction; an application pre-check is not a guard.
```sql
UPDATE inventory SET on_hand = on_hand - 1 WHERE sku = $1 AND on_hand > 0 RETURNING on_hand;
```
- Retry aborted serializable transactions only for transient errors and idempotent work, and reset tracked state between attempts.
```ts
for (let attempt = 0; attempt < 3; attempt++) {
  try { await prisma.$transaction(runTransfer, { isolationLevel: Prisma.TransactionIsolationLevel.Serializable }); break; }
  catch (error) { if (!(error instanceof Prisma.PrismaClientKnownRequestError && error.code === "P2034")) throw error; }
}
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
const where = { id: BigInt(req.params.id), version: Number(req.header("If-Match")) };
const updated = await prisma.order.updateMany({ where, data: { status: "shipped", version: { increment: 1 } } });
if (updated.count === 0) return res.status(412).json({ code: "stale_version" });
```
- Claim the scarce target first and take locks in a consistent order.
```sql
SELECT * FROM inventory WHERE sku = $1 FOR UPDATE;
```
- Update only when the target is available and the version matches.
- Keep external calls, emails, and in-process jobs outside the transaction; rollback reverses only database writes, so write an outbox row in the transaction and deliver after commit.
- Emit metrics and cache invalidation only after commit.
```ts
await prisma.$transaction(async (tx) => tx.order.create({ data: order }));
ordersCreated.inc({ status: "paid" });
await redis.del(cacheKey);
```
