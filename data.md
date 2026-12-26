# Data systems

## Schema changes

- Keep migrations ordered and versioned, and never edit one already applied to a shared database.
```bash
npx prisma migrate deploy
```
- Fail CI when the ORM model differs from the committed migration snapshot.
- Lint new migrations for destructive operations, requiring explicit reviewed exceptions.
- Enforce cross-row or uniqueness rules with a database constraint or unique index, not an application check.
```sql
ALTER TABLE orders ADD CONSTRAINT orders_external_id_key UNIQUE (external_id);
```
- Choose delete behavior explicitly: cascade owned children, restrict historical parents.
```sql
ALTER TABLE order_items ADD CONSTRAINT order_items_order_fk
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE;
ALTER TABLE invoices ADD CONSTRAINT invoices_order_fk
  FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE RESTRICT;
```
- Store instants in timezone-aware UTC columns; convert to local only for calendar boundaries and display.
- For breaking changes, expand, backfill and dual-write, switch reads, then contract after old code is gone.
```sql
ALTER TABLE orders ADD COLUMN total_cents bigint;
-- backfill and dual-write; switch reads; after old code is gone:
ALTER TABLE orders DROP COLUMN total_legacy;
```
- Never run the contract step in automatic startup migrations while old instances are live.
- Keep persisted and messaged records backward and forward compatible.
- Older readers must skip unknown fields; schema tags are never reused or renumbered.

## Storage and keys

- Relational is the default; choose document, key-value, wide-column, or graph from access patterns.
- Before adding a datastore, exhaust indexes, replicas, caching, and denormalization; each store adds operational cost.
- Random UUIDs scatter insert-heavy indexes; time-ordered UUIDv7 or Snowflake keep locality but leak creation time.
- Snowflake adds machine-ID and clock coordination; sequential integers are compact but guessable.

## Indexes and queries

- Run `EXPLAIN (ANALYZE, BUFFERS)` on the real query before keeping an index, and judge plan cost, not index existence.
```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT id, total_cents FROM orders WHERE customer_id = $1 AND status = 'open';
SET lock_timeout = '2s';
CREATE INDEX CONCURRENTLY idx_orders_open ON orders (customer_id, created_at DESC) WHERE status = 'open';
DROP INDEX CONCURRENTLY IF EXISTS idx_orders_status;
```
- Give retention cutoffs their own index on the timestamp column; a subject-first index cannot serve a global cutoff delete.
```sql
CREATE INDEX CONCURRENTLY idx_events_occurred_at ON events (occurred_at);
```
- Index foreign key columns used by joins and cascading deletes; Postgres does not create these automatically.
```sql
CREATE INDEX idx_invoices_customer_id ON invoices (customer_id);
```
- `EXPLAIN ANALYZE` executes the statement; wrap writes in a rollback transaction or use plain `EXPLAIN`.
```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS) DELETE FROM sessions WHERE expires_at < now();
ROLLBACK;
```
- A large estimated-versus-actual row mismatch means stale statistics; run `ANALYZE` first.
```sql
ANALYZE invoices;
```
- Indexes cost writes and can block; benchmark under load and build concurrently outside a transaction on large tables.

## Partitioning and retention

- Partition time-series tables by range on the query and retention key.
```sql
CREATE TABLE events (tenant_id bigint, event_id bigint, occurred_at timestamptz,
  PRIMARY KEY (tenant_id, event_id, occurred_at)) PARTITION BY RANGE (occurred_at);
CREATE TABLE events_2026_12 PARTITION OF events FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```
- Queries and unique indexes must include the partition key, and future partitions must exist before writes arrive.
- Keep reads and writes on the parent table; updating the partition key moves the row to the matching child.
```sql
UPDATE events SET occurred_at = '2027-01-02T00:00:00Z'
  WHERE tenant_id = 1 AND event_id = 2;
```
- Archive by detaching an expired partition, copying in bounded batches, then dropping it; commit one batch per transaction.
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

- Build every cache key from all query-shaping inputs; give every entry a TTL.
```ts
const cacheKey = `orders:v${version}:${customerId}:${status}:${cursor}:${limit}`;
```
- Invalidate slices atomically with a monotonic version: one write evicts all slices.
```ts
const version = await redis.get("orders:version") ?? "0";
const key = `orders:v${version}:${customerId}:${status}:${cursor}:${limit}`;
await prisma.$transaction(async (tx) => tx.order.update({ where: { id }, data: { status: "shipped" } }));
await redis.incr("orders:version");
```
- Use stale-while-revalidate only when bounded staleness is acceptable; fall back to the source on cache failure.
```ts
const cached = await redis.get(cacheKey).catch(() => null);
if (!cached) return res.json(await prisma.order.findMany({ where: { customerId } }));
res.json(JSON.parse(cached));
void prisma.order.findMany({ where: { customerId } }).then((rows) => redis.set(cacheKey, JSON.stringify(rows), { EX: 60 })).catch(() => {});
```
- After a write, delete the cached key rather than updating it; a missed invalidation costs one stale window.
```ts
await prisma.product.update({ where: { id }, data: input });
await redis.del(`product:${id}`);
```
- Use write-through only when no staleness is tolerated and write volume is low.
- Coalesce concurrent cold-key loads in-process; the cache is never the source of truth.
```ts
const inFlight = new Map<string, Promise<unknown>>();
const pending = inFlight.get(cacheKey) ?? prisma.order.findMany({ where: { customerId } });
inFlight.set(cacheKey, pending);
const rows = await pending; // inFlight.delete(cacheKey) after settle
```

## Cache at the edge

- Give content-hashed assets a long `immutable` cache and serve `index.html` with `no-cache`.
```http
Cache-Control: public, max-age=31536000, immutable
```
- Keep previous hashed files so open sessions can load chunks during a deploy.
- Mark per-user responses `private` or `no-store` and bypass the CDN.
```http
Cache-Control: private, no-store
```
- Tag cached responses with surrogate keys or version URLs so one purge invalidates related objects.

## Transactions and conflicts

- Arbitrate concurrent claims with a constraint, conditional write, or locked transaction, not an application pre-check.
```sql
UPDATE inventory SET on_hand = on_hand - 1 WHERE sku = $1 AND on_hand > 0 RETURNING on_hand;
```
- Retry aborted serializable transactions only for transient errors and idempotent work.
```ts
for (let attempt = 0; attempt < 3; attempt++) {
  try { await prisma.$transaction(runTransfer, { isolationLevel: Prisma.TransactionIsolationLevel.Serializable }); break; }
  catch (error) { if (!(error instanceof Prisma.PrismaClientKnownRequestError && error.code === "P2034")) throw error; }
}
```
- Snapshot isolation allows write skew; use serializable isolation or explicit locks for multi-row invariants.
```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT count(*) FROM doctors WHERE on_call = true;
UPDATE doctors SET on_call = false WHERE id = $1;
COMMIT;
```
- For optimistic concurrency, expose the row version as a strong ETag and reject stale `If-Match` updates with `412`.
```ts
const where = { id: BigInt(req.params.id), version: Number(req.header("If-Match")) };
const updated = await prisma.order.updateMany({ where, data: { status: "shipped", version: { increment: 1 } } });
if (updated.count === 0) return res.status(412).json({ code: "stale_version" });
```
- Use `409` for resource conflicts.
- Claim the scarce target first and take locks in a consistent order.
```sql
SELECT * FROM inventory WHERE sku = $1 FOR UPDATE;
```
- Keep external calls, emails, and jobs outside the transaction; write an outbox row and deliver after commit.
- Emit metrics and cache invalidation only after commit.
```ts
await prisma.$transaction(async (tx) => tx.order.create({ data: order }));
ordersCreated.inc({ status: "paid" });
await redis.del(cacheKey);
```

## Record money in a ledger

- Keep an append-only signed ledger beside mutable payment status; write one row per money movement in the same transaction and derive the remaining balance from the sum.
```sql
INSERT INTO ledger_entries (payment_id, kind, amount_cents) VALUES ($1, 'refund', -1000);
SELECT sum(amount_cents) FROM ledger_entries WHERE payment_id = $1;
```
- Store money as `bigint` minor units in the database; never use floating point or mixed minor-unit scales.
```sql
ALTER TABLE ledger_entries ADD COLUMN amount_cents bigint NOT NULL;
```
- Allow one active payment per parent while keeping terminal history with a partial unique index.
```sql
CREATE UNIQUE INDEX payments_active_order_idx ON payments (order_id)
WHERE status NOT IN ('failed', 'expired');
```
