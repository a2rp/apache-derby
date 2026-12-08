# Chapter 035 - Use Prepared Statements and Parameters

## What you will learn

- Replace SQL values with parameter markers.
- Bind values using the correct JDBC setter.
- Prevent user input from becoming SQL syntax.
- Reuse a prepared statement safely.
- Handle NULL and dynamic query choices.

## 1. Why use PreparedStatement?

A PreparedStatement represents SQL with parameter markers. The database receives the SQL structure separately from the values.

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

The question mark marks a value to bind. The first parameter position is 1, not 0.

## 2. Match setter to column type

Common setter methods include:

- setInt for integer values.
- setLong for long integers.
- setString for text.
- setBigDecimal for exact decimal values.
- setDate, setTime, and setTimestamp for temporal values.
- setBoolean for boolean values.
- setBytes for binary values.

~~~java
String sql = "INSERT INTO product (product_id, name, price, available) " +
             "VALUES (?, ?, ?, ?)";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setInt(1, productId);
    statement.setString(2, name);
    statement.setBigDecimal(3, price);
    statement.setBoolean(4, available);
    statement.executeUpdate();
}
~~~

Use types that match the schema. For exact decimal values, avoid converting from a binary floating-point number when the original decimal value matters.

## 3. Parameters are values, not SQL fragments

A parameter marker cannot stand for a table name, column name, keyword, or sort direction. This does not work as dynamic table selection:

~~~java
String sql = "SELECT * FROM ?"; // Not a value position
~~~

For dynamic identifiers, choose from a fixed allow-list:

~~~java
String column = switch (requestedSort) {
    case "name" -> "full_name";
    case "date" -> "created_at";
    default -> "member_id";
};
String sql = "SELECT member_id, full_name FROM member ORDER BY " + column;
~~~

Only trusted fixed strings from application code should be concatenated into SQL structure.

## 4. Prevent SQL injection

Unsafe code mixes a user's input into SQL text:

~~~java
String sql = "SELECT * FROM member WHERE email = '" + email + "'";
~~~

If the input contains SQL syntax, the meaning of the statement can change. Instead:

~~~java
String sql = "SELECT * FROM member WHERE email = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setString(1, email);
}
~~~

The bound value is treated as data, not executable SQL.

## 5. Bind NULL

To bind SQL NULL, provide the target SQL type:

~~~java
statement.setNull(1, Types.DATE);
~~~

For a value that may or may not be present:

~~~java
if (middleName == null) {
    statement.setNull(1, Types.VARCHAR);
} else {
    statement.setString(1, middleName);
}
~~~

Do not bind the text "NULL". That is a four-character string, not a SQL NULL value.

## 6. Reuse a statement for many values

A PreparedStatement can be reused with new parameter values:

~~~java
String sql = "SELECT product_id FROM product WHERE category_id = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    for (int categoryId : categoryIds) {
        statement.setInt(1, categoryId);
        try (ResultSet rows = statement.executeQuery()) {
            while (rows.next()) {
                System.out.println(rows.getInt(1));
            }
        }
    }
}
~~~

Each execution uses the current parameter values. Close each ResultSet before executing the statement again.

## 7. Parameter order

Parameter positions follow their order in the SQL text.

~~~java
String sql =
    "SELECT product_id FROM product " +
    "WHERE category_id = ? AND price <= ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setInt(1, categoryId);
    statement.setBigDecimal(2, maximumPrice);
}
~~~

A wrong order can produce a type error or incorrect results. Keep the SQL and bindings adjacent, and use clear variable names.

## 8. LIKE parameters

A parameter can supply the whole pattern:

~~~java
String sql = "SELECT full_name FROM member WHERE full_name LIKE ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setString(1, prefix + "%");
}
~~~

The percent wildcard is part of the bound value. If user input should be treated literally, escape wildcard characters before adding the wildcard suffix, using a consistent escape rule.

## 9. IN lists and variable count

A single parameter marker represents one value. It cannot represent a comma-separated list. For a variable-length IN list, generate the required number of question marks from a validated list length, then bind every value separately.

For very large lists, consider a staging table or another query design rather than generating a huge statement.

## 10. Prepared statement performance

Drivers may reuse query plans or server-side prepared statements, but behavior depends on the driver and execution mode. The strongest reasons to use PreparedStatement are safe value binding, type handling, and clear separation between SQL and data. Measure performance rather than assuming a specific cache behavior.

## Worked examples

### Example A: Search by email safely

~~~java
String sql = "SELECT member_id FROM member WHERE email = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setString(1, email);
    try (ResultSet rows = statement.executeQuery()) {
        if (rows.next()) {
            System.out.println(rows.getInt(1));
        }
    }
}
~~~

### Example B: Update with two parameters

~~~java
String sql = "UPDATE product SET price = ? WHERE product_id = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setBigDecimal(1, new BigDecimal("12.50"));
    statement.setInt(2, 17);
    int changed = statement.executeUpdate();
    System.out.println("Rows changed: " + changed);
}
~~~

### Example C: Query optional date

Use IS NULL when the search means missing dates. For a specific date, use equality with a bound date value. Do not try to compare a parameter to NULL with equals.

## Exercises with answers

### 1. What number is the first PreparedStatement parameter?

**Answer:** 1.

### 2. Can a parameter marker stand for a column name?

**Answer:** No. It stands for a value. Choose identifiers from a fixed allow-list.

### 3. How should SQL NULL be bound?

**Answer:** With setNull and the appropriate JDBC SQL type.

### 4. Why is setString(index, "NULL") not the same as SQL NULL?

**Answer:** It binds the literal text NULL, not a missing SQL value.

### 5. How does PreparedStatement help against SQL injection?

**Answer:** Bound values are supplied separately from the SQL structure and are treated as data.

### 6. Can one parameter marker represent a list of values for IN?

**Answer:** No. Each value needs its own marker, or use a different query design.

### 7. How should dynamic sort columns be selected?

**Answer:** Choose from a fixed allow-list of trusted column names, rather than inserting raw user input.

## Coding challenge: Search members with optional filters

Create a JDBC method that searches members by optional email and optional active status. Build only the necessary fixed SQL conditions, bind all values, and return IDs and names. Do not concatenate user values into SQL.

### Solution

~~~java
static List<String> findMembers(Connection connection, String email,
                                Boolean active) throws SQLException {
    StringBuilder sql = new StringBuilder(
            "SELECT member_id, full_name FROM member WHERE 1 = 1");
    List<Object> parameters = new ArrayList<>();

    if (email != null && !email.isBlank()) {
        sql.append(" AND email = ?");
        parameters.add(email);
    }
    if (active != null) {
        sql.append(" AND active = ?");
        parameters.add(active);
    }
    sql.append(" ORDER BY member_id");

    List<String> results = new ArrayList<>();
    try (PreparedStatement statement =
                 connection.prepareStatement(sql.toString())) {
        for (int i = 0; i < parameters.size(); i++) {
            Object value = parameters.get(i);
            if (value instanceof String text) {
                statement.setString(i + 1, text);
            } else if (value instanceof Boolean flag) {
                statement.setBoolean(i + 1, flag);
            }
        }

        try (ResultSet rows = statement.executeQuery()) {
            while (rows.next()) {
                results.add(rows.getInt("member_id") + ": "
                        + rows.getString("full_name"));
            }
        }
    }
    return results;
}
~~~

The SQL fragments are fixed strings controlled by the program. User values are only bound through setter methods. A production design can use a small parameter-binding abstraction to make supported value types explicit.

## Chapter recap

- PreparedStatement separates SQL structure from values.
- Bind parameters in the order their markers appear, starting at 1.
- Use JDBC setters that match the SQL column type.
- Use setNull for a real SQL NULL.
- Parameters cannot replace identifiers or whole lists.
- Use a fixed allow-list when query structure must vary.
