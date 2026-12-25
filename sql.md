# SQL

## Model tables

- Store each fact once.
- Keep an entity's attributes in its table.
- Move repeated groups or facts about another entity into their own tables.
```sql
CREATE TABLE customers (id bigint PRIMARY KEY, email text UNIQUE NOT NULL);
CREATE TABLE orders (id bigint PRIMARY KEY, customer_id bigint NOT NULL REFERENCES customers(id));
```
- Duplicated facts drift on update.
- Prefer a generated surrogate primary key.
- Use a natural key only if that business value never changes.
- Enforce the natural key's uniqueness separately.
- Denormalize only for a named read pattern when reads dominate writes.
- Record what keeps the copy in sync.
- A historical value such as the price at purchase is a new fact, not duplication.

## Join and aggregate

- When a parent joins a one-to-many child, aggregate only child columns or pre-aggregate the child first.
```sql
SELECT i.id, SUM(li.quantity * li.unit_price) AS total
FROM invoices i JOIN invoice_lines li ON li.invoice_id = i.id
GROUP BY i.id;
```
- Summing a parent column over fanned-out rows multiplies it.
- Use `LEFT JOIN` with `WHERE child.id IS NULL` to find parent rows with no match.
```sql
SELECT cu.id FROM customers cu
LEFT JOIN invoices i ON i.customer_id = cu.id
WHERE i.id IS NULL;
```
- An inner join drops unmatched parents silently.
- Filter rows in `WHERE` before grouping.
- Bucket conditions in `HAVING`.
```sql
SELECT buyer_id, SUM(total_cents) AS spend FROM invoices
WHERE status = 'paid' GROUP BY buyer_id HAVING SUM(total_cents) > 100000;
```
- Aggregates belong in `HAVING`, never `WHERE`.
- Use `COUNT(*)` for row counts.
- `COUNT(column)` skips NULLs, as do `SUM` and `AVG`.
```sql
SELECT COUNT(*) AS all_rows, COUNT(shipped_at) AS shipped_rows FROM invoices;
```

## Rank and window

- Use a window function for running totals, previous-row reads, and latest-per-group.
- Filter on the window result in an outer query because windows run after `WHERE`.
```sql
SELECT * FROM (
  SELECT i.*, ROW_NUMBER() OVER (PARTITION BY buyer_id ORDER BY placed_at DESC) AS rn
  FROM invoices i
) latest WHERE rn = 1;
```
