# Data systems

## Schema & migrations

- Track schema in ordered, versioned migrations and record applied versions in the database.
- Enforce cross-row rules with database constraints and unique indexes; application existence checks lose to concurrent requests.
- Choose delete behavior deliberately: cascade owned child data and restrict deletion of historical parents.
- Store instants as timezone-aware UTC timestamps, not local wall-clock time.
- Run breaking changes as expand, backfill and dual-write, switch reads, then contract after old code is gone; never bundle that contract with automatic startup migrations while old instances are live.

## Storage choice

- Choose storage from access patterns: relational for cross-row rules, document for self-contained aggregates, and key-value for key-only lookups.

## Identifiers

- Avoid random UUID keys on insert-heavy tables; they scatter index writes and split pages.
- Use time-ordered IDs when insert locality and keyset pagination matter; UUIDv7 leaks creation time without same-millisecond ordering, and Snowflake needs coordinated machine IDs and clock discipline.
- Sequential integers are compact but guessable and revealing; pick the key shape deliberately because changing it later is costly.

## Indexes & queries

- Index only when the predicate matches, the filter is selective, and the order serves the query; use partial indexes for implied predicates, composite indexes for leading columns, and drop redundant single-column indexes.
- Use `EXPLAIN (ANALYZE, BUFFERS)` to check plan cost, since a sequential scan can be optimal on small tables; aggregate query stats sorted by total and mean time for workloads.
- Indexes cost writes and can block creation; benchmark under load and build concurrently outside a transaction on large tables.
- Diagnose lock waits through activity and lock views; keep transactions short and set lock and statement timeouts.

## Partitioning & retention

- Partition time-series tables by range on the query and retention key; queries and unique indexes must include it, and future partitions must exist before writes arrive.
- Archive by detaching an expired partition, copying in bounded batches, then dropping it; use one transaction per batch.
- Use a durable job row plus an advisory lock so replicas do not duplicate archive or purge work.

## Caching & freshness

- Include every query-shaping input in the cache key: filters, sort, and pagination.
- Invalidate slices atomically with a monotonic version: read the version before the query, tag the entry, and reject fills after a newer write. One write evicts all slices.
- Use stale-while-revalidate only when bounded staleness is acceptable; refresh in the background and fall back to the source on cache failure.
- Coalesce concurrent cold-key loads in-process; the cache is never the source of truth.

## Transactions & concurrency

- Arbitrate concurrent claims with a database constraint, conditional write, or locked transaction; an application pre-check is not a guard.
- Retry aborted serializable transactions only for transient errors and idempotent work, and reset tracked state between attempts.
- For optimistic concurrency, expose the row version as a strong ETag, require `If-Match`, and reject stale updates with `412`; use `409` for resource conflicts.
- Claim the scarce target first and take locks in a consistent order; update only when the target is available and the version matches.
- Emit metrics and cache invalidation only after commit.
