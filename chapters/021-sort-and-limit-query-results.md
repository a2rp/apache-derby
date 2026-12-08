# Chapter 021 - Sort and Limit Query Results

## What you will learn

- Sort rows with ORDER BY.
- Choose ascending or descending order.
- Use multiple sort keys to break ties.
- Limit the number of returned rows.
- Build stable pages with ordering and offsets.

## 1. Tables do not promise a row order

A table is a set of rows, not a pre-sorted list. Derby may return rows in different orders after an index change, data update, or plan change. If order matters, request it with ORDER BY.

~~~sql
SELECT book_id, title
FROM book
ORDER BY title;
~~~

This sorts titles in ascending order by default. Do not rely on insertion order.

## 2. Ascending and descending order

Use ASC for ascending and DESC for descending:

~~~sql
SELECT title, list_price
FROM book
ORDER BY list_price DESC;
~~~

The highest price appears first. Ascending order starts with smaller values or earlier text values, according to the applicable comparison rules.

## 3. Use multiple sort keys

A second sort key breaks ties in the first:

~~~sql
SELECT category_id, title, book_id
FROM book
ORDER BY category_id ASC, title ASC, book_id ASC;
~~~

Rows are grouped by category, then ordered by title, then by ID. Include a unique key as the final key when every row needs a deterministic position.

## 4. Sort by an expression or selected alias

You can sort by a selected expression:

~~~sql
SELECT title, quantity * unit_price AS stock_value
FROM stock_item
ORDER BY stock_value DESC, title;
~~~

An expression can be useful for derived ordering. Prefer a clear alias so the query is easy to review.

## 5. Fetch only the first rows

Derby supports a row-limiting clause:

~~~sql
SELECT book_id, title
FROM book
ORDER BY title, book_id
FETCH FIRST 5 ROWS ONLY;
~~~

The ordering matters. Without ORDER BY, the five returned rows are not a predictable top five.

Some Derby releases also allow parameter markers in row-limiting clauses, but verify the syntax and driver behavior for the release in use. If the limit is fixed by application logic, a literal is straightforward.

## 6. Offset and pagination

OFFSET skips a number of rows before returning the next page:

~~~sql
SELECT book_id, title
FROM book
ORDER BY title, book_id
OFFSET 10 ROWS
FETCH NEXT 10 ROWS ONLY;
~~~

This requests the third page when each page contains ten rows, using zero-based offset 20 for page three. The example above skips ten and returns the second page.

Calculate the offset carefully:

~~~text
offset = (pageNumber - 1) * pageSize
~~~

Validate pageNumber >= 1 and pageSize within a sensible maximum before constructing a query. Large offsets may require the database to process many earlier rows. For frequently changing or very large data sets, keyset pagination can be more efficient and stable.

## 7. Stable pagination needs a total order

Sorting only by a non-unique title can put equal-title rows in arbitrary order across requests. Add a unique tie-breaker:

~~~sql
ORDER BY title, book_id
~~~

When rows are inserted between page requests, offset pages can still shift. Keyset pagination remembers the last seen sort values and asks for rows after them:

~~~sql
SELECT book_id, title
FROM book
WHERE title > ?
   OR (title = ? AND book_id > ?)
ORDER BY title, book_id
FETCH FIRST 10 ROWS ONLY;
~~~

The exact comparison must match the ordering direction and collation. This approach avoids repeatedly skipping every earlier row, but it is not a direct replacement when users must jump to an arbitrary page number.

## 8. Sorting NULL values

NULL values do not compare like ordinary values. Their position in a sort can depend on the database behavior and query syntax supported by the release. If the application needs a particular presentation order, make the rule explicit using a supported expression, such as a CASE expression:

~~~sql
SELECT member_id, email
FROM member
ORDER BY CASE WHEN email IS NULL THEN 1 ELSE 0 END,
         email,
         member_id;
~~~

This example places non-NULL email values first and missing emails afterward.

## 9. Sorting text

Text ordering depends on character comparison and collation. Alphabetical order can differ for uppercase and lowercase letters or accented characters depending on the configured rules. Test sorting with realistic text from the application's users.

## Worked examples

### Example A: Recent appointments

~~~sql
SELECT appointment_id, starts_at
FROM appointment
ORDER BY starts_at DESC, appointment_id DESC
FETCH FIRST 20 ROWS ONLY;
~~~

This returns up to twenty newest appointments, with an ID tie-breaker.

### Example B: Lowest inventory quantities

~~~sql
SELECT sku, quantity
FROM stock_item
ORDER BY quantity ASC, sku ASC
FETCH FIRST 10 ROWS ONLY;
~~~

This produces a repeatable list of the ten smallest quantities.

### Example C: Page two

For a page size of 25, page two has offset 25:

~~~sql
SELECT book_id, title
FROM book
ORDER BY title, book_id
OFFSET 25 ROWS
FETCH NEXT 25 ROWS ONLY;
~~~

## Exercises with answers

### 1. Is row order guaranteed when ORDER BY is absent?

**Answer:** No. Add ORDER BY when the result must have a predictable order.

### 2. Why should a unique key be the last sort key?

**Answer:** It breaks ties so each row has a deterministic position.

### 3. What is the offset for page 4 when page size is 20?

**Answer:** (4 - 1) * 20 = 60 rows.

### 4. Does FETCH FIRST 5 ROWS ONLY find the five cheapest books without ORDER BY?

**Answer:** No. Add ORDER BY price ascending and a tie-breaker.

### 5. What can happen to offset pages after rows are inserted?

**Answer:** Rows may shift between pages, causing duplicates or omissions across page requests.

### 6. What is keyset pagination based on?

**Answer:** The last row's sort key values, so the next query asks for rows after that position.

### 7. Why define how NULL values should be sorted?

**Answer:** Default NULL ordering may not match the product's desired presentation.

## Coding challenge: Build a stable page query

Write a query for a page of products ordered by price from low to high and then product ID. Return ten rows and skip a calculated offset. Explain how to compute the offset for page 5.

### Solution

~~~sql
SELECT product_id, product_name, price
FROM product
ORDER BY price ASC, product_id ASC
OFFSET 40 ROWS
FETCH NEXT 10 ROWS ONLY;
~~~

For page 5 and page size 10, the offset is (5 - 1) * 10 = 40. The product ID tie-breaker gives rows with equal prices a stable order. In application code, validate the requested page before calculating the offset.

## Chapter recap

- Tables have no guaranteed order; use ORDER BY.
- ASC and DESC control each sort direction.
- Add tie-breakers, ideally a unique key, for stable results.
- FETCH FIRST or FETCH NEXT limits returned rows.
- OFFSET supports page-number pagination but can shift as data changes.
- Keyset pagination uses prior sort values and can be more stable for sequential browsing.
