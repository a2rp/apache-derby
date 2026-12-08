# Chapter 038 - Inspect Database Metadata with JDBC

## What you will learn

- Read database and driver information with DatabaseMetaData.
- List tables, columns, keys, and indexes.
- Inspect a query's output with ResultSetMetaData.
- Understand schema patterns and wildcard parameters.
- Use metadata for diagnostics and tests without editing system catalogs.

## 1. What is JDBC metadata?

Metadata is information about the database and its objects. JDBC provides DatabaseMetaData to inspect supported features, tables, columns, keys, indexes, and driver details.

~~~java
DatabaseMetaData metadata = connection.getMetaData();
System.out.println(metadata.getDatabaseProductName());
System.out.println(metadata.getDatabaseProductVersion());
System.out.println(metadata.getDriverName());
~~~

Metadata methods return ResultSet objects, so close them with try-with-resources.

## 2. List tables in a schema

~~~java
DatabaseMetaData metadata = connection.getMetaData();
try (ResultSet tables = metadata.getTables(
        connection.getCatalog(), "APP", "%", new String[] {"TABLE"})) {
    while (tables.next()) {
        System.out.println(tables.getString("TABLE_SCHEM")
                + "." + tables.getString("TABLE_NAME"));
    }
}
~~~

The parameters identify catalog, schema pattern, table-name pattern, and table types. Percent is a wildcard matching any number of characters. Underscore often matches one character in patterns. Escape pattern characters when they must be interpreted literally.

## 3. List columns for a table

~~~java
try (ResultSet columns = metadata.getColumns(
        connection.getCatalog(), "APP", "MEMBER", "%")) {
    while (columns.next()) {
        System.out.println(columns.getString("COLUMN_NAME")
                + " " + columns.getString("TYPE_NAME")
                + " size=" + columns.getInt("COLUMN_SIZE")
                + " nullable=" + columns.getInt("NULLABLE"));
    }
}
~~~

Column metadata includes names, type information, size, nullability, defaults, and ordinal position. Column labels are defined by JDBC metadata.

## 4. Find primary keys and foreign keys

~~~java
try (ResultSet keys = metadata.getPrimaryKeys(
        connection.getCatalog(), "APP", "MEMBER")) {
    while (keys.next()) {
        System.out.println(keys.getString("COLUMN_NAME"));
    }
}
~~~

Foreign keys can be inspected with getImportedKeys for relationships that reference a table:

~~~java
try (ResultSet keys = metadata.getImportedKeys(
        connection.getCatalog(), "APP", "LOAN")) {
    while (keys.next()) {
        System.out.println(keys.getString("FKCOLUMN_NAME")
                + " references "
                + keys.getString("PKTABLE_NAME") + "."
                + keys.getString("PKCOLUMN_NAME"));
    }
}
~~~

Metadata can also list exported keys and indexes. Read the JDBC method's result columns for exact names.

## 5. Inspect a query result

ResultSetMetaData describes columns returned by a particular query:

~~~java
try (PreparedStatement statement = connection.prepareStatement(
        "SELECT member_id, full_name FROM member");
     ResultSet rows = statement.executeQuery()) {
    ResultSetMetaData resultMetadata = rows.getMetaData();

    for (int i = 1; i <= resultMetadata.getColumnCount(); i++) {
        System.out.println(resultMetadata.getColumnLabel(i) + " "
                + resultMetadata.getColumnTypeName(i));
    }
}
~~~

This describes the output shape of the query, including aliases. It does not describe every property of the underlying table.

## 6. Metadata patterns and identifier case

JDBC metadata methods commonly accept patterns. Unquoted Derby identifiers are stored in uppercase, so use the matching schema and table names, often APP and MEMBER. Quoted identifiers preserve case.

Passing null for a pattern may mean no restriction, while an empty string can have a different meaning. Use the method contract carefully and test it with your driver.

## 7. Supported features

DatabaseMetaData can report whether the driver supports features such as transactions, batch updates, generated keys, or particular SQL behavior.

~~~java
System.out.println("Transactions: "
        + metadata.supportsTransactions());
System.out.println("Batch updates: "
        + metadata.supportsBatchUpdates());
~~~

Capability reports are useful for generic tools. Application code should still test the exact feature it depends on in the deployed environment.

## 8. Metadata is read-only information

Use DDL to create or alter tables and constraints. Do not update Derby system catalog tables to change metadata. JDBC metadata methods are for inspection, not mutation.

## 9. Write robust metadata-driven tools

- Filter by schema and object type.
- Handle no results without assuming an error.
- Close every metadata ResultSet.
- Use names rather than relying on an undocumented row order.
- Treat quoted identifiers with care.
- Avoid building SQL from metadata without safe identifier quoting and validation.
- Test against the Derby release used in production.

## Worked examples

### Example A: Check whether a table exists

~~~java
boolean found = false;
try (ResultSet tables = metadata.getTables(
        connection.getCatalog(), "APP", "MEMBER", new String[] {"TABLE"})) {
    found = tables.next();
}
System.out.println(found ? "MEMBER exists" : "MEMBER is missing");
~~~

### Example B: Print the query shape

Use ResultSetMetaData before reading rows to display each output label and SQL type. This is useful in a query console or export tool.

### Example C: Show the primary key

Call getPrimaryKeys with the catalog, schema, and table. A composite key can return multiple rows, each containing one key column and its sequence.

## Exercises with answers

### 1. Which JDBC object describes database tables and keys?

**Answer:** DatabaseMetaData.

### 2. Which object describes the columns returned by a query?

**Answer:** ResultSetMetaData.

### 3. Why filter metadata by schema?

**Answer:** The database may contain objects in multiple schemas, including system schemas.

### 4. What does percent mean in a metadata pattern?

**Answer:** It is a wildcard pattern matching zero or more characters.

### 5. Should metadata be changed by updating system catalog rows?

**Answer:** No. Use DDL to change database objects.

### 6. Can getPrimaryKeys return multiple rows?

**Answer:** Yes. A composite primary key has multiple columns.

### 7. Why close metadata ResultSets?

**Answer:** They use JDBC resources and should be released when inspection is complete.

## Coding challenge: Print a table inventory

Write a Java method that prints each user table in schema APP, its columns, SQL type names, and nullability. It must close all metadata result sets.

### Solution

~~~java
static void printInventory(Connection connection) throws SQLException {
    DatabaseMetaData metadata = connection.getMetaData();

    try (ResultSet tables = metadata.getTables(
            connection.getCatalog(), "APP", "%", new String[] {"TABLE"})) {
        while (tables.next()) {
            String schema = tables.getString("TABLE_SCHEM");
            String table = tables.getString("TABLE_NAME");
            System.out.println(schema + "." + table);

            try (ResultSet columns = metadata.getColumns(
                    connection.getCatalog(), schema, table, "%")) {
                while (columns.next()) {
                    String name = columns.getString("COLUMN_NAME");
                    String type = columns.getString("TYPE_NAME");
                    boolean nullable =
                            columns.getInt("NULLABLE")
                            != DatabaseMetaData.columnNoNulls;
                    System.out.println("  " + name + " " + type
                            + (nullable ? " NULL" : " NOT NULL"));
                }
            }
        }
    }
}
~~~

The outer result set lists tables. For each table, the inner result set lists columns and is closed before the next table is processed.

## Chapter recap

- DatabaseMetaData describes database objects, capabilities, and driver information.
- ResultSetMetaData describes a query's output columns.
- Metadata methods use catalog, schema, and name patterns.
- JDBC metadata ResultSets must be closed.
- Use metadata to inspect, and use DDL to modify structures.
