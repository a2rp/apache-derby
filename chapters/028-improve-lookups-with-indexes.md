# Chapter 028 - Improve Lookups with Indexes

## What you will learn

- Understand how an index helps locate rows.
- Create single-column, composite, and unique indexes.
- Choose useful index columns for common queries.
- Balance faster reads against storage and write cost.
- Inspect query behavior and remove an unnecessary index.

## 1. What is an index?

An index is an additional data structure that helps the database find rows by selected column values. A book index lets you find a topic without reading every page. A database index can help a query locate matching rows without scanning every row in a table.

An index does not change the logical table contents. It uses extra storage and must be maintained when indexed data changes.

## 2. Create an index

~~~sql
CREATE INDEX book_title_idx
ON book (title);
~~~

This may help queries that search or sort by title:

~~~sql
SELECT book_id, title
FROM book
WHERE title = 'River Atlas';
~~~

The optimizer decides whether to use the index. The existence of an index does not force its use.

## 3. Index frequently searched columns

Good candidates often include columns used in:

- Equality filters.
- Range filters.
- Join conditions.
- Sorting or grouping when it helps a real query.

~~~sql
CREATE INDEX order_customer_date_idx
ON sales_order (customer_id, ordered_on);
~~~

This composite index can help a query filtering by customer and then ordering or filtering by date. Design indexes from actual query patterns, not from a rule that every column needs one.

Primary keys and unique constraints are typically backed by indexes managed by Derby. Avoid creating a duplicate index with the same purpose.

## 4. Composite indexes and column order

A composite index stores keys from several columns in a defined order.

~~~sql
CREATE INDEX loan_member_due_idx
ON loan (member_id, due_on);
~~~

The leading column matters. This index is generally most useful for queries that constrain member_id, such as:

~~~sql
SELECT loan_id, due_on
FROM loan
WHERE member_id = 42
ORDER BY due_on;
~~~

A query filtering only by due_on may not benefit from the same index as much. Put columns in an order that supports important filters and sort patterns, and validate with the query plan.

## 5. Unique indexes

A unique index prevents duplicate indexed values:

~~~sql
CREATE UNIQUE INDEX member_email_idx
ON member (email);
~~~

A UNIQUE constraint is usually clearer when the rule is part of the data model. Derby will manage the supporting index. Create a standalone unique index when the index itself is the intended mechanism and constraint semantics are understood.

Before creating a unique index, check for duplicates. Existing conflicting data prevents index creation.

## 6. Indexes and write cost

Indexes speed some reads but add work to inserts, updates, and deletes. Each relevant change must update index entries. Too many indexes can slow writes, use more disk, and create maintenance burden.

Avoid indexes on columns that are rarely filtered or joined, especially when a table is small and the index offers no measurable benefit.

## 7. Indexes and selectivity

An index is more useful when a filter narrows many rows to a small subset. A column with only two possible values may be less selective than a unique identifier. The optimizer considers table size, data distribution, and query shape.

This is not an absolute rule. A low-cardinality column can still be useful in a composite index or when one value is rare. Measure with realistic data.

## 8. Check query plans

Use Derby's query plan and diagnostic tools available in your installed release to understand how a query is executed. Compare plans and timing before and after adding an index. Do not assume that a query is slow solely because a table has many rows; inspect the actual query and workload.

Benchmark with representative data, not only a table containing five sample rows.

## 9. Drop an unnecessary index

If an index is no longer useful, remove it after checking dependencies and workload:

~~~sql
DROP INDEX book_title_idx;
~~~

Do not drop an index that supports a primary key or unique constraint by trying to remove the underlying structure directly. Change the constraint through the appropriate DDL operation.

## 10. Keep statistics and workload in mind

The optimizer uses metadata and statistics when choosing access paths. After major data changes, query plans may change. Use Derby's supported diagnostics and statistics mechanisms for the installed release, and monitor important queries after deployment.

## Worked examples

### Example A: Look up an account by email

If email must be unique, define a UNIQUE constraint. The constraint enforces the rule and supports lookups:

~~~sql
ALTER TABLE account
ADD CONSTRAINT account_email_unique UNIQUE (email);
~~~

### Example B: Find orders for one customer by date

~~~sql
CREATE INDEX order_customer_date_idx
ON sales_order (customer_id, ordered_on);
~~~

The first index column matches the equality filter; the second supports ordering or date restrictions within that customer.

### Example C: Avoid an index on every column

A table has name, description, and status. If queries often search by status and no other query uses description, an index on description is likely unnecessary. Gather real query evidence before adding it.

## Exercises with answers

### 1. What does an index add to a database?

**Answer:** An auxiliary structure that can help locate or order rows, at the cost of storage and update work.

### 2. Does an index guarantee that every query will use it?

**Answer:** No. The optimizer chooses an execution plan.

### 3. Why does column order matter in a composite index?

**Answer:** Queries commonly benefit most when they constrain leading index columns.

### 4. What is the tradeoff of adding many indexes?

**Answer:** Reads may improve, but writes and storage use can increase.

### 5. What usually expresses a business uniqueness rule most clearly?

**Answer:** A UNIQUE constraint, which Derby can support with an index.

### 6. When should you drop an index?

**Answer:** When evidence shows it is not useful, after checking constraints, query workload, and dependencies.

### 7. Why benchmark on realistic data?

**Answer:** Tiny sample tables may produce different optimizer choices and do not represent real selectivity or workload.

## Coding challenge: Index a library's common search

The application frequently lists a member's open loans ordered by due date. Create a composite index for the member key and due date. Explain which query pattern it supports and one cost.

### Solution

~~~sql
CREATE INDEX loan_member_due_idx
ON loan (member_id, due_on);
~~~

~~~sql
SELECT loan_id, book_id, due_on
FROM loan
WHERE member_id = ?
  AND returned_on IS NULL
ORDER BY due_on, loan_id;
~~~

The index begins with member_id, which is filtered by equality, followed by due_on, which orders the member's results. The index may help locate and order matching records, but the optimizer decides whether it is beneficial. Every insert or relevant update adds index-maintenance work and storage use. Measure the real query before deciding whether to keep it.

## Chapter recap

- Indexes can help filters, joins, and sorts locate rows efficiently.
- Create indexes to support real query patterns.
- Composite index column order matters.
- Unique constraints express uniqueness rules and are backed by database-managed structures.
- Indexes consume storage and add write cost.
- Use query plans and realistic measurements before and after changes.
