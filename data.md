# Data systems

## Schema changes

- Keep migration files ordered and versioned, and record applied versions in the database.
- For any cross-row or uniqueness rule, add a database constraint or unique index; do not rely on an application existence check that concurrent requests can both pass.
- Choose delete behavior explicitly: cascade owned child rows and restrict deletion of historical parents.
- Store instants in timezone-aware UTC columns; convert to local time only at presentation boundaries.
- For a breaking change, expand, backfill and dual-write, switch reads, then contract after old code is gone; never run the contract step in automatic startup migrations while old instances are live.
```sql
-- Expand: add the new shape and keep the old one during dual-write.
ALTER TABLE orders ADD COLUMN total_cents bigint;

-- Contract: run only after backfill, dual-write, and read switch are complete.
ALTER TABLE orders DROP COLUMN total;
```
- Design persisted and messaged records for backward and forward compatibility: newer readers handle older records, older readers skip unknown fields, and schema tags are never reused or renumbered.

## Storage and keys

- Choose storage from access patterns: relational for cross-row rules, document for self-contained aggregates, and key-value for key-only lookups.
- Use B-tree storage when range scans and in-place updates dominate; use LSM storage when write throughput matters more, and budget for compaction and read amplification.
- Use row storage for transactional access to whole records; use columnar storage for analytical scans over few columns and many rows.
- Choose ID shape deliberately: random UUIDs scatter insert-heavy indexes; time-ordered UUIDv7 or Snowflake IDs keep insert locality but leak creation time, and Snowflake adds machine-ID and clock coordination. Sequential integers are compact but guessable, and changing the shape later is costly.

## Indexes and queries

- Before adding an index, run `EXPLAIN (ANALYZE, BUFFERS)` on the real query, then keep the index only if the plan uses it; add partial indexes for implied predicates, composite indexes for leading columns, and drop redundant single-column indexes.
```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total_cents FROM orders
WHERE customer_id = $1 AND status = 'open'
ORDER BY created_at DESC
LIMIT 50;

CREATE INDEX CONCURRENTLY idx_orders_open
ON orders (customer_id, created_at DESC)
WHERE status = 'open';
```
- A sequential scan can be optimal on small tables; judge plan cost, not index existence.
- For workload tuning, sort aggregate query stats by total and mean time, then tune the queries with the largest total cost.
- Indexes cost writes and can block creation; benchmark under load and build concurrently outside a transaction on large tables.
- Diagnose lock waits through activity and lock views; keep transactions short and set lock and statement timeouts.

## Partitioning and retention

- Partition time-series tables by range on the query and retention key; queries and unique indexes must include that key, and future partitions must exist before writes arrive.
- Archive by detaching an expired partition, copying in bounded batches, then dropping it; commit one batch per transaction.
- Use a durable job row plus an advisory lock so replicas do not duplicate archive or purge work.

## Caching and freshness

- Build every cache key from all query-shaping inputs: filters, sort, and pagination.
- Invalidate slices atomically with a monotonic version: read the version before the source query, tag the entry, and reject fills after a newer write; one write evicts all slices.
- Use stale-while-revalidate only when bounded staleness is acceptable; refresh in the background and fall back to the source when the cache fails.
- Coalesce concurrent cold-key loads in-process; the cache is never the source of truth.

## Transactions and conflicts

- Arbitrate concurrent claims with a database constraint, conditional write, or locked transaction; an application pre-check is not a guard.
- Retry aborted serializable transactions only for transient errors and idempotent work, and reset tracked state between attempts.
- Snapshot isolation still allows write skew; use serializable isolation or explicit locks when an invariant spans multiple rows.
- For optimistic concurrency, expose the row version as a strong ETag, require `If-Match`, and reject stale updates with `412`; use `409` for resource conflicts.
```sql
UPDATE orders
SET status = 'shipped', version = version + 1
WHERE id = $1 AND version = $2
RETURNING version;
```
- Claim the scarce target first and take locks in a consistent order; update only when the target is available and the version matches.
- Emit metrics and cache invalidation only after commit.
