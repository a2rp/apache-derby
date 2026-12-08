# Chapter 016 - Create Tables with Data Definition Language

## What you will learn

- Understand data definition language (DDL).
- Create tables with useful columns, types, and constraints.
- Alter tables as a design evolves.
- Rename and drop objects carefully.
- Plan safe schema changes for data that already exists.

## 1. DDL describes database structure

SQL statements that create or change database objects are called data definition language, or DDL. Common DDL commands include CREATE, ALTER, and DROP.

~~~sql
CREATE TABLE category (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(50) NOT NULL
);
~~~

This creates a table named CATEGORY with two columns. Derby stores unquoted names in uppercase, even when the SQL text uses lowercase.

DDL changes the shape of the database. It is different from inserting or updating rows, which changes the data inside tables.

## 2. Create a table that models an entity

A useful table represents one kind of thing, such as a book, customer, or appointment. Choose a primary key and a type for each attribute.

~~~sql
CREATE TABLE book (
    book_id INT PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    category_id INT,
    published_year SMALLINT,
    list_price DECIMAL(8, 2) NOT NULL
);
~~~

Column order is a convenience for readers, not a substitute for naming columns in INSERT statements. Give columns names that explain their meaning.

## 3. Use a schema-qualified name

If an object belongs in a particular schema, name it explicitly:

~~~sql
CREATE TABLE APP.book (
    book_id INT PRIMARY KEY,
    title VARCHAR(160) NOT NULL
);
~~~

A schema-qualified object name reduces confusion when several schemas contain objects with similar names.

## 4. Defaults and identity columns

A default can provide a common value when a caller leaves a column out. An identity column can generate sequential numeric values.

~~~sql
CREATE TABLE note (
    note_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    body VARCHAR(500) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
~~~

GENERATED ALWAYS means the application normally does not supply the identity value. Derby also supports identity configuration options such as starting value and increment. Use an identity key when generated numeric keys fit the application. It is not a promise that values will be gap-free.

## 5. Constraints belong in the definition

Constraints describe rules the database must enforce:

~~~sql
CREATE TABLE inventory (
    sku VARCHAR(20) PRIMARY KEY,
    quantity INT NOT NULL CHECK (quantity >= 0),
    unit_price DECIMAL(8, 2) NOT NULL CHECK (unit_price >= 0)
);
~~~

Primary key, unique, foreign key, not-null, and check constraints are commonly declared inline or at table level. Use clear constraint names when a rule deserves an understandable diagnostic.

## 6. Alter an existing table

ALTER TABLE can add, alter, or drop columns and constraints, depending on the operation supported by the Derby version. A simple example adds a nullable column:

~~~sql
ALTER TABLE book ADD COLUMN summary VARCHAR(500);
~~~

Adding a NOT NULL column to a table that already contains rows requires a value for existing rows. A safe approach is often to add it as nullable, backfill known values, and then add the required constraint.

~~~sql
ALTER TABLE book ADD COLUMN language_code CHAR(2);
UPDATE book SET language_code = 'en' WHERE language_code IS NULL;
ALTER TABLE book ALTER COLUMN language_code NOT NULL;
~~~

Test schema changes on a copy of realistic data before applying them to an important database. The exact syntax and limitations for altering a column depend on the desired change and Derby release.

## 7. Drop a column or constraint carefully

Dropping an object removes it from the schema. Check dependencies first.

~~~sql
ALTER TABLE book DROP COLUMN summary;
ALTER TABLE inventory DROP CONSTRAINT inventory_quantity_check;
~~~

Constraint names may be generated if you did not name them. Named constraints are easier to manage. A column involved in a key or other dependency might not be droppable until that dependency is removed.

## 8. Rename and drop tables

Renaming changes an object's name. Dropping removes the table definition and its rows.

~~~sql
RENAME TABLE old_book TO book_archive;
DROP TABLE temporary_import;
~~~

Do not use DROP TABLE as a routine way to clear sample data. It removes both the structure and the data. To delete rows while retaining the table, use DELETE with an intentional condition.

## 9. DDL and transactions

DDL transaction behavior can differ from ordinary row changes and may involve implicit commits depending on the database and statement. Do not assume every schema change can be rolled back exactly like a row update. Back up important data and verify the behavior for the Derby release and operation in use.

For a migration, keep a record of which version has been applied. Make migration scripts repeatable where possible, but avoid hiding errors by broadly ignoring exceptions.

## 10. A schema change workflow

1. Identify the data and applications affected.
2. Back up the database and test restoring the backup.
3. Write a migration with a clear before and after state.
4. Test the migration on a copy with realistic rows.
5. Check constraints, indexes, and foreign keys.
6. Deploy the application version compatible with the new schema.
7. Verify counts and representative records.
8. Record the migration as applied.

For a change that cannot be completed in one quick step, use an expand-and-contract approach: add the new structure, update the application to use it, migrate data, then remove the old structure in a later change.

## Worked examples

### Example A: Create related tables

~~~sql
CREATE TABLE category (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE book (
    book_id INT PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    category_id INT,
    CONSTRAINT book_category_fk FOREIGN KEY (category_id)
        REFERENCES category (category_id)
);
~~~

The category table must exist before the foreign key referencing it can be created.

### Example B: Add a column with a safe backfill

Add a nullable column first, set values for existing rows, inspect the result, then make it mandatory if every row should have a value.

### Example C: Remove a temporary table

If staging_import is no longer needed and no application depends on it, drop it. If only its rows are temporary, use DELETE instead.

## Exercises with answers

### 1. What is DDL used for?

**Answer:** Creating and changing database structures such as schemas, tables, indexes, and constraints.

### 2. What does DROP TABLE remove?

**Answer:** The table definition and its rows. It is not the same as deleting rows while keeping the table.

### 3. Why can adding a NOT NULL column fail on a populated table?

**Answer:** Existing rows have no value for the new column, violating the required-value rule unless a default or backfill strategy supplies one.

### 4. Why name constraints explicitly?

**Answer:** Clear names make schema changes and error diagnosis easier than relying on generated names.

### 5. What should happen before a production schema migration?

**Answer:** Back up the database, test restoring it, and test the migration on realistic data.

### 6. Does an identity column guarantee consecutive values without gaps?

**Answer:** No. It generates keys, but gaps can occur and should not be treated as errors.

### 7. When should you use DELETE instead of DROP TABLE?

**Answer:** When the table structure must remain and only rows should be removed.

## Coding challenge: Build an event schema

Create two related tables: VENUE and EVENT. A venue has a generated key, required name, and optional capacity. An event has a generated key, required title and start timestamp, and a required venue foreign key. Capacity must be positive if supplied.

### Solution

~~~sql
CREATE TABLE venue (
    venue_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    venue_name VARCHAR(100) NOT NULL,
    capacity INT,
    CONSTRAINT venue_capacity_positive
        CHECK (capacity IS NULL OR capacity > 0)
);

CREATE TABLE event (
    event_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    starts_at TIMESTAMP NOT NULL,
    venue_id INT NOT NULL,
    CONSTRAINT event_venue_fk
        FOREIGN KEY (venue_id) REFERENCES venue (venue_id)
);
~~~

Create a venue row before creating an event that references it. If a schema change later renames a column, update application queries and tests as part of the same migration plan.

## Chapter recap

- CREATE, ALTER, and DROP define and change database structure.
- Use appropriate types, primary keys, defaults, and constraints when creating tables.
- Adding required columns to populated tables needs a backfill plan.
- Name important constraints so they are easy to diagnose and alter.
- DROP TABLE removes structure and rows; DELETE removes rows only.
- Back up and test schema changes before applying them to important data.
