# Data systems

## Schema changes

- Keep migration files ordered and versioned, and record applied versions in the database.
```text
deploy schema:
  apply ordered migrations in version order
  record each applied version
```
- For any cross-row or uniqueness rule, add a database constraint or unique index; do not rely on an application existence check that concurrent requests can both pass.
```text
on insert order with external_id:
  let the unique constraint decide
  map a uniqueness violation to 409
```
- Choose delete behavior explicitly: cascade owned child rows and restrict deletion of historical parents.
```text
on delete parent:
  cascade owned child rows
  restrict deletion when historical records reference it
```
- Store instants in timezone-aware UTC columns; convert to local time only at presentation boundaries.
- For a breaking change, expand, backfill and dual-write, switch reads, then contract after old code is gone; never run the contract step in automatic startup migrations while old instances are live.
```text
migrate orders.total to total_cents:
  1. add total_cents, keep total
  2. backfill in bounded batches
  3. dual-write both, then switch reads
  4. after old code is gone: drop total
```
- Design persisted and messaged records for backward and forward compatibility: newer readers handle older records, older readers skip unknown fields, and schema tags are never reused or renumbered.

## Storage and keys

- Choose storage from access patterns: relational for cross-row rules, document for self-contained aggregates, and key-value for key-only lookups.
- Use B-tree storage when range scans and in-place updates dominate; use LSM storage when write throughput matters more, and budget for compaction and read amplification.
- Use row storage for transactional access to whole records; use columnar storage for analytical scans over few columns and many rows.
- Choose ID shape deliberately: random UUIDs scatter insert-heavy indexes; time-ordered UUIDv7 or Snowflake IDs keep insert locality but leak creation time, and Snowflake adds machine-ID and clock coordination. Sequential integers are compact but guessable, and changing the shape later is costly.
```text
choose id:
  random UUID      → scattered inserts
  UUIDv7/Snowflake → ordered inserts, leaks creation time
  sequence         → compact, predictable
```

## Indexes and queries

- Before adding an index, run `EXPLAIN (ANALYZE, BUFFERS)` on the real query, then keep the index only if the plan uses it; add partial indexes for implied predicates, composite indexes for leading columns, and drop redundant single-column indexes.
```text
before adding index:
  plan ← explain(analyze, buffers) on the real query
  keep it only if the plan uses it for a selective predicate and order
  build large indexes concurrently, with lock_timeout set
```
- A sequential scan can be optimal on small tables; judge plan cost, not index existence.
- For workload tuning, sort aggregate query stats by total and mean time, then tune the queries with the largest total cost.
```text
tune workload:
  sort statements by total_time descending
  inspect the highest total-time queries first
```
- Indexes cost writes and can block creation; benchmark under load and build concurrently outside a transaction on large tables.
- Diagnose lock waits through activity and lock views; keep transactions short and set lock and statement timeouts.
```text
on lock wait:
  inspect active statements and blocking pids
  keep transactions short; set lock_timeout and statement_timeout
```

## Partitioning and retention

- Partition time-series tables by range on the query and retention key; queries and unique indexes must include that key, and future partitions must exist before writes arrive.
```text
events partitioned by range(occurred_at), one per month:
  include occurred_at in queries and unique keys
  create next month's partition before writes arrive
```
- Archive by detaching an expired partition, copying it in bounded batches, then dropping it; commit one batch per transaction.
```text
archive month M:
  detach partition M
  copy in bounded batches
  verify counts, then drop the detached partition
```
- Use a durable job row plus an advisory lock so replicas do not duplicate archive or purge work.
```text
on archive or purge:
  acquire advisory lock "events-archive"
  if not acquired: exit; another replica owns it
```

## Caching and freshness

- Build every cache key from all query-shaping inputs: filters, sort, and pagination.
```text
cache_key = version + customer_id + status + cursor + limit
```
- Invalidate slices atomically with a monotonic version: read the version before the source query, tag the entry, and reject fills after a newer write; one write evicts all slices.
```text
on cached query:
  version ← cache.get("orders:version") or 0
  key ← cache_key(version, query)
  if cached: return cached
  read source; store under version
  after commit: cache.increment("orders:version")
```
- Use stale-while-revalidate only when bounded staleness is acceptable; refresh in the background and fall back to the source when the cache fails.
```text
on cache hit:
  return cached immediately
  refresh in background under a bounded TTL
  on refresh failure: fall back to the source
```
- Coalesce concurrent cold-key loads in-process; the cache is never the source of truth.
```text
on cold key:
  if an in-process load is pending: await it
  else start one load and keep its promise until done
  cache is never the source of truth
```

## Transactions and conflicts

- Arbitrate concurrent claims with a database constraint, conditional write, or locked transaction; an application pre-check is not a guard.
```text
on claim inventory sku:
  update row where sku = key and on_hand > 0
  if no row updated: return 409 conflict
```
- Retry aborted serializable transactions only for transient errors and idempotent work, and reset tracked state between attempts.
```text
on serializable transaction:
  attempt with isolation = serializable
  if serialization failure and work is idempotent: reset state and retry
  otherwise: fail
```
- Snapshot isolation still allows write skew; use serializable isolation or explicit locks when an invariant spans multiple rows.
```text
on invariant spanning rows:
  run at serializable isolation, or lock the deciding rows
  snapshot isolation alone still allows write skew
```
- For optimistic concurrency, expose the row version as a strong ETag, require `If-Match`, and reject stale updates with `412`; use `409` for resource conflicts.
```text
on PATCH order with If-Match:
  version ← If-Match header
  update order where id = id and version = version
  if no row: return 412 stale_version
  return updated order
```
- Claim the scarce target first and take locks in a consistent order; update only when the target is available and the version matches.
```text
on inventory update:
  lock the scarce inventory row first
  take other locks in consistent order
```
- Emit metrics and cache invalidation only after commit.
