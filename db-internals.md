# Database internals notes

## Transactions and ACID

- Transaction: group of reads and writes treated as one unit. Commit makes its changes durable and visible; rollback discards them.
- Atomicity: all statements in the transaction take effect, or none do.
- Consistency: the transaction moves the database from one state that satisfies its constraints to another.
- Isolation: concurrent transactions do not interfere arbitrarily. The committed result is equivalent to some serial order.
- Durability: once commit is acknowledged, the changes survive a crash. Write-ahead logging flushes the log record before commit is acknowledged.

## Isolation levels and anomalies

- Read uncommitted: a transaction can read rows changed by another transaction that has not committed.
- Read committed: queries see only committed rows, taking a fresh snapshot per statement. PostgreSQL default. A row can change between two statements in the same transaction.
- Repeatable read: the transaction reads from one snapshot. Prevents dirty reads and non-repeatable reads. Snapshot isolation can still allow write skew.
- Serializable: committed result matches some serial execution. The database may abort a transaction with a serialization failure, and the application retries it.
- Dirty read: reading data from an uncommitted transaction.
- Non-repeatable read: re-reading the same row returns different committed values.
- Phantom read: a repeated query returns new rows that match its filter.
- Lost update: two transactions read the same value and write back based on stale reads, so one update disappears.
- Write skew: two transactions read overlapping data, write disjoint rows, and together break an invariant that each checked.

## Concurrency control

- Two-phase locking: transactions acquire locks as needed and release them at commit or rollback. Shared locks allow readers; exclusive locks allow one writer.
- Deadlock: transactions wait in a cycle for locks each other holds. The database detects the cycle and aborts one transaction.
- MVCC: a write creates a new row version. Readers use a snapshot of committed versions, so reads do not block writes and writes do not block reads.
- Old row versions stay until no active snapshot can see them, then vacuum or purge reclaims them.
- Concurrent updates to the same row still conflict. The second writer waits for the first to finish, then applies its update or fails, depending on isolation level.
- In PostgreSQL read committed, the second writer re-evaluates its WHERE condition against the updated row after the first writer commits.

## B-trees

- B-tree: a self-balancing multiway search tree. Keys inside each node are sorted; internal nodes route searches, and leaf nodes hold the data or row pointers.
- B+tree: the variant used by most database indexes. Internal nodes hold only separator keys, all values live in leaves, and leaves are linked in key order for range scans.
- Nodes are sized to match a disk page, so one node read is one page I/O and branching factor is high.
- All leaves sit at the same depth. Height is O(log n); a few levels cover millions of keys.
- Search follows child pointers by comparing the key at each node, then searches within the leaf.
- Insert goes to the target leaf. A full node splits into two, the separator moves up to the parent, and splits can propagate to the root, increasing height.
- Delete removes the key, then underfull nodes borrow from a sibling or merge. The root can shrink and lower height.

## Indexes

- Index: a separate ordered structure mapping column values to row locations, so lookups avoid a full table scan.
- Clustered index stores table rows in index key order. A heap table keeps rows in a separate file and indexes store row pointers.
- Primary key lookups use the primary index. Secondary indexes store the primary key or row locator to reach the row.
- Composite index on `(a, b, c)` supports predicates and ordering on `a`, `(a, b)`, and `(a, b, c)`, following the leftmost prefix rule. A query filtering only on `b` cannot seek efficiently in this index.
- Equality conditions on leading columns can be followed by a range condition on the next column. A range condition on `a` stops the index seek from using later columns.
- Covering index contains every column a query needs, so the database can answer from the index without reading table rows.
- B-tree indexes support equality, ranges, `ORDER BY`, `MIN`, and `MAX`. Hash indexes support equality lookups only.
- High selectivity predicates, such as a unique ID, benefit most from an index. Low-selectivity predicates, such as a boolean flag, usually need a table scan because most rows match.
- The query planner compares estimated costs. On small tables or queries returning a large share of rows, a sequential scan is often cheaper than index random I/O.
- Every index adds write cost: each insert, update of indexed columns, and delete must update every affected index.
- A unique index enforces the uniqueness constraint and also serves lookups.
- Planner estimates depend on table statistics. Stale statistics can produce a poor plan.
