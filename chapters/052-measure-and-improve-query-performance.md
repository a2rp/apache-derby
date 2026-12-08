# Chapter 052 - Measure and Improve Query Performance

## What you will learn

- Measure database work before changing it.
- Inspect Derby runtime statistics.
- Improve query shape, indexes, and result size.
- Reduce transaction and connection overhead.
- Re-test changes with representative data.

## 1. Measure before optimizing

A query can feel slow because of database execution, lock waits, network transfer, or application processing. Measure each part before changing SQL or properties.

Record the query, parameter values in a sanitized form, result size, elapsed time, concurrency, and dataset size. Compare changes under the same workload.

## 2. Inspect Derby runtime statistics

Derby can capture runtime statistics for statements on a connection. Enable it, execute and fully consume the query, then retrieve the statistics:

~~~sql
CALL SYSCS_UTIL.SYSCS_SET_RUNTIMESTATISTICS(1);

SELECT product_id, product_name
FROM product
WHERE category_id = 3
ORDER BY product_name;

VALUES SYSCS_UTIL.SYSCS_GET_RUNTIMESTATISTICS();

CALL SYSCS_UTIL.SYSCS_SET_RUNTIMESTATISTICS(0);
~~~

The statistics describe the selected plan and operations. Statistics timing can also be enabled for timing details. Use diagnostic capture in a test or controlled investigation because it adds overhead and keeps information per connection.

## 3. Read query plans

Look for table scans, index scans, join order, sorting, and row counts. A table scan can be correct for a small table or a query returning most rows. An index scan can be wasteful if it returns nearly every row and then performs many lookups.

A plan is evidence, not an automatic verdict. Compare it to the actual query time and workload.

## 4. Return less data

Select only the needed columns and rows:

~~~sql
SELECT product_id, product_name
FROM product
WHERE active = TRUE
ORDER BY product_name, product_id
FETCH FIRST 50 ROWS ONLY;
~~~

Avoid fetching every row when the screen displays one page. Stream or paginate large results and close resources promptly.

## 5. Design useful indexes

Indexes can help common filters, joins, and sort orders. Create them based on observed queries. An index adds storage and write work, so measure whether it improves the whole workload.

A composite index should align with the query's leading equality conditions and later range or ordering needs. Do not create duplicate indexes already maintained for primary or unique constraints.

## 6. Write selective predicates

Use conditions that filter rows directly and avoid unnecessary functions on indexed columns when a simple comparison is possible.

~~~sql
WHERE created_at >= ?
  AND created_at < ?
~~~

This range can use an index on created_at. Wrapping the column in a function may prevent the same access path.

Keep data types aligned between parameter and column to reduce unexpected conversions.

## 7. Tune joins and aggregation

Join tables through keys and select only the needed columns. Aggregate after choosing the correct row set. Check whether joins multiply rows before interpreting counts and totals.

If a query uses DISTINCT only to hide duplicates, inspect the join condition and data model.

## 8. Reduce round trips

Use prepared statements, batching for repeated writes, and appropriate fetch behavior for result sets. Do not over-batch tiny requests or return an enormous result to avoid a few extra queries.

Connection pools help server applications reuse connections, but an oversized pool can increase lock contention rather than improve throughput.

## 9. Keep transactions short

Long transactions can hold locks, block other work, and consume connections. Keep unrelated network calls and user interactions outside a transaction.

Use an atomic update or a suitable isolation strategy to preserve correctness without unnecessarily locking broad data sets.

## 10. Keep statistics and data distribution in mind

The optimizer uses metadata and distribution information to choose plans. After large data changes, a plan may no longer fit the workload. Use Derby's supported statistics and diagnostic tools for the installed release.

Always test with realistic row counts and value distribution. A query that is fast against ten rows may behave differently with a million.

## 11. Avoid premature tuning

Do not change several properties at once or add indexes based only on intuition. Make one measured change, verify correctness, compare results, and keep it only if the workload improves.

## Worked examples

### Example A: A query returns too many columns

Change SELECT * to the exact columns displayed. This reduces result transfer and makes the code less sensitive to schema changes.

### Example B: Search is slow by customer and date

Inspect the plan and workload. A composite index beginning with customer_id and followed by order_date may be appropriate if common queries filter by customer and then order by date.

### Example C: Database time versus application time

Measure query execution and result processing separately. If database execution is quick but the page is slow, inspect network transfer, excessive rows, rendering, and application loops.

## Exercises with answers

### 1. What should you do before adding an index?

**Answer:** Measure the slow query, inspect its plan, and understand its filter and sort patterns.

### 2. Why might a table scan be correct?

**Answer:** The table may be small or the query may need most of its rows.

### 3. What does Derby runtime statistics show?

**Answer:** Information about the execution plan and runtime behavior for statements on the connection.

### 4. Why avoid SELECT * in a page query?

**Answer:** It returns unnecessary data and makes the result shape fragile.

### 5. How can long transactions harm performance?

**Answer:** They hold locks and connections longer, increasing contention and waits.

### 6. Why use realistic data when benchmarking?

**Answer:** Row count and value distribution affect optimizer choices and actual query work.

### 7. Why change one tuning factor at a time?

**Answer:** It shows which change caused the measured effect and reduces the chance of masking regressions.

## Coding challenge: Measure a category search

Enable runtime statistics for one connection, run a query that filters by category and orders by name, retrieve the statistics, and outline how you would decide whether an index helps.

### Solution

~~~sql
CALL SYSCS_UTIL.SYSCS_SET_RUNTIMESTATISTICS(1);

SELECT product_id, product_name
FROM product
WHERE category_id = 3
ORDER BY product_name, product_id;

VALUES SYSCS_UTIL.SYSCS_GET_RUNTIMESTATISTICS();

CALL SYSCS_UTIL.SYSCS_SET_RUNTIMESTATISTICS(0);
~~~

Fully consume the result before retrieving the plan statistics. Compare the current plan and elapsed time against a test copy with a candidate index on category_id and product_name. Use representative rows and concurrent workload. Keep the index only if it improves the target workload without unacceptable write cost.

## Chapter recap

- Measure the actual bottleneck before tuning.
- Derby runtime statistics help inspect query plans.
- Reduce rows and columns, use selective filters, and design indexes from workload evidence.
- Keep transactions short and manage connection use responsibly.
- Test against realistic data and concurrency.
- Change one factor at a time and retain improvements only after verification.
