# Chapter 022 - Use SQL Operators, Expressions, and NULL

## What you will learn

- Build expressions from values, columns, and operators.
- Use arithmetic, comparison, and logical operators.
- Understand precedence and use parentheses.
- Work safely with NULL and three-valued logic.
- Use CASE and COALESCE to express common value rules.

## 1. An expression produces a value

An SQL expression combines constants, column values, functions, and operators. For example, quantity multiplied by unit_price calculates a value for each row.

~~~sql
SELECT sku, quantity * unit_price AS stock_value
FROM stock_item;
~~~

Expressions appear in SELECT, WHERE, ORDER BY, and other parts of a query. Their result type depends on the input types and operator.

## 2. Arithmetic operators

Common arithmetic operators are addition, subtraction, multiplication, division, and remainder where supported.

~~~sql
SELECT 12 + 4 AS added,
       12 - 4 AS subtracted,
       12 * 4 AS multiplied;
~~~

Integer division may discard a fractional part depending on operand types. Cast or use a decimal operand when a fractional result is needed.

~~~sql
SELECT CAST(7 AS DECIMAL(8, 2)) / 2 AS half_value;
~~~

Division by zero is an error. Validate the divisor or use a conditional expression to avoid invalid calculations.

## 3. Comparison operators

Comparison expressions produce a truth value, or UNKNOWN when NULL makes the comparison unknown.

~~~sql
SELECT product_id
FROM product
WHERE price >= 10.00;
~~~

Common comparisons are equal, not equal, less than, less than or equal, greater than, and greater than or equal. Text comparisons depend on collation.

## 4. Logical operators

AND, OR, and NOT combine conditions. Use parentheses to show the intended grouping:

~~~sql
WHERE (status = 'READY' OR status = 'RETRY')
  AND attempt_count < 3
~~~

Explicit grouping is easier to review and safer when a condition changes later.

## 5. NULL and UNKNOWN

NULL means missing, unknown, or not applicable. It is not equal to any ordinary value, including another NULL.

~~~sql
-- Incorrect for finding missing values:
WHERE completed_at = NULL

-- Correct:
WHERE completed_at IS NULL
~~~

A comparison involving NULL generally produces UNKNOWN. WHERE keeps rows only when the condition is TRUE, so UNKNOWN rows are excluded.

~~~sql
SELECT product_id
FROM product
WHERE price <> 0;
~~~

This excludes a row with NULL price. If unknown prices should also appear, add the condition OR price IS NULL.

## 6. Three-valued logic

For a condition with UNKNOWN:

- TRUE AND UNKNOWN is UNKNOWN.
- FALSE AND UNKNOWN is FALSE.
- TRUE OR UNKNOWN is TRUE.
- FALSE OR UNKNOWN is UNKNOWN.
- NOT UNKNOWN is UNKNOWN.

This explains why NULL can affect compound filters in ways that differ from ordinary two-valued logic.

## 7. COALESCE supplies a fallback

COALESCE returns the first non-NULL expression.

~~~sql
SELECT member_id, COALESCE(nickname, full_name) AS display_name
FROM member;
~~~

The result chooses nickname when present, otherwise full_name. Arguments should have compatible types.

COALESCE is useful for display and calculations, but use it carefully in filtering. Replacing NULL with a made-up value can change sorting or comparison meaning.

## 8. CASE expresses conditional values

~~~sql
SELECT title,
       CASE
           WHEN quantity = 0 THEN 'Out of stock'
           WHEN quantity < 5 THEN 'Low stock'
           ELSE 'Available'
       END AS stock_status
FROM stock_item;
~~~

Conditions are checked in order. The first true branch wins. ELSE handles all other cases; without ELSE, the result can be NULL.

## 9. NULLIF avoids special values

NULLIF(a, b) returns NULL when a equals b, otherwise it returns a. It can help avoid division by zero:

~~~sql
SELECT numerator / NULLIF(denominator, 0) AS ratio
FROM measurement;
~~~

When denominator is zero, the expression yields NULL rather than attempting division. Decide whether an undefined ratio should be shown as NULL, omitted, or handled with a separate CASE result.

## 10. Text expressions

String concatenation syntax and behavior should match the Derby expression rules for the release in use. Keep NULL behavior in mind: concatenating with a NULL operand can yield NULL depending on the expression.

For portable application logic, build display text in Java when it is purely presentational. Keep SQL expressions for filtering and database calculations.

## 11. Operator precedence and parentheses

Consider this condition:

~~~sql
WHERE status = 'READY'
   OR status = 'RETRY' AND attempt_count < 3
~~~

AND binds more tightly than OR in standard SQL expression precedence. The condition means READY regardless of attempt count, or RETRY with fewer than three attempts. If both statuses should require fewer than three attempts, write:

~~~sql
WHERE (status = 'READY' OR status = 'RETRY')
  AND attempt_count < 3
~~~

Parentheses are a small cost that prevent expensive misunderstandings.

## Worked examples

### Example A: Label a score

~~~sql
SELECT learner_id,
       CASE
           WHEN score IS NULL THEN 'Not graded'
           WHEN score >= 60 THEN 'Pass'
           ELSE 'Review'
       END AS result
FROM exam_result;
~~~

The missing value must be tested with IS NULL.

### Example B: Show a missing nickname as a fallback

~~~sql
SELECT COALESCE(nickname, full_name) AS name_to_show
FROM member;
~~~

The first available name is returned.

### Example C: Filter available or unknown stock

~~~sql
SELECT sku, quantity
FROM stock_item
WHERE quantity > 0 OR quantity IS NULL;
~~~

This includes positive quantities and unknown quantities, but not zero or negative quantities.

## Exercises with answers

### 1. What does an SQL expression produce?

**Answer:** A value, such as a number, text value, date, or truth result.

### 2. Why does price = NULL not find rows with missing prices?

**Answer:** Equality comparison with NULL evaluates to UNKNOWN. Use IS NULL.

### 3. What happens to UNKNOWN rows in a WHERE clause?

**Answer:** They are not returned; only TRUE satisfies the filter.

### 4. What does COALESCE(nickname, full_name) return?

**Answer:** nickname if it is not NULL, otherwise full_name.

### 5. Which CASE branch runs when multiple conditions are true?

**Answer:** The first true branch in the listed order.

### 6. How can NULLIF help with a zero denominator?

**Answer:** NULLIF(denominator, 0) returns NULL for zero, preventing a division-by-zero attempt.

### 7. Why use parentheses in a condition with both AND and OR?

**Answer:** To make intended grouping explicit and prevent precedence mistakes.

## Coding challenge: Calculate a safe completion rate

A table contains completed_count and total_count. Return each team name and a completion rate as a percentage. If total_count is zero or NULL, show NULL. Use CASE to label rates at least 80 as On track, lower rates as Needs attention, and missing rates as No data.

### Solution

~~~sql
SELECT team_name,
       100.0 * completed_count / NULLIF(total_count, 0) AS completion_percent,
       CASE
           WHEN total_count IS NULL OR total_count = 0 THEN 'No data'
           WHEN 100.0 * completed_count / total_count >= 80 THEN 'On track'
           ELSE 'Needs attention'
       END AS progress_label
FROM team_progress;
~~~

NULLIF avoids dividing by zero in the percentage expression. CASE checks missing and zero totals before comparing the calculated rate. The application can format the percentage for display without changing stored values.

## Chapter recap

- Expressions combine values, columns, functions, and operators.
- Use parentheses to show complex logic clearly.
- NULL comparisons yield UNKNOWN; use IS NULL or IS NOT NULL.
- WHERE returns only rows whose condition is TRUE.
- COALESCE selects the first non-NULL value, while CASE expresses ordered conditions.
- NULLIF can turn a special value such as zero into NULL for a safe calculation.
