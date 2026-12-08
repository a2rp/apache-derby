# Chapter 019 - Read Data with SELECT

## What you will learn

- Read rows from one table with SELECT.
- Choose columns, use aliases, and calculate expressions.
- Understand result rows and column values.
- Use DISTINCT and simple ordering.
- Build queries that return only useful information.

## 1. SELECT reads data

The SELECT statement asks the database to return data. A basic query names the columns and the table:

~~~sql
SELECT book_id, title
FROM book;
~~~

The database returns one result row for each matching row in the table. A SELECT does not change stored data.

Use explicit column names for normal application queries. The special symbol * asks for all columns:

~~~sql
SELECT * FROM book;
~~~

SELECT * is convenient while exploring but fragile in application code. If a column is added later, the result shape changes. It can also read more data than the program needs.

## 2. Select only the columns you need

~~~sql
SELECT title, list_price
FROM book;
~~~

Returning fewer columns makes the result easier to understand and can reduce data transfer. Choose columns based on the screen or calculation that needs them.

The order of the selected columns determines the order in the result. It does not change the table's stored column order.

## 3. Give result columns aliases

An alias gives an expression or column a more readable heading.

~~~sql
SELECT title AS book_title,
       list_price AS price
FROM book;
~~~

Aliases are useful for calculated expressions too:

~~~sql
SELECT quantity * unit_price AS line_total
FROM invoice_line;
~~~

An alias changes the result label, not the stored column name. In JDBC, read aliased results by the alias or by their position.

## 4. Select expressions and constants

A SELECT can calculate values without reading a table:

~~~sql
VALUES 2 + 3;
VALUES CURRENT_DATE;
~~~

It can also return expressions alongside table columns:

~~~sql
SELECT title, list_price * 1.10 AS price_with_tax
FROM book;
~~~

This calculation demonstrates an idea. Real tax rules can depend on jurisdiction, dates, and rounding policy, so applications should apply the actual business rule rather than assume a fixed rate.

## 5. Remove duplicate result rows with DISTINCT

DISTINCT removes duplicate combinations from the selected columns:

~~~sql
SELECT DISTINCT category_id
FROM book;
~~~

If you select both category_id and title, distinctness applies to the pair of values. It does not mean distinct category IDs alone.

Use DISTINCT when duplicate result rows are not meaningful. Do not use it automatically to hide an incorrect join or duplicate data problem.

## 6. Order results

Without ORDER BY, row order is not guaranteed. If a report or program needs a stable order, request one explicitly.

~~~sql
SELECT book_id, title
FROM book
ORDER BY title;
~~~

You can order by several columns:

~~~sql
SELECT category_id, title
FROM book
ORDER BY category_id, title;
~~~

Use ASC for ascending and DESC for descending order:

~~~sql
SELECT title, list_price
FROM book
ORDER BY list_price DESC, title ASC;
~~~

Rows with equal values in the first sort column use the next column as a tie-breaker. Add a unique key as a final tie-breaker when the application needs fully deterministic ordering.

## 7. Read query results in JDBC

JDBC returns a ResultSet. The cursor starts before the first row. Call next() to move to a row, and then read its columns.

~~~java
String sql = "SELECT book_id, title FROM book ORDER BY book_id";

try (PreparedStatement statement = connection.prepareStatement(sql);
     ResultSet result = statement.executeQuery()) {
    while (result.next()) {
        int id = result.getInt("book_id");
        String title = result.getString("title");
        System.out.println(id + " - " + title);
    }
}
~~~

The ResultSet should be closed after reading. A try-with-resources block closes it and the statement even if the loop throws an exception.

## 8. Read nullable columns

When a numeric or boolean column can be NULL, getInt or getBoolean returns a primitive default for SQL NULL. Immediately call wasNull() after reading to distinguish NULL from zero or false.

~~~java
int score = result.getInt("final_score");
if (result.wasNull()) {
    System.out.println("Score is not available");
} else {
    System.out.println("Score: " + score);
}
~~~

For decimal values, use getBigDecimal. For dates, use the JDBC type that matches the column.

## 9. Aggregate previews

SELECT is also used with aggregate functions such as COUNT and AVG. Detailed grouping and aggregate behavior comes later. For now, a quick count can answer how many rows exist:

~~~sql
SELECT COUNT(*) AS book_count
FROM book;
~~~

COUNT(*) counts rows. Other aggregates may ignore NULL values, which matters when interpreting results.

## 10. Avoid ambiguous column names

When a query uses more than one table, columns may share names. Qualify them with a table name or alias:

~~~sql
SELECT b.book_id, b.title
FROM book b
ORDER BY b.title;
~~~

This style is especially useful with joins. It makes the source of each column clear.

## Worked examples

### Example A: Display a compact book list

~~~sql
SELECT book_id, title, list_price
FROM book
ORDER BY title;
~~~

The result contains only the three requested columns and has a predictable alphabetical order.

### Example B: Show unique categories

~~~sql
SELECT DISTINCT category_id
FROM book
ORDER BY category_id;
~~~

Each category ID appears once in the result.

### Example C: Calculate an inventory value

~~~sql
SELECT sku, quantity, unit_price,
       quantity * unit_price AS inventory_value
FROM stock
ORDER BY sku;
~~~

The calculation is returned but does not store a new inventory_value column.

### Example D: Count all learners

~~~sql
SELECT COUNT(*) AS learner_count
FROM learner;
~~~

An aggregate query returns one row with the count.

## Exercises with answers

### 1. What does SELECT * return?

**Answer:** Every column from the selected table or tables. It is useful for exploration but explicit columns are more stable for application code.

### 2. Does SELECT modify the stored table?

**Answer:** No. SELECT reads and returns data.

### 3. What does DISTINCT remove?

**Answer:** Duplicate combinations of the selected values in the result.

### 4. Is row order guaranteed without ORDER BY?

**Answer:** No. Add ORDER BY when a predictable order matters.

### 5. What does an alias change?

**Answer:** The label of a result column, not the underlying stored column name.

### 6. How can JDBC tell SQL NULL from a numeric zero after getInt?

**Answer:** Call ResultSet.wasNull() immediately after getInt.

### 7. Why should code close its ResultSet?

**Answer:** To release database resources promptly and avoid keeping cursors open unnecessarily.

## Coding challenge: Build a course report

Write a query that returns each course ID, title, and the number of learners enrolled. Include courses with zero enrollments. Then show the JDBC loop that prints course title and count.

### Solution

~~~sql
SELECT c.course_id, c.title, COUNT(e.learner_id) AS learner_count
FROM course c
LEFT JOIN enrollment e ON e.course_id = c.course_id
GROUP BY c.course_id, c.title
ORDER BY c.title, c.course_id;
~~~

The left join preserves courses even if no enrollment exists. COUNT(e.learner_id) counts matching enrollment rows; it returns zero for a course without a match.

~~~java
String sql =
    "SELECT c.course_id, c.title, COUNT(e.learner_id) AS learner_count " +
    "FROM course c LEFT JOIN enrollment e ON e.course_id = c.course_id " +
    "GROUP BY c.course_id, c.title " +
    "ORDER BY c.title, c.course_id";

try (PreparedStatement statement = connection.prepareStatement(sql);
     ResultSet result = statement.executeQuery()) {
    while (result.next()) {
        String title = result.getString("title");
        long count = result.getLong("learner_count");
        System.out.println(title + ": " + count);
    }
}
~~~

The query uses explicit columns, readable aliases, a left join, and a stable order. The JDBC resources close automatically.

## Chapter recap

- SELECT reads data and does not modify the table.
- Select only the columns the application needs.
- Aliases label output columns, while expressions can calculate values.
- DISTINCT removes duplicate selected combinations.
- ORDER BY is required for a predictable result order.
- JDBC ResultSet values are read one row at a time and should be closed.
- Use wasNull after primitive getters when a column can contain NULL.
