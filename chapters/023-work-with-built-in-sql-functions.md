# Chapter 023 - Work with Built-in SQL Functions

## What you will learn

- Use built-in functions to transform values inside a query.
- Clean and inspect text with common character functions.
- Perform numeric calculations and rounding.
- Use date and time values in queries.
- Understand NULL behavior, result types, and function nesting.

## 1. What is a SQL function?

A function receives one or more values and returns a result. Functions can be used in SELECT lists, WHERE conditions, ORDER BY clauses, and expressions.

~~~sql
SELECT UPPER(full_name) AS uppercase_name
FROM member;
~~~

The function transforms the value returned by the query. It does not change the stored name.

## 2. Text functions

Common text functions include:

- UPPER and LOWER change letter case.
- LENGTH reports a character length.
- TRIM removes leading and trailing spaces.
- SUBSTR extracts part of a string.

~~~sql
SELECT UPPER(title) AS title_upper,
       LOWER(title) AS title_lower,
       LENGTH(title) AS title_length,
       TRIM(title) AS cleaned_title
FROM book;
~~~

Use text functions for search, normalization, and display. Test how character length behaves for the character sets your application stores.

Extract a substring:

~~~sql
SELECT SUBSTR(product_code, 1, 3) AS prefix
FROM product;
~~~

Positions are counted from the start of the value. Check the function's exact syntax and behavior in the Derby release used by the application.

## 3. Search after normalizing case

A case-normalized comparison can provide case-insensitive matching:

~~~sql
SELECT member_id, full_name
FROM member
WHERE LOWER(full_name) = LOWER(?);
~~~

This is simple for learning, but applying a function to a column can affect index use. For large tables, decide on a consistent normalized search value or a suitable indexed design.

## 4. Numeric functions

Common numeric functions can transform or inspect values:

~~~sql
SELECT ABS(-12) AS positive_value;
SELECT SQRT(81) AS square_root;
SELECT MOD(17, 5) AS remainder;
~~~

ABS returns a non-negative magnitude. SQRT returns a square root. MOD returns a remainder.

Round a decimal value:

~~~sql
SELECT ROUND(unit_price, 2)
FROM product;
~~~

Rounding for display and rounding for financial rules are different decisions. Store exact decimal amounts and apply the business rounding rule at the correct step.

## 5. Aggregate functions are a separate group

COUNT, SUM, AVG, MIN, and MAX summarize multiple rows. They are introduced in detail in the aggregate chapter. A scalar function such as UPPER transforms each row independently; an aggregate summarizes a set of rows.

~~~sql
SELECT COUNT(*) FROM book;
~~~

## 6. Date and time functions

Derby provides current date, time, and timestamp values:

~~~sql
VALUES CURRENT_DATE;
VALUES CURRENT_TIME;
VALUES CURRENT_TIMESTAMP;
~~~

These expressions can be used to record when a row is created:

~~~sql
INSERT INTO audit_event (event_id, event_time)
VALUES (1, CURRENT_TIMESTAMP);
~~~

Use typed date and time columns. Avoid storing dates as text just so a function can parse them later.

## 7. NULL and functions

Many functions return NULL when an input is NULL. COALESCE is designed to choose the first non-NULL argument:

~~~sql
SELECT COALESCE(nickname, full_name)
FROM member;
~~~

Do not assume every function handles NULL the same way. Check the result rules for a function before relying on it in an important expression.

## 8. Nest functions carefully

Functions can be nested:

~~~sql
SELECT UPPER(TRIM(full_name)) AS normalized_name
FROM member;
~~~

The innermost function runs first. Nesting can be useful, but a long expression may be hard to maintain. Give complex expressions an alias or compute them in a clear application layer.

## 9. Result types and conversions

Function results have data types. For example, LENGTH returns a numeric value, UPPER returns text, and arithmetic functions return numeric results. When assigning a function result to a column or parameter, check that its type and range fit.

Use CAST when an intentional conversion should be explicit:

~~~sql
SELECT CAST(42 AS VARCHAR(8));
~~~

A conversion can fail if the source value cannot be represented in the target type.

## 10. Function use can affect indexes

A predicate such as LOWER(email) = ? may require Derby to evaluate LOWER for many rows. An index on the original email column may not help the same way as a direct equality comparison. Measure query behavior before optimizing, and keep data normalization consistent.

## Worked examples

### Example A: Clean a product label

~~~sql
SELECT TRIM(product_name) AS label
FROM product;
~~~

The result removes spaces at the edges. It does not modify product_name in the table.

### Example B: Find prices that round to a target

~~~sql
SELECT product_id, ROUND(price, 2) AS displayed_price
FROM product
WHERE price >= 10.00;
~~~

The filter uses the stored value and the SELECT expression computes a display value.

### Example C: Create an audit timestamp

~~~sql
INSERT INTO audit_event (event_id, event_time, description)
VALUES (7, CURRENT_TIMESTAMP, 'member created');
~~~

The database supplies the current timestamp as part of the statement.

### Example D: Choose a fallback name

~~~sql
SELECT COALESCE(NULLIF(TRIM(nickname), ''), full_name) AS display_name
FROM member;
~~~

TRIM removes edge spaces, NULLIF converts an empty result into NULL, and COALESCE selects full_name when no nickname remains.

## Exercises with answers

### 1. Does UPPER change the stored value?

**Answer:** No. It changes the result produced by the query.

### 2. What does ABS(-12) return?

**Answer:** 12.

### 3. What does MOD(17, 5) return?

**Answer:** 2, the remainder after division.

### 4. Which expressions return the current date and timestamp?

**Answer:** CURRENT_DATE returns a date, and CURRENT_TIMESTAMP returns a timestamp.

### 5. What does TRIM do?

**Answer:** It removes leading and trailing spaces from a text value.

### 6. How does COALESCE help with a missing nickname?

**Answer:** It returns the first non-NULL argument, so the query can fall back to the full name.

### 7. Why can LOWER(column) affect index use?

**Answer:** The database must evaluate the function on column values, which may not match an index built on the original unmodified values.

## Coding challenge: Format a clean member label

Write a query returning member IDs and display labels. Use the trimmed nickname when it is present and not blank; otherwise use the trimmed full name. Return the label in uppercase.

### Solution

~~~sql
SELECT member_id,
       UPPER(COALESCE(NULLIF(TRIM(nickname), ''),
                      TRIM(full_name))) AS display_label
FROM member;
~~~

TRIM removes spaces at both ends. NULLIF changes a blank nickname into NULL. COALESCE selects the fallback name. UPPER formats the final result. This query reads values without changing stored data.

## Chapter recap

- Built-in functions calculate or transform values in a query.
- Text functions can normalize, trim, measure, or extract characters.
- Numeric functions support arithmetic transformations and rounding.
- Current date and time expressions provide typed temporal values.
- NULL handling differs by function; COALESCE is a deliberate fallback.
- Applying a function to an indexed column can change query performance.
