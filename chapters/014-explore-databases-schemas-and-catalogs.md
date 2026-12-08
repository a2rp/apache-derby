# Chapter 014 - Explore Databases, Schemas, and Catalogs

## What you will learn

- Separate the meanings of database, schema, table, and catalog.
- Understand the current schema and the APP user schema.
- Use schema-qualified names to avoid ambiguity.
- Inspect metadata with SQL and JDBC.
- Recognize Derby system catalogs and avoid editing them directly.

## 1. The database hierarchy

A Derby database contains schemas. A schema is a named container for objects such as tables, views, indexes, procedures, and functions. A table contains rows and columns.

~~~text
Database: schoolDB
  Schema: APP
    Table: LEARNER
      Columns: LEARNER_ID, NAME
      Rows: learner records
~~~

The database is the whole store. A schema organizes objects inside it. A table holds structured data. The catalog is the database's own metadata describing those objects.

## 2. Create a schema and table

~~~sql
CREATE SCHEMA registrar;

CREATE TABLE registrar.course (
    course_id INT PRIMARY KEY,
    title VARCHAR(80) NOT NULL
);

INSERT INTO registrar.course VALUES (10, 'Database Basics');
SELECT course_id, title FROM registrar.course;
~~~

The name registrar.course is schema-qualified: registrar is the schema and course is the table. It makes the table location explicit.

## 3. The current schema

A connection has a current schema. An unqualified name such as SELECT * FROM COURSE is resolved in that schema. The default is commonly APP for a connection using the APP authorization identifier.

~~~sql
SET SCHEMA registrar;
SELECT course_id, title FROM course;
~~~

The query now resolves course inside registrar. You can continue using registrar.course at any time.

Prefer schema-qualified names in setup scripts and shared application code. They prevent accidentally reading a similarly named table in another schema.

## 4. Identifier case

Unquoted SQL identifiers are normalized to uppercase by Derby. Thus course, COURSE, and Course refer to the same unquoted identifier. A quoted identifier preserves its case and must be quoted exactly in later statements.

~~~sql
CREATE TABLE learner (learner_id INT);
-- Unquoted names are stored in uppercase.

CREATE TABLE "MixedCase" ("displayName" VARCHAR(40));
-- Refer to these exact quoted names with the same double quotes.
~~~

Avoid quoted mixed-case names in beginner projects. Consistent unquoted names are easier to use.

## 5. The system catalog

Derby maintains system tables describing schemas, tables, columns, constraints, indexes, and other objects. These tables live in system schemas such as SYS. JDBC metadata methods provide a safer way for applications to inspect this information.

For example, DatabaseMetaData.getTables can list tables, and getColumns can list columns. Metadata is useful for admin tools, schema checks, and tests. Application features should generally use your own tables rather than depend on internal catalog details.

Do not insert, update, or delete rows in Derby system catalog tables. The engine maintains them. Direct changes can corrupt metadata or make objects inconsistent.

## 6. Inspect your objects

Use ij to issue SQL and inspect objects you created:

~~~sql
VALUES CURRENT SCHEMA;

SELECT course_id, title
FROM registrar.course
ORDER BY course_id;
~~~

Derby catalog names and columns vary by object category and release. Treat system catalog queries as diagnostic tools, not the preferred application API. To inspect user tables in Java, use JDBC metadata.

## 7. Use multiple schemas for organization

~~~sql
CREATE SCHEMA reporting;
CREATE TABLE reporting.monthly_total (
    month_number INT PRIMARY KEY,
    total DECIMAL(10, 2) NOT NULL
);
~~~

Schemas can separate application areas, such as operational tables and reporting tables. A small app may need only one schema. Multiple schemas can organize larger apps or group objects with shared ownership. Schemas alone do not provide access control; privileges do.

## 8. Schema ownership and permissions

A schema has an owner. The current user may not be allowed to create objects in every schema. In a simple learning database, the current authorization identifier may own a schema it creates. In a secured app, an administrator can create schemas and grant privileges to selected users.

A permission error differs from a missing schema error. First check that the schema exists, then check whether the connected user has permission to create or read the object.

## 9. Inspect tables using JDBC metadata

The following Java code prints user tables and their columns without changing the database:

~~~java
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
                System.out.println("  " + columns.getString("COLUMN_NAME")
                        + " : " + columns.getString("TYPE_NAME"));
            }
        }
    }
}
~~~

The percent sign is a wildcard pattern. The schema pattern APP restricts results to that schema. If the app uses another schema, pass that name instead.

## 10. Common mistakes

- Table not found: it may exist in another schema. Try schema.table.
- Wrong current schema: inspect the current schema or qualify the table.
- Unexpected letter case: unquoted identifiers fold to uppercase; quoted names are case-sensitive.
- Treating catalog metadata as application data: system metadata is engine-managed.
- Assuming a schema is a security boundary: configure users and privileges for access control.
- Listing system tables with user tables: filter metadata by the schema and table type.

## Worked examples

### Example A: Two tables have the same name

Suppose APP and REPORTING both contain a table named SUMMARY. SELECT * FROM SUMMARY depends on the current schema. SELECT * FROM REPORTING.SUMMARY states exactly which table is intended.

### Example B: Inspect columns before generating a report

An admin tool calls DatabaseMetaData.getColumns for APP.LEARNER and displays each column name and SQL type. It reads metadata and does not edit the catalog.

### Example C: A quoted identifier mismatch

A developer creates "Student" and later runs SELECT * FROM STUDENT. The unquoted name is normalized to uppercase, so it does not match the quoted mixed-case object. Consistent unquoted naming avoids this problem.

## Exercises with answers

### 1. What is the difference between a database and a schema?

**Answer:** A database is the complete store. A schema is a named container for objects inside that database.

### 2. What does registrar.course mean?

**Answer:** The course table in the registrar schema.

### 3. Why might SELECT * FROM COURSE fail when the table exists?

**Answer:** The current schema may not contain COURSE. Set the right schema or qualify it as registrar.course.

### 4. How are unquoted identifiers handled?

**Answer:** Derby normalizes them to uppercase. Quoted identifiers preserve case and must be quoted exactly.

### 5. Should an application update Derby catalog rows directly?

**Answer:** No. Derby manages those rows. Use DDL to change objects and JDBC metadata to inspect them.

### 6. Does a separate schema automatically prevent other users from reading its tables?

**Answer:** No. Configure authorization and privileges to control access.

### 7. Which JDBC API can list table and column metadata?

**Answer:** DatabaseMetaData, with methods such as getTables and getColumns.

## Coding challenge: Print a schema inventory

Write a Java method that lists each table in schema APP and all its columns. Use JDBC metadata and do not modify catalog tables.

### Solution

~~~java
static void printSchema(Connection connection) throws SQLException {
    DatabaseMetaData metadata = connection.getMetaData();
    String catalog = connection.getCatalog();

    try (ResultSet tables = metadata.getTables(
            catalog, "APP", "%", new String[] {"TABLE"})) {
        while (tables.next()) {
            String schema = tables.getString("TABLE_SCHEM");
            String table = tables.getString("TABLE_NAME");
            System.out.println(schema + "." + table);

            try (ResultSet columns = metadata.getColumns(
                    catalog, schema, table, "%")) {
                while (columns.next()) {
                    String name = columns.getString("COLUMN_NAME");
                    String type = columns.getString("TYPE_NAME");
                    int nullable = columns.getInt("NULLABLE");
                    System.out.println("  " + name + " " + type
                            + (nullable == DatabaseMetaData.columnNoNulls
                               ? " NOT NULL" : ""));
                }
            }
        }
    }
}
~~~

Call it while the connection is open. Change APP if your application uses another schema. A fuller inventory can include primary keys and indexes using getPrimaryKeys and getIndexInfo.

## Chapter recap

- A database contains schemas, and schemas contain tables and other objects.
- The current schema controls resolution of unqualified names.
- Schema-qualified names make queries clearer and safer.
- Unquoted names fold to uppercase; quoted names preserve case.
- Derby's system catalogs describe database objects and must not be edited directly.
- JDBC DatabaseMetaData is the preferred way for Java programs to inspect schema structure.
