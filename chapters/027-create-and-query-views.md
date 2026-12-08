# Chapter 027 - Create and Query Views

## What you will learn

- Create a view from a SELECT query.
- Query a view like a table.
- Replace or remove a view safely.
- Understand when views can be updated.
- Use views to simplify reports and expose a limited set of columns.

## 1. What is a view?

A view is a named query stored in the database. It presents data from one or more underlying tables. A normal view stores the query definition, not a separate copy of every result row.

~~~sql
CREATE VIEW available_book AS
SELECT book_id, title, list_price
FROM book
WHERE available = TRUE;
~~~

Query it like a table:

~~~sql
SELECT title, list_price
FROM available_book
ORDER BY title;
~~~

When the underlying data changes, a query against the view reflects the current data according to the view definition.

## 2. Why use a view?

Views can:

- Reuse a complex query under a clear name.
- Hide columns that a user or report does not need.
- Provide a stable logical shape while the underlying tables change.
- Organize commonly used summaries or filtered subsets.

A view does not automatically make a query faster. Derby still evaluates its underlying query. Use indexes and inspect performance when needed.

## 3. Give view columns clear names

A view's output columns come from its SELECT list. Use explicit aliases for expressions:

~~~sql
CREATE VIEW customer_order_total (customer_id, order_total) AS
SELECT customer_id, SUM(total_amount)
FROM sales_order
GROUP BY customer_id;
~~~

Then:

~~~sql
SELECT customer_id, order_total
FROM customer_order_total
WHERE order_total > 1000.00;
~~~

Clear column names make the view easier to use.

## 4. Join tables in a view

~~~sql
CREATE VIEW enrollment_detail AS
SELECT e.enrollment_id,
       s.student_id,
       s.full_name AS student_name,
       c.course_id,
       c.title AS course_title,
       e.enrolled_on
FROM enrollment e
JOIN student s ON s.student_id = e.student_id
JOIN course c ON c.course_id = e.course_id;
~~~

A consumer can query enrollment_detail without repeating the join each time. The result is still based on the underlying rows.

## 5. Replace a view definition

When the report needs a new column or condition, use the supported view alteration syntax for your Derby release, or drop and recreate the view in a controlled migration.

Dropping a view removes its definition, not the underlying tables. Check dependencies before changing a view that other views or application queries use.

~~~sql
DROP VIEW available_book;
~~~

Then recreate it with the reviewed definition. Include view changes in schema migrations and test them with dependent queries.

## 6. Updatable views

Some simple views may allow INSERT, UPDATE, or DELETE through the view. Views involving joins, aggregates, grouping, distinct values, or computed expressions are generally not straightforward to update and may be read-only.

Do not assume a view is updatable. Check the Derby rules and test the operation. For clarity and predictable behavior, many applications use views for reading and update the base table with explicit statements.

## 7. Views and access control

A view can expose selected columns, but it is not a substitute for database authorization. Configure users and privileges to control who can query underlying objects and views. A view's ability to mediate access depends on database permissions and ownership configuration.

Do not put passwords or secrets in view definitions.

## 8. Inspect view metadata

JDBC DatabaseMetaData can list views by requesting the table type VIEW:

~~~java
DatabaseMetaData metadata = connection.getMetaData();
try (ResultSet views = metadata.getTables(
        connection.getCatalog(), "APP", "%", new String[] {"VIEW"})) {
    while (views.next()) {
        System.out.println(views.getString("TABLE_SCHEM")
                + "." + views.getString("TABLE_NAME"));
    }
}
~~~

Metadata patterns may use wildcard characters. Filter by schema to avoid listing unrelated objects.

## 9. View design guidelines

- Give a view one clear purpose.
- Name output columns explicitly.
- Avoid SELECT * in a long-lived view definition.
- Keep filtering rules easy to understand.
- Document whether the view is for display, reporting, or application queries.
- Test dependent queries when altering or dropping a view.
- Remember that a normal view is not a cached report.

## Worked examples

### Example A: Expose only public member fields

~~~sql
CREATE VIEW member_directory AS
SELECT member_id, full_name
FROM member
WHERE directory_visible = TRUE;
~~~

A query can use the view to list members who opted in. The view omits email and other private fields.

### Example B: Reuse a low-stock query

~~~sql
CREATE VIEW low_stock_item (sku, item_name, quantity) AS
SELECT sku, item_name, quantity
FROM stock_item
WHERE quantity < 5;
~~~

~~~sql
SELECT sku, item_name
FROM low_stock_item
ORDER BY quantity, sku;
~~~

### Example C: Summarize orders by customer

~~~sql
CREATE VIEW customer_order_summary (customer_id, order_count, total_amount) AS
SELECT customer_id, COUNT(*), SUM(total_amount)
FROM sales_order
GROUP BY customer_id;
~~~

This view contains aggregate results from its base rows. It is intended for reading and may not be updatable.

## Exercises with answers

### 1. Does a normal view store a separate copy of all query results?

**Answer:** No. It stores a query definition that is evaluated against the underlying data.

### 2. How do you query a view?

**Answer:** Use it in a SELECT like a table.

### 3. Does dropping a view drop its underlying tables?

**Answer:** No. DROP VIEW removes the view definition only.

### 4. Is every view updatable?

**Answer:** No. Joins, aggregates, grouping, distinct values, and computed expressions can make a view read-only or restrict which updates are possible.

### 5. Does creating a view automatically improve performance?

**Answer:** No. A normal view is a stored query definition and does not inherently cache the result.

### 6. Why should a view avoid SELECT *?

**Answer:** Its result shape could change when a base table gains a column, surprising applications that depend on the view.

### 7. Can a view replace authorization settings?

**Answer:** No. Configure database users and privileges for access control.

## Coding challenge: Create an overdue loan view

Create a view that lists loan ID, member name, book title, checkout date, and due date for loans that are not returned and are overdue. Assume the schema has a due_on date column and a returned_on date column.

### Solution

~~~sql
CREATE VIEW overdue_loan
    (loan_id, member_name, book_title, checked_out_on, due_on) AS
SELECT l.loan_id,
       m.full_name,
       b.title,
       l.checked_out_on,
       l.due_on
FROM loan l
JOIN member m ON m.member_id = l.member_id
JOIN book b ON b.book_id = l.book_id
WHERE l.returned_on IS NULL
  AND l.due_on < CURRENT_DATE;
~~~

Query the view with:

~~~sql
SELECT loan_id, member_name, book_title, due_on
FROM overdue_loan
ORDER BY due_on, loan_id;
~~~

The view centralizes the overdue rule. It reflects current data each time it is queried. Confirm that the table columns and current-date behavior match the application requirements.

## Chapter recap

- A view is a named query over underlying database objects.
- Query views with ordinary SELECT statements.
- Views can simplify repeated queries and expose selected columns.
- A regular view does not store a cached result.
- Not all views are updatable.
- Change views through reviewed schema migrations and test dependent queries.
