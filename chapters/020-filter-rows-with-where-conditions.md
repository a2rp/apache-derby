# Chapter 020 - Filter Rows with WHERE Conditions

## What you will learn

- Use WHERE to select only rows that meet a condition.
- Compare values with comparison operators.
- Combine conditions with AND, OR, and NOT.
- Filter ranges, lists, text patterns, and NULL values.
- Avoid common logic and NULL mistakes.

## 1. Why filter rows?

A table may contain thousands of records, while a page needs only active members or books in one category. WHERE states which rows should be returned.

~~~sql
SELECT member_id, full_name
FROM member
WHERE active = TRUE;
~~~

The condition is evaluated for each row. Rows for which it is true appear in the result. Rows where it is false or unknown do not appear.

## 2. Comparison operators

Common comparisons include:

- Equal to: =
- Not equal to: <>
- Less than: <
- Less than or equal to: <=
- Greater than: >
- Greater than or equal to: >=

~~~sql
SELECT title, list_price
FROM book
WHERE list_price >= 20.00;
~~~

Use a numeric literal for a numeric column and a quoted literal for text. Keeping types aligned makes the intent clear.

## 3. Combine conditions with AND and OR

AND requires both conditions to be true. OR requires either to be true.

~~~sql
SELECT title, list_price
FROM book
WHERE list_price >= 10.00
  AND list_price <= 30.00;
~~~

~~~sql
SELECT title
FROM book
WHERE category_id = 2 OR category_id = 5;
~~~

Use parentheses whenever a condition mixes AND and OR:

~~~sql
SELECT title
FROM book
WHERE (category_id = 2 OR category_id = 5)
  AND list_price < 40.00;
~~~

Parentheses make the intended logic visible and prevent errors about operator precedence.

## 4. NOT reverses a condition

~~~sql
SELECT title
FROM book
WHERE NOT (list_price < 10.00);
~~~

For a nullable value, NOT does not turn unknown into true. A row with NULL price still does not satisfy this condition. Handle NULL explicitly if those rows should be included.

## 5. BETWEEN checks an inclusive range

~~~sql
SELECT title, list_price
FROM book
WHERE list_price BETWEEN 10.00 AND 25.00;
~~~

BETWEEN includes both endpoints. It is equivalent to list_price >= 10.00 AND list_price <= 25.00. For exclusive bounds, write the comparisons directly.

## 6. IN matches one of several values

~~~sql
SELECT title, category_id
FROM book
WHERE category_id IN (1, 3, 7);
~~~

IN is easier to read than several OR expressions. NOT IN excludes listed values, but it has surprising behavior if the list or compared data involves NULL. Prefer a carefully checked list or use NOT EXISTS for a related subquery pattern.

## 7. Search text with LIKE

LIKE matches a text pattern:

- Percent matches zero or more characters.
- Underscore matches one character.

~~~sql
SELECT full_name
FROM member
WHERE full_name LIKE 'An%';
~~~

This finds names beginning with An. For a single character between two parts:

~~~sql
SELECT code
FROM product
WHERE code LIKE 'A_7';
~~~

Pattern matching follows the database's character comparison and collation rules. If text contains a wildcard and you need it literally, use a LIKE escape character.

## 8. Filter NULL values correctly

NULL represents missing or unknown information. Use IS NULL and IS NOT NULL:

~~~sql
SELECT member_id, email
FROM member
WHERE email IS NULL;
~~~

Do not write email = NULL. Comparisons with NULL evaluate to unknown, not true or false. IS NULL is the correct test.

## 9. Three-valued logic

SQL conditions can be TRUE, FALSE, or UNKNOWN. If a nullable column is compared to a value, a NULL row usually produces UNKNOWN.

~~~sql
SELECT item_id
FROM inventory
WHERE quantity > 0;
~~~

Rows with a NULL quantity are not returned. If unknown quantities should also be included, write:

~~~sql
WHERE quantity > 0 OR quantity IS NULL
~~~

Decide what unknown means for each business rule. Do not silently treat NULL as zero unless that is genuinely the rule.

## 10. Filter dates and timestamps

Use typed date and timestamp values rather than relying on ambiguous text formats. JDBC prepared statements can bind date and time values safely.

~~~sql
SELECT appointment_id, appointment_day
FROM appointment
WHERE appointment_day >= DATE('2026-01-01');
~~~

For timestamp ranges, prefer a half-open interval: start is included, next period's start is excluded.

~~~sql
WHERE created_at >= TIMESTAMP('2026-01-01 00:00:00')
  AND created_at <  TIMESTAMP('2026-02-01 00:00:00')
~~~

This includes every time in January, including fractional seconds on the last day.

## 11. Use parameters from Java

Never join raw user input into a SQL string. Use placeholders with PreparedStatement:

~~~java
String sql = "SELECT member_id, full_name FROM member WHERE email = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setString(1, email);
    try (ResultSet rows = statement.executeQuery()) {
        while (rows.next()) {
            System.out.println(rows.getString("full_name"));
        }
    }
}
~~~

The question mark is a value parameter, not a placeholder for a table or column name. For dynamic identifiers, choose from a fixed allow-list.

## Worked examples

### Example A: Books in a price range

~~~sql
SELECT title, list_price
FROM book
WHERE list_price BETWEEN 5.00 AND 15.00
ORDER BY list_price, title;
~~~

The endpoints are included and the result is ordered explicitly.

### Example B: Active members with no email

~~~sql
SELECT member_id, full_name
FROM member
WHERE active = TRUE
  AND email IS NULL;
~~~

Both conditions must hold.

### Example C: Search by prefix

~~~sql
SELECT product_id, product_name
FROM product
WHERE product_name LIKE 'Desk%';
~~~

The percent wildcard matches any suffix, including no suffix.

### Example D: Exclude selected states

If state is guaranteed NOT NULL, use NOT IN with a list. If it can be NULL and unknown states should remain visible, add OR state IS NULL explicitly.

## Exercises with answers

### 1. Which clause filters rows?

**Answer:** WHERE.

### 2. Does BETWEEN include its start and end values?

**Answer:** Yes, both endpoints are included.

### 3. What is the correct way to find missing email values?

**Answer:** WHERE email IS NULL.

### 4. What does percent mean in a LIKE pattern?

**Answer:** It matches zero or more characters.

### 5. Why put parentheses around mixed AND and OR conditions?

**Answer:** To express the intended grouping clearly and avoid relying on operator precedence.

### 6. What happens to NULL in quantity > 0?

**Answer:** The condition is UNKNOWN, so the row is not returned.

### 7. Why use PreparedStatement for a user-provided search value?

**Answer:** It binds the value separately from SQL syntax and prevents input from being interpreted as part of the query.

## Coding challenge: Find available library books

Write a query returning books that are available, cost no more than a supplied maximum, and have a title starting with A or T. Order by title. Include Java code binding the maximum price.

### Solution

~~~sql
SELECT book_id, title, list_price
FROM book
WHERE available = TRUE
  AND list_price <= ?
  AND (title LIKE 'A%' OR title LIKE 'T%')
ORDER BY title, book_id;
~~~

~~~java
String sql =
    "SELECT book_id, title, list_price " +
    "FROM book " +
    "WHERE available = TRUE AND list_price <= ? " +
    "AND (title LIKE 'A%' OR title LIKE 'T%') " +
    "ORDER BY title, book_id";

try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setBigDecimal(1, new BigDecimal("30.00"));

    try (ResultSet rows = statement.executeQuery()) {
        while (rows.next()) {
            System.out.println(rows.getInt("book_id") + " "
                    + rows.getString("title") + " "
                    + rows.getBigDecimal("list_price"));
        }
    }
}
~~~

The parentheses make the title choices apply only to available rows within the price limit. BigDecimal preserves the exact decimal price value.

## Chapter recap

- WHERE filters rows using a condition.
- AND, OR, and NOT combine or reverse conditions.
- BETWEEN includes both endpoints; IN checks a list; LIKE uses wildcards.
- SQL uses three-valued logic when NULL is involved.
- Use IS NULL and IS NOT NULL instead of equality comparisons with NULL.
- Bind values with PreparedStatement rather than assembling SQL from user input.
