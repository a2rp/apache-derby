# Chapter 024 - Summarize Data with Aggregate Functions

## What you will learn

- Summarize many rows with COUNT, SUM, AVG, MIN, and MAX.
- Group rows with GROUP BY.
- Filter groups with HAVING.
- Understand how NULL values affect aggregates.
- Build useful summary reports.

## 1. What is an aggregate?

A scalar function transforms a value in each row. An aggregate summarizes values across a set of rows and returns a summary.

~~~sql
SELECT COUNT(*) AS book_count
FROM book;
~~~

This returns one row containing the number of books.

## 2. Common aggregate functions

- COUNT(*) counts rows.
- COUNT(column) counts non-NULL values in that column.
- COUNT(DISTINCT column) counts unique non-NULL values.
- SUM(column) adds non-NULL numeric values.
- AVG(column) calculates the average of non-NULL numeric values.
- MIN(column) and MAX(column) return the smallest and largest non-NULL values.

~~~sql
SELECT COUNT(*) AS row_count,
       COUNT(discount_rate) AS known_discounts,
       MIN(list_price) AS lowest_price,
       MAX(list_price) AS highest_price,
       AVG(list_price) AS average_price,
       SUM(list_price) AS sum_of_prices
FROM book;
~~~

An aggregate query without GROUP BY summarizes all rows that pass the WHERE condition.

## 3. NULL behavior

Most aggregates ignore NULL values. COUNT(*) still counts a row even if some of its columns are NULL. COUNT(column) skips rows where that column is NULL.

If every input to SUM or AVG is NULL, the result is NULL. COUNT returns zero when there are no counted values. Do not confuse missing values with zero-valued rows.

## 4. Group rows

GROUP BY creates one group for each distinct grouping key. The query returns a summary per group.

~~~sql
SELECT category_id, COUNT(*) AS book_count
FROM book
GROUP BY category_id;
~~~

Each selected column must either be part of the grouping key or be used in an aggregate. Derby checks this rule because an ungrouped value would be ambiguous within a group.

Add a stable order to summaries:

~~~sql
SELECT category_id, COUNT(*) AS book_count
FROM book
GROUP BY category_id
ORDER BY category_id;
~~~

## 5. Group by more than one value

~~~sql
SELECT category_id, published_year, COUNT(*) AS book_count
FROM book
GROUP BY category_id, published_year
ORDER BY category_id, published_year;
~~~

Each distinct pair becomes a group. Choose grouping columns that match the question the report is answering.

## 6. Filter rows before grouping with WHERE

WHERE removes individual rows before the groups are calculated.

~~~sql
SELECT category_id, AVG(list_price) AS average_price
FROM book
WHERE available = TRUE
GROUP BY category_id;
~~~

This calculates each category's average among available books only.

## 7. Filter groups with HAVING

HAVING filters after grouping and aggregation:

~~~sql
SELECT category_id, COUNT(*) AS book_count
FROM book
GROUP BY category_id
HAVING COUNT(*) >= 5;
~~~

This returns only categories with at least five books.

Use WHERE for conditions on individual input rows and HAVING for conditions on groups or aggregate values.

## 8. Count distinct values

~~~sql
SELECT COUNT(DISTINCT category_id) AS category_count
FROM book;
~~~

COUNT(DISTINCT category_id) does not count NULL. To include a missing category as its own reporting group, group by the column and decide how to label the NULL group.

## 9. Aggregate joined data carefully

A join can multiply rows. If a course has several enrollments, joining it to enrollments creates one row per enrollment. COUNT(e.learner_id) then counts those enrollment rows, which may be intended. But joining more one-to-many tables can multiply counts unexpectedly.

Use the correct join and grouping keys. COUNT(DISTINCT key) can help when the business question is distinct people or objects, but it should not conceal an incorrectly designed join.

## 10. Aggregate numeric values safely

SUM and AVG use the column's numeric type. Choose an appropriate precision for stored decimal values. Avoid computing money totals from approximate floating point columns.

For a ratio of totals, calculate SUM(numerator) divided by SUM(denominator), if that matches the metric. Averaging individual ratios often produces a different result.

## Worked examples

### Example A: Total stock units by category

~~~sql
SELECT category_id, SUM(quantity) AS units_in_stock
FROM stock_item
GROUP BY category_id
ORDER BY category_id;
~~~

Each category has one total.

### Example B: Average price of available books

~~~sql
SELECT AVG(list_price) AS average_available_price
FROM book
WHERE available = TRUE;
~~~

WHERE filters source rows before the aggregate is calculated.

### Example C: Customers with at least three orders

~~~sql
SELECT customer_id, COUNT(*) AS order_count
FROM sales_order
GROUP BY customer_id
HAVING COUNT(*) >= 3
ORDER BY order_count DESC, customer_id;
~~~

HAVING filters the grouped results. ORDER BY sorts the final summaries.

### Example D: Empty input

If the table is empty, COUNT(*) returns zero. SUM and AVG return NULL because there are no non-NULL values to aggregate. Use COALESCE only when the report's definition says that an empty total should display as zero.

## Exercises with answers

### 1. What is the difference between COUNT(*) and COUNT(column)?

**Answer:** COUNT(*) counts rows. COUNT(column) counts only rows where that column is not NULL.

### 2. Which clause filters rows before aggregation?

**Answer:** WHERE.

### 3. Which clause filters groups after aggregation?

**Answer:** HAVING.

### 4. Can a SELECT column appear outside GROUP BY and outside an aggregate?

**Answer:** Generally no, because its value would not be uniquely defined within each group.

### 5. Do SUM and AVG count NULL as zero?

**Answer:** No. They ignore NULL input values. If all inputs are NULL or no rows exist, their result is NULL.

### 6. What does COUNT(DISTINCT category_id) count?

**Answer:** The number of unique non-NULL category IDs.

### 7. Why can a join produce an unexpectedly high COUNT?

**Answer:** A join can multiply rows, especially when multiple one-to-many relationships are joined. Grouping and counting should match the intended entity.

## Coding challenge: Build a category sales report

Return each category name, number of products, total units sold, and total sales amount. Include only categories with sales above 1000.00 and order from highest sales to lowest. Assume CATEGORY, PRODUCT, and SALE_LINE are joined by their IDs.

### Solution

~~~sql
SELECT c.category_name,
       COUNT(DISTINCT p.product_id) AS product_count,
       SUM(sl.quantity) AS units_sold,
       SUM(sl.quantity * sl.unit_price) AS sales_total
FROM category c
JOIN product p ON p.category_id = c.category_id
JOIN sale_line sl ON sl.product_id = p.product_id
GROUP BY c.category_id, c.category_name
HAVING SUM(sl.quantity * sl.unit_price) > 1000.00
ORDER BY sales_total DESC, c.category_name;
~~~

COUNT(DISTINCT p.product_id) counts products even if a product has multiple sale lines. Units and sales sum the sale lines. Grouping by category ID and name makes each category a distinct group. The HAVING clause filters the summarized result.

## Chapter recap

- Aggregates summarize values across rows.
- COUNT(*) counts rows; COUNT(column) ignores NULL values.
- GROUP BY produces one summary per group key.
- WHERE filters source rows; HAVING filters groups.
- Join cardinality can multiply rows and distort counts.
- SUM and AVG return NULL when there are no non-NULL values.
