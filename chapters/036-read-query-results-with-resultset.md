# Chapter 036 - Read Query Results with ResultSet

## What you will learn

- Understand the ResultSet cursor and row iteration.
- Read values by column name or position.
- Handle SQL NULL correctly.
- Choose getters that match SQL types.
- Close result sets and statements reliably.

## 1. What is a ResultSet?

A ResultSet is a JDBC object containing rows returned by a query. Its cursor begins before the first row. Calling next() moves to the next row and returns true when a row is available.

~~~java
try (Statement statement = connection.createStatement();
     ResultSet rows = statement.executeQuery(
             "SELECT member_id, full_name FROM member")) {
    while (rows.next()) {
        System.out.println(rows.getInt("member_id") + " "
                + rows.getString("full_name"));
    }
}
~~~

The while loop processes each row once. When next() returns false, there are no more rows.

## 2. Read by column label

~~~java
int id = rows.getInt("member_id");
String title = rows.getString("title");
BigDecimal price = rows.getBigDecimal("list_price");
~~~

Labels make code readable. The label is often the column name or SELECT alias:

~~~sql
SELECT quantity * unit_price AS stock_value
FROM stock_item;
~~~

Read it with getBigDecimal("stock_value") if the result type is decimal.

## 3. Read by column index

JDBC column indexes start at 1:

~~~java
int id = rows.getInt(1);
String title = rows.getString(2);
~~~

Index access can be concise but becomes fragile if the SELECT list changes. Named columns are generally easier to maintain.

## 4. Choose the matching getter

Common getters include getInt, getLong, getString, getBoolean, getBigDecimal, getDate, getTime, getTimestamp, and getBytes.

~~~java
BigDecimal amount = rows.getBigDecimal("amount");
Date dueDate = rows.getDate("due_on");
Timestamp createdAt = rows.getTimestamp("created_at");
~~~

Read a value using a getter compatible with the SQL type. Use BigDecimal for exact decimal amounts rather than converting to double.

## 5. Detect SQL NULL with wasNull

Primitive getters return a primitive default when the database value is NULL. Call wasNull immediately after the getter:

~~~java
int score = rows.getInt("score");
if (rows.wasNull()) {
    System.out.println("No score");
} else {
    System.out.println(score);
}
~~~

For getString and object-returning getters, the result is generally null when the SQL value is NULL. Use an explicit null check.

## 6. Close JDBC resources

Close ResultSet and Statement when finished. Try-with-resources closes them in reverse declaration order:

~~~java
try (PreparedStatement statement = connection.prepareStatement(
        "SELECT member_id, full_name FROM member WHERE active = ?");
     ) {
    statement.setBoolean(1, true);
    try (ResultSet rows = statement.executeQuery()) {
        while (rows.next()) {
            System.out.println(rows.getString("full_name"));
        }
    }
}
~~~

A ResultSet is normally closed when its statement is closed, but explicit try-with-resources makes ownership clear and handles errors safely.

## 7. Forward-only versus scrollable results

The default ResultSet is typically forward-only: read each row in order. Most applications should process rows in one pass.

Scrollable results allow moving backward or jumping to rows when supported and requested. They can require more resources and may not reflect concurrent changes in a simple way. Request them only when the application needs that behavior and the driver supports it.

## 8. Fetch size and large results

For a large result set, process rows incrementally rather than copying every row into memory. JDBC fetch-size hints may influence how data is transferred, but actual behavior is driver-dependent.

~~~java
statement.setFetchSize(200);
~~~

A fetch size is a hint, not a guarantee that exactly that many rows are buffered. Use pagination or streaming patterns appropriate for the application.

## 9. ResultSet metadata

ResultSetMetaData describes the columns returned by a query:

~~~java
ResultSetMetaData metadata = rows.getMetaData();
int columnCount = metadata.getColumnCount();
for (int i = 1; i <= columnCount; i++) {
    System.out.println(metadata.getColumnLabel(i) + " "
            + metadata.getColumnTypeName(i));
}
~~~

Metadata is useful for generic tools. For ordinary application code, explicit queries and known column labels are easier to validate.

## 10. Avoid using a closed result set

Once a ResultSet is closed, its getters and next() are invalid. Do not return a ResultSet from a method after closing its Statement or Connection. Return mapped application objects instead, or keep resource ownership clear.

## Worked examples

### Example A: Map rows into simple objects

~~~java
List<Member> members = new ArrayList<>();
try (PreparedStatement statement = connection.prepareStatement(
        "SELECT member_id, full_name FROM member ORDER BY member_id");
     ResultSet rows = statement.executeQuery()) {
    while (rows.next()) {
        members.add(new Member(
                rows.getInt("member_id"),
                rows.getString("full_name")));
    }
}
~~~

### Example B: Read nullable amount

~~~java
BigDecimal discount = rows.getBigDecimal("discount_amount");
if (discount == null) {
    System.out.println("No discount recorded");
}
~~~

### Example C: Read aliases

~~~sql
SELECT COUNT(*) AS member_count FROM member;
~~~

~~~java
long count = rows.getLong("member_count");
~~~

## Exercises with answers

### 1. Where does a ResultSet cursor start?

**Answer:** Before its first row.

### 2. What does next() return?

**Answer:** True when it moves to a row, false when no more rows are available.

### 3. What is the first JDBC column index?

**Answer:** 1.

### 4. How do you distinguish SQL NULL from an integer zero after getInt?

**Answer:** Call wasNull immediately after getInt.

### 5. Why prefer getBigDecimal for a money column?

**Answer:** It preserves decimal precision better than converting the amount to a binary floating-point value.

### 6. Why should you not return a ResultSet after closing its statement?

**Answer:** The ResultSet depends on the statement and connection resources and will no longer be usable.

### 7. What is a fetch size?

**Answer:** A hint to the driver about how many rows to fetch in a batch; behavior depends on the driver.

## Coding challenge: Print all overdue loans

Write a method that queries overdue loans and prints the loan ID, member name, due date, and whether a nullable return date is present. Use named getters and close resources.

### Solution

~~~java
static void printOverdueLoans(Connection connection) throws SQLException {
    String sql =
        "SELECT l.loan_id, m.full_name, l.due_on, l.returned_on " +
        "FROM loan l JOIN member m ON m.member_id = l.member_id " +
        "WHERE l.due_on < CURRENT_DATE AND l.returned_on IS NULL " +
        "ORDER BY l.due_on, l.loan_id";

    try (PreparedStatement statement = connection.prepareStatement(sql);
         ResultSet rows = statement.executeQuery()) {
        while (rows.next()) {
            int loanId = rows.getInt("loan_id");
            String member = rows.getString("full_name");
            Date due = rows.getDate("due_on");
            Date returned = rows.getDate("returned_on");

            System.out.println(loanId + " " + member
                    + " due " + due
                    + " returned? " + (returned != null));
        }
    }
}
~~~

The WHERE condition already filters for a missing return date, but reading and printing the nullable field demonstrates how an object getter represents SQL NULL. The query orders results for a predictable report.

## Chapter recap

- ResultSet exposes query rows through a cursor.
- Call next before reading each row.
- Prefer named column labels and getters that match the SQL type.
- Use wasNull after primitive getters for nullable values.
- Close ResultSet and Statement with try-with-resources.
- Process large results incrementally and treat fetch size as a hint.
