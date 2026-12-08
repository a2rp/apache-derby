# Chapter 026 - Use Subqueries and Common Query Patterns

## What you will learn

- Place a query inside another SQL statement.
- Use scalar, IN, EXISTS, and correlated subqueries.
- Compare subqueries with joins.
- Use derived tables for staged calculations.
- Avoid common NULL and multiple-row mistakes.

## 1. What is a subquery?

A subquery is a query nested inside another statement. The inner query produces information used by the outer query.

~~~sql
SELECT title
FROM book
WHERE category_id = (
    SELECT category_id
    FROM category
    WHERE category_name = 'History'
);
~~~

Use a subquery when it clearly expresses the question. If the inner query returns more than one value, a scalar equality comparison can fail. Choose IN or another appropriate form when several matches are possible.

## 2. Scalar subqueries

A scalar subquery returns one value: one row and one column.

~~~sql
SELECT product_name, price
FROM product
WHERE price > (
    SELECT AVG(price)
    FROM product
);
~~~

The inner aggregate returns one value. The outer query compares each product price with that average.

A scalar subquery returning multiple rows is an error. Ensure its condition identifies one row or use an operator that accepts multiple rows.

## 3. IN with a subquery

IN tests whether a value appears in the subquery result.

~~~sql
SELECT title
FROM book
WHERE category_id IN (
    SELECT category_id
    FROM category
    WHERE active = TRUE
);
~~~

This returns books belonging to an active category. It is useful when the inner query returns multiple values.

NOT IN can be surprising if the subquery produces NULL. A NULL in the list can make comparisons UNKNOWN. For anti-match queries, NOT EXISTS is often safer.

## 4. EXISTS and NOT EXISTS

EXISTS is true when the subquery returns at least one row:

~~~sql
SELECT c.customer_id, c.customer_name
FROM customer c
WHERE EXISTS (
    SELECT 1
    FROM sales_order o
    WHERE o.customer_id = c.customer_id
);
~~~

The selected constant 1 is conventional because only row existence matters. NOT EXISTS finds rows with no matching child rows:

~~~sql
SELECT c.customer_id, c.customer_name
FROM customer c
WHERE NOT EXISTS (
    SELECT 1
    FROM sales_order o
    WHERE o.customer_id = c.customer_id
);
~~~

## 5. Correlated subqueries

A correlated subquery refers to a value from the outer query. It is conceptually evaluated for each outer row, though the optimizer may transform it.

~~~sql
SELECT c.customer_id, c.customer_name
FROM customer c
WHERE EXISTS (
    SELECT 1
    FROM sales_order o
    WHERE o.customer_id = c.customer_id
      AND o.total_amount > 500.00
);
~~~

The reference c.customer_id connects the inner query to the current customer.

## 6. Compare with a join

An EXISTS query can sometimes be written as a join:

~~~sql
SELECT DISTINCT c.customer_id, c.customer_name
FROM customer c
JOIN sales_order o ON o.customer_id = c.customer_id;
~~~

This join may return a customer several times if the customer has multiple orders. DISTINCT removes duplicates, but an EXISTS query directly states that only existence matters. Choose the form that best expresses the need and test performance on representative data.

## 7. Subqueries in the SELECT list

A scalar subquery can produce a value for each output row:

~~~sql
SELECT c.customer_id,
       c.customer_name,
       (SELECT COUNT(*)
        FROM sales_order o
        WHERE o.customer_id = c.customer_id) AS order_count
FROM customer c;
~~~

This is readable for small summaries, but a grouped join may be more efficient for large result sets. Measure when performance matters.

## 8. Derived tables

A subquery in FROM can act as a temporary result for the surrounding query:

~~~sql
SELECT totals.customer_id, totals.order_total
FROM (
    SELECT customer_id, SUM(total_amount) AS order_total
    FROM sales_order
    GROUP BY customer_id
) totals
WHERE totals.order_total > 1000.00;
~~~

The derived table has an alias, here totals. It is not stored permanently.

## 9. Subquery with comparison to an aggregate

~~~sql
SELECT employee_id, salary
FROM employee
WHERE salary > (
    SELECT AVG(salary)
    FROM employee
);
~~~

This pattern compares each row to a summary of the full table. Add a filter to the inner query if the comparison should be within a department or another group.

## 10. Avoid NULL traps in NOT IN

Suppose the subquery returns values 4 and NULL. Testing item_id NOT IN (4, NULL) cannot be confidently true for ordinary values because the NULL comparison is UNKNOWN.

Use NOT EXISTS:

~~~sql
SELECT p.product_id
FROM product p
WHERE NOT EXISTS (
    SELECT 1
    FROM sale_line s
    WHERE s.product_id = p.product_id
);
~~~

NOT EXISTS tests for the absence of a matching row and is not confused by unrelated NULL values in the subquery result.

## Worked examples

### Example A: Find books priced above the average

~~~sql
SELECT book_id, title, list_price
FROM book
WHERE list_price > (SELECT AVG(list_price) FROM book)
ORDER BY list_price DESC;
~~~

The inner query returns one average, and the outer query filters books.

### Example B: Find members with no loans

~~~sql
SELECT m.member_id, m.full_name
FROM member m
WHERE NOT EXISTS (
    SELECT 1
    FROM loan l
    WHERE l.member_id = m.member_id
);
~~~

This returns members for whom no matching loan exists.

### Example C: Find departments with staff

~~~sql
SELECT d.department_id, d.department_name
FROM department d
WHERE EXISTS (
    SELECT 1
    FROM staff s
    WHERE s.department_id = d.department_id
);
~~~

Only departments with at least one staff row appear.

## Exercises with answers

### 1. What must a scalar subquery return?

**Answer:** One row and one column.

### 2. Which operator checks whether a subquery returns any rows?

**Answer:** EXISTS.

### 3. Why use NOT EXISTS instead of NOT IN when the subquery could contain NULL?

**Answer:** NULL can make NOT IN comparisons UNKNOWN. NOT EXISTS directly tests that no matching row exists.

### 4. What makes a subquery correlated?

**Answer:** It refers to a value from the outer query.

### 5. Does a derived table persist after the query?

**Answer:** No. It is a temporary result used by that statement.

### 6. Why can a join duplicate parent rows?

**Answer:** A parent with multiple matching child rows produces multiple joined pairs.

### 7. What can happen if a scalar subquery returns two rows?

**Answer:** The comparison fails because the scalar expression requires one value.

## Coding challenge: Find products never sold

Write a query returning product ID and name for products that have no matching sale line. Use NOT EXISTS and explain why it is robust.

### Solution

~~~sql
SELECT p.product_id, p.product_name
FROM product p
WHERE NOT EXISTS (
    SELECT 1
    FROM sale_line s
    WHERE s.product_id = p.product_id
)
ORDER BY p.product_name, p.product_id;
~~~

The subquery checks for any sale line tied to the current product. NOT EXISTS returns products with no match. NULL values in unrelated sale_line columns do not make the anti-match condition ambiguous.

## Chapter recap

- A subquery supplies values or tests for an outer statement.
- Scalar subqueries must return one value; IN supports multiple values.
- EXISTS and NOT EXISTS express matching and anti-matching.
- Correlated subqueries refer to outer query values.
- Derived tables provide a temporary named result.
- NOT EXISTS avoids the NULL behavior that can make NOT IN difficult to reason about.
