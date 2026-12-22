# Data systems

## Schema & migrations

- Keep schema as ordered, versioned migrations in version control; track applied history in the database.
- Enforce cross-row rules with database constraints and unique indexes, not application checks.
- A unique index beats an application existence check: concurrent requests can both pass the check.
- Choose delete behavior deliberately: cascade owned child data, restrict deletion of historical parents.
- Store instants as timezone-aware UTC timestamps, not local wall-clock time.
- Breaking schema changes use expand/contract: expand -> backfill and dual-write -> switch -> contract after old code is gone.
- Never bundle a destructive contract with automatic startup migrations while old instances are live.

## Storage choice

- Start from access patterns, then match storage mechanisms.
- Relational fits when rules span rows and the database must enforce relationships; document fits self-contained aggregates; key-value fits key-only lookup.
- Embedding shared entities duplicates data and creates update anomalies.
- Record storage decisions with alternatives and explicit revisit triggers.

## Identifiers

- UUIDv4 random keys scatter index inserts, causing page splits and expensive writes as the table grows.
- UUIDv7 prefixes a timestamp: inserts stay near index end and support keyset pagination; leaks creation time; same-ms order is not guaranteed.
- Snowflake IDs are compact and ordered but need coordinated machine IDs and clock discipline, and expose sequence information.
- Integer identity keys are compact and ordered but guessable, leak volume, and need a database round trip.
- Choose key shape deliberately for uniqueness, unguessability, ordering, and index size; changing it later is costly.

## Indexes & queries

- An index helps only when the predicate matches its definition, the filter is selective, and its order matches requested order or limit.
- A sequential scan can be optimal on small tables; measure plan cost, not index existence.
- Use `EXPLAIN (ANALYZE, BUFFERS)` for one query; use aggregate query stats sorted by total and mean time for workloads.
- Partial indexes fit queries that imply their predicate; composite indexes cover leading-column lookups; drop redundant single-column indexes.
- Indexes cost writes and can block creation; benchmark under load and build concurrently outside a transaction on large tables.
- Diagnose lock waits via activity and lock views; keep transactions short and set lock/statement timeouts.

## Partitioning & retention

- Partition time-series tables by range on the query and retention key; queries must include that key to prune.
- A unique index on a partitioned table must include the partition key; pre-create future partitions before writes.
- Archive by detaching an expired partition, copying in bounded batches, then dropping it; one transaction per batch avoids mass-delete locks.
- Use a durable job row plus an advisory lock for resumable archive or purge jobs; prevents duplicate work across replicas.

## Caching & freshness

- Cache key must include every query-shaping input: filters, sort, pagination.
- A monotonic version counter invalidates slices atomically; simple and race-safe, but one write evicts all slices.
- Read the invalidation version before the source query and tag the entry with it; later writes bump the version so stale fills are rejected.
- Stale-while-revalidate serves immediately and refreshes in the background; bound staleness with TTL; on cache failure go direct to the source.
- ETag/conditional GET saves bandwidth; a minimum-version token provides read-your-writes. Different problems; use both.
- Coalesce concurrent cold-key loads in-process; the cache is never the source of truth.

## Transactions & concurrency

- An application pre-check is not a guard; arbitrate with a database constraint, conditional write, or locked transaction.
- Serializable isolation may abort; retry only transient errors, only idempotent work, and reset tracked state between attempts.
- Optimistic concurrency: expose the row version as a strong ETag, require `If-Match`, and reject stale updates with `412`.
- Claim the scarce target first and take locks in a consistent order; update only when the target is available and the version matches.
- Emit metrics and cache invalidation after commit; `409` means resource conflict, `412` means stale precondition.
