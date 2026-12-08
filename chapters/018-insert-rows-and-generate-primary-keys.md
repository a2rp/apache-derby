# Chapter 018 - Insert Rows and Generate Primary Keys

## What you will learn

- Insert one or more rows with INSERT.
- Name columns so values map correctly.
- Omit generated identity columns.
- Use defaults and NULL intentionally.
- Insert data from a query and retrieve generated keys safely.

## 1. Insert a row

INSERT adds rows to a table. Always list the target columns so the statement remains clear if the table definition changes.

~~~sql
INSERT INTO member (member_id, full_name, email)
VALUES (101, 'Asha Rao', 'asha@example.test');
~~~

Each value corresponds to a column in the same position. A value must match the column type and satisfy constraints. If the table has a primary key, the new key must be unique.

A row with text values uses single quotes. A number is written without quotes. A date can be provided as a typed JDBC parameter or a standard date literal.

## 2. Insert several rows with separate statements

~~~sql
INSERT INTO category (category_id, category_name)
VALUES (1, 'Science');

INSERT INTO category (category_id, category_name)
VALUES (2, 'History');
~~~

Separate statements are easy to learn and troubleshoot. For many records, JDBC batching can reduce communication overhead; that is covered in a later chapter.

## 3. Omit columns that have defaults

If a column has a default, omit it when you want Derby to supply that default.

~~~sql
CREATE TABLE task (
    task_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    completed BOOLEAN NOT NULL DEFAULT FALSE
);

INSERT INTO task (title) VALUES ('Read chapter');
~~~

The identity column is generated, and completed receives FALSE. Explicitly list only the values you intend to provide.

## 4. Identity columns

An identity column generates numeric keys. GENERATED ALWAYS prevents ordinary inserts from supplying their own value for that column.

~~~sql
CREATE TABLE customer (
    customer_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL
);

INSERT INTO customer (customer_name)
VALUES ('Sam Lee');
~~~

Do not assume generated keys are gap-free. A transaction rollback, failed insert, or other database activity can leave gaps. Use keys to identify rows, not to count successful business events.

Derby supports identity configuration such as an initial value and increment. Choose those options only when the application has a clear need.

## 5. Retrieve a generated identity

After inserting an identity value, you may retrieve the most recently generated identity for the current connection with Derby's identity function:

~~~sql
VALUES IDENTITY_VAL_LOCAL();
~~~

The identity value is connection-specific. Run the function on the same connection that performed the insert, before another insert generates a different identity.

In JDBC, keep the insert and identity query on the same Connection:

~~~java
try (PreparedStatement insert = connection.prepareStatement(
        "INSERT INTO customer (customer_name) VALUES (?)")) {
    insert.setString(1, "Sam Lee");
    insert.executeUpdate();
}

try (Statement query = connection.createStatement();
     ResultSet result = query.executeQuery("VALUES IDENTITY_VAL_LOCAL()")) {
    if (result.next()) {
        long customerId = result.getLong(1);
        System.out.println("Created customer " + customerId);
    }
}
~~~

Some JDBC driver and Derby versions support generated-key retrieval through JDBC generated-key options. Confirm behavior for the version in your project. The identity function is a direct Derby option when used on the same connection.

## 6. Insert NULL deliberately

If a column allows NULL, you can insert NULL explicitly. NULL is not the same as the text value 'NULL' or an empty string.

~~~sql
INSERT INTO member (member_id, full_name, email)
VALUES (102, 'No Email Yet', NULL);
~~~

This statement works only if email allows NULL. If the column is declared NOT NULL, the database rejects it.

## 7. Use DEFAULT explicitly

You can ask for a column's default value with the DEFAULT keyword:

~~~sql
INSERT INTO task (title, completed)
VALUES ('Review notes', DEFAULT);
~~~

When practical, omitting the defaulted column is often simpler. Explicit DEFAULT can be useful when a statement lists all target columns for clarity.

## 8. Insert rows using SELECT

INSERT ... SELECT copies query results into a target table. The selected columns must line up with the target columns in count, order, and compatible type.

~~~sql
INSERT INTO archived_member (member_id, full_name)
SELECT member_id, full_name
FROM member
WHERE inactive = TRUE;
~~~

Check the WHERE clause before running a bulk insert. A missing or incorrect filter can copy far more rows than intended. Consider wrapping multi-step changes in a transaction and verify row counts.

## 9. Transactions and insert errors

An insert may fail because of a duplicate key, missing required value, invalid type, check violation, or missing foreign-key parent. Read the SQLState and fix the relevant data or rule.

When auto-commit is disabled, insert statements are part of the current transaction. Commit only after the intended group succeeds. Roll back if the operation fails and the group must be all-or-nothing.

## 10. Avoid fragile positional inserts

This statement depends on the table's current column order:

~~~sql
INSERT INTO member VALUES (103, 'Jin Park', 'jin@example.test');
~~~

Prefer the column-list form:

~~~sql
INSERT INTO member (member_id, full_name, email)
VALUES (103, 'Jin Park', 'jin@example.test');
~~~

Column lists make scripts easier to review and maintain.

## Worked examples

### Example A: Add a book with a manual key

~~~sql
INSERT INTO book (book_id, title, category_id)
VALUES (41, 'The River Atlas', 1);
~~~

The category value must refer to a category that already exists if a foreign key requires it.

### Example B: Add a generated-key row

~~~sql
INSERT INTO customer (customer_name) VALUES ('Lina Chen');
VALUES IDENTITY_VAL_LOCAL();
~~~

The identity query must run on the same connection as the insert.

### Example C: Copy selected rows to an archive

Before an INSERT ... SELECT, run its SELECT part on its own and review the result. Then perform the insert and compare inserted row counts with expectations.

## Exercises with answers

### 1. Why should an INSERT name its target columns?

**Answer:** It makes value mapping explicit and prevents the statement from silently depending on table column order.

### 2. Should an application provide a value for a GENERATED ALWAYS identity column?

**Answer:** Normally no. Omit it and let Derby generate the value.

### 3. Is an empty string equivalent to NULL?

**Answer:** No. An empty string is a present text value; NULL means missing or unknown.

### 4. Where must IDENTITY_VAL_LOCAL be called to get the intended key?

**Answer:** On the same connection that performed the insert, before another insert changes that connection's last generated identity.

### 5. Why should you run the SELECT part of an INSERT ... SELECT first?

**Answer:** To verify the rows that will be copied and avoid an unexpectedly broad insert.

### 6. What can cause an insert to fail?

**Answer:** Duplicate keys, missing required values, incompatible types, check violations, or a foreign key without a matching parent.

### 7. What does a column default do when the column is omitted?

**Answer:** Derby supplies the declared default value.

## Coding challenge: Add a member and return the generated key

Write a JDBC method that inserts a member name and email into a table with a generated identity key, then returns the new key. Use a prepared statement and keep both operations on one connection.

### Solution

~~~java
static long addMember(Connection connection, String name, String email)
        throws SQLException {
    String sql = "INSERT INTO member (full_name, email) VALUES (?, ?)";

    try (PreparedStatement insert = connection.prepareStatement(sql)) {
        insert.setString(1, name);
        insert.setString(2, email);
        int changed = insert.executeUpdate();
        if (changed != 1) {
            throw new SQLException("Expected one inserted member");
        }
    }

    try (Statement query = connection.createStatement();
         ResultSet result = query.executeQuery("VALUES IDENTITY_VAL_LOCAL()")) {
        if (!result.next()) {
            throw new SQLException("Derby returned no generated identity");
        }
        return result.getLong(1);
    }
}
~~~

The table must define its identity column and required fields. The caller should decide when to commit if it manages transactions manually. Use try-with-resources so the statement and result set close even when an error occurs.

## Chapter recap

- INSERT adds rows and should name its target columns.
- Identity columns generate keys and should normally be omitted from inserts.
- Retrieve an identity on the same connection as the insert.
- Defaults apply when a column is omitted or DEFAULT is specified.
- NULL is distinct from empty text and from the text word NULL.
- Review the SELECT part of bulk inserts before copying rows.
