# Database internals

> **In short:** transactions keep concurrent work correct. B-tree indexes trade write cost for fast lookups and ordered scans.

## Transactions and ACID

- **Transaction:** reads and writes treated as one unit. Commit makes changes durable and visible. Rollback discards them.
- **Atomicity:** all statements take effect, or none do.
- **Consistency:** the transaction moves the database between states that satisfy its constraints.
- **Isolation:** concurrent transactions do not interfere arbitrarily. Result matches some serial order.
- **Durability:** once commit is acknowledged, changes survive a crash. Write-ahead logging flushes the log record before acknowledgment.

## Isolation levels

| Level | What queries see | Main risk |
| --- | --- | --- |
| Read uncommitted | Can read uncommitted changes from other transactions | Dirty reads |
| Read committed | Only committed rows, fresh snapshot per statement. Postgres default | Row can change between two statements |
| Repeatable read | One snapshot for the transaction. Prevents dirty and non-repeatable reads | Snapshot isolation can still allow write skew |
| Serializable | Committed result matches some serial execution | Serialization failure; application retries |

Anomalies:

- **Dirty read:** reading data from an uncommitted transaction.
- **Non-repeatable read:** re-reading a row returns a different committed value.
- **Phantom read:** repeating a query returns new rows matching the filter.
- **Lost update:** two transactions read the same value and write back from stale reads. One update disappears.
- **Write skew:** two transactions read overlapping data, write disjoint rows, and together break an invariant each checked.

## Concurrency control

- **Two-phase locking:** acquire locks as needed, release at commit or rollback. Shared locks allow readers. Exclusive locks allow one writer.
- **Deadlock:** transactions wait in a cycle for locks. The database detects it and aborts one transaction.
- **MVCC:** a write creates a new row version. Readers use a snapshot of committed versions. Reads do not block writes, writes do not block reads.
- Old versions stay until no active snapshot can see them, then vacuum or purge reclaims them.
- Concurrent updates to the same row still conflict. The second writer waits, then updates or fails depending on isolation level.
- In Postgres read committed, the second writer re-evaluates its `WHERE` condition after the first writer commits.

## B-trees

- **B-tree:** self-balancing multiway search tree. Sorted keys in each node. Internal nodes route searches. Leaves hold data or row pointers.
- **B+tree:** the variant most database indexes use. Internal nodes hold separator keys. All values live in leaves, linked in key order for range scans.
- Nodes match disk page size, so one node read is one page I/O and branching factor is high.
- All leaves sit at the same depth. Height is O(log n). A few levels cover millions of keys.
- Search compares keys at each node and follows child pointers, then searches inside the leaf.
- Insert goes to the target leaf. A full node splits in two, separator moves up, and splits can propagate to the root, increasing height.
- Delete removes the key. Underfull nodes borrow from a sibling or merge. The root can shrink and lower height.

## Indexes

- **Index:** separate ordered structure mapping column values to row locations. Lookups skip full table scans.
- Clustered index stores rows in index key order. Heap tables keep rows separately and indexes store row pointers.
- Primary key lookups use the primary index. Secondary indexes store the primary key or row locator to reach the row.
- Composite index on `(a, b, c)` supports predicates and ordering on `a`, `(a, b)`, and `(a, b, c)` by the leftmost prefix rule. Filtering only on `b` cannot seek efficiently.
- Equality on leading columns can be followed by a range on the next column. A range on `a` stops the seek from using later columns.
- Covering index contains every column a query needs. The database answers from the index without reading table rows.
- B-tree indexes support equality, ranges, `ORDER BY`, `MIN`, and `MAX`. Hash indexes support equality only.
- High-selectivity predicates such as unique IDs benefit most. Low-selectivity ones such as boolean flags usually need a table scan.
- Planner compares estimated costs. On small tables or queries returning many rows, a sequential scan is often cheaper than random index I/O.
- Every index adds write cost: insert, update of indexed columns, and delete update every affected index.
- A unique index enforces uniqueness and serves lookups.
- Planner estimates use table statistics. Stale statistics can produce a poor plan.
