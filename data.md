# Data systems

## Evolve schema safely

- Enforce cross-row rules in PostgreSQL, store instants with `timestamptz`, and migrate breaking changes through expand, backfill, dual-write, switch, then contract.
```sql
ALTER TABLE orders ADD COLUMN total_cents bigint;
-- Backfill in bounded batches while dual-writing both columns.
UPDATE orders SET total_cents = round(total_legacy * 100)
WHERE total_cents IS NULL AND id BETWEEN $1 AND $2;
-- After every reader uses total_cents and old code is gone.
ALTER TABLE orders DROP COLUMN total_legacy;
```
- Keep the Prisma model and its indexes in migration history; shape keys for the queries the service actually runs.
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

## Index for the query

- Run `EXPLAIN (ANALYZE, BUFFERS)` on the real query before adding an index, keep only indexes whose predicate and order match that plan, and benchmark under write load.
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total_cents FROM orders
WHERE customer_id = $1 AND status = 'open'
ORDER BY created_at DESC LIMIT 50;

SET lock_timeout = '2s';
CREATE INDEX CONCURRENTLY idx_orders_open
ON orders (customer_id, created_at DESC) WHERE status = 'open';
```
- Indexes cost writes; build large indexes concurrently outside a transaction, and keep lock and statement timeouts short around DDL.

## Partition and retain

- Partition time-series tables by the retention key and create future partitions before writes arrive.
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
- Archive by detaching the expired partition, copying it in bounded batches, then dropping it.
```sql
ALTER TABLE events DETACH PARTITION events_2026_11;
-- Copy and verify counts, then:
DROP TABLE events_2026_11;
```

## Handle concurrent writes

- Enforce invariants with constraints, retry serializable transactions only for transient failures, and reject stale updates with a version check.
```ts
const updated = await prisma.order.updateMany({
  where: { id: BigInt(req.params.id), version: Number(req.header("If-Match")) },
  data: { status: "shipped", version: { increment: 1 } },
});
if (updated.count === 0) return res.status(412).json({ code: "stale_version" });
return res.json({ id: req.params.id, status: "shipped" });
```
- Cache query results by the full query shape under a version key, and bump the version only after the transaction commits.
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
