# SQL

## Model tables

- Move repeated groups or facts about another entity into their own tables; duplicated facts drift.
```sql
CREATE TABLE customers (id bigint PRIMARY KEY, email text UNIQUE NOT NULL);
CREATE TABLE orders (id bigint PRIMARY KEY, customer_id bigint NOT NULL REFERENCES customers(id));
```
- Prefer a generated surrogate primary key; natural keys only when they never change.
- Enforce natural key uniqueness separately.
- Denormalize only for a named read pattern when reads dominate writes, and record what keeps the copy in sync.
- A historical value such as purchase price is a new fact, not duplication.

## Join and aggregate

- When joining one-to-many children, aggregate child columns or pre-aggregate the child.
- Summing a parent column over fanned-out rows multiplies it.
```sql
SELECT i.id, SUM(li.quantity * li.unit_price) AS total
FROM invoices i JOIN invoice_lines li ON li.invoice_id = i.id
GROUP BY i.id;
```
- Find unmatched parents with `LEFT JOIN ... WHERE child.id IS NULL`; an inner join drops them silently.
```sql
SELECT cu.id FROM customers cu
LEFT JOIN invoices i ON i.customer_id = cu.id
WHERE i.id IS NULL;
```
- Filter rows in `WHERE` before grouping and bucket aggregates in `HAVING`.
```sql
SELECT buyer_id, SUM(total_cents) AS spend FROM invoices
WHERE status = 'paid' GROUP BY buyer_id HAVING SUM(total_cents) > 100000;
```
- `COUNT(*)` counts rows; `COUNT(column)`, `SUM`, and `AVG` skip NULLs.
```sql
SELECT COUNT(*) AS all_rows, COUNT(shipped_at) AS shipped_rows FROM invoices;
```

## Rank and window

- Use window functions for running totals, previous-row reads, and latest-per-group.
- Filter window results in an outer query because windows run after `WHERE`.
```sql
SELECT * FROM (
  SELECT i.*, ROW_NUMBER() OVER (PARTITION BY buyer_id ORDER BY placed_at DESC) AS rn
  FROM invoices i
) latest WHERE rn = 1;
```
