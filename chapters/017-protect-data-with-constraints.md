# Chapter 017 - Protect Data with Constraints

## What you will learn

- Use constraints to prevent invalid rows from entering a table.
- Choose primary keys, foreign keys, unique, check, and not-null rules.
- Understand how constraints treat NULL.
- Add constraints to existing tables and diagnose violations.
- Design related tables that keep their data consistent.

## 1. Let the database enforce important rules

A validation rule written only in an application can be bypassed by another program or an import script. A database constraint protects the data regardless of which client sends a statement.

For example, if quantity must never be negative, a CHECK constraint stores that rule with the table. Every insert and update must obey it.

## 2. Primary keys identify rows

A primary key uniquely identifies each row and cannot be NULL. A table has one primary key, which can contain one column or several columns.

~~~sql
CREATE TABLE student (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL
);
~~~

A composite key combines columns:

~~~sql
CREATE TABLE enrollment (
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrolled_on DATE NOT NULL,
    PRIMARY KEY (student_id, course_id)
);
~~~

The key expresses that a student can be enrolled in a particular course only once. If the application needs a compact generated identifier, use a separate primary key and a UNIQUE constraint for the real-world combination.

## 3. Foreign keys preserve relationships

A foreign key requires a value to match a key in another table. It prevents child rows from pointing to a missing parent.

~~~sql
CREATE TABLE course (
    course_id INT PRIMARY KEY,
    title VARCHAR(100) NOT NULL
);

CREATE TABLE enrollment (
    enrollment_id INT PRIMARY KEY,
    course_id INT NOT NULL,
    student_name VARCHAR(100) NOT NULL,
    CONSTRAINT enrollment_course_fk
        FOREIGN KEY (course_id) REFERENCES course (course_id)
);
~~~

Insert the parent row before inserting a child row that references it. A foreign key may be nullable when the relationship is optional. A NOT NULL constraint makes the relationship required.

Deleting or changing a parent key that has child rows can be restricted. Referential actions such as CASCADE or SET NULL affect dependent rows and must be chosen intentionally. Restricting parent deletion is often the safest default for a beginner schema.

## 4. UNIQUE prevents duplicate values

A UNIQUE constraint prevents duplicate values in one or more columns.

~~~sql
CREATE TABLE account (
    account_id INT PRIMARY KEY,
    email VARCHAR(254) NOT NULL,
    CONSTRAINT account_email_unique UNIQUE (email)
);
~~~

For a combination of columns:

~~~sql
CONSTRAINT student_course_once UNIQUE (student_id, course_id)
~~~

NULL behavior can differ from ordinary duplicate-value intuition, and SQL NULL is not equal to another NULL. When a value is required and unique, declare both NOT NULL and UNIQUE.

## 5. NOT NULL requires a value

~~~sql
CREATE TABLE product (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(80) NOT NULL,
    description VARCHAR(300)
);
~~~

product_name must have a value. description may be NULL because it is optional. NOT NULL does not prevent an empty string; an empty string is still a value. Add a CHECK rule if the domain requires non-empty content.

## 6. CHECK validates a condition

A CHECK constraint accepts rows for which the condition is true or unknown due to NULL. This means that a CHECK alone may not reject NULL; combine it with NOT NULL when a value must be present.

~~~sql
CREATE TABLE score (
    score_id INT PRIMARY KEY,
    points INT NOT NULL CHECK (points BETWEEN 0 AND 100)
);
~~~

A named table-level check is easier to diagnose:

~~~sql
CREATE TABLE item (
    item_id INT PRIMARY KEY,
    price DECIMAL(9, 2) NOT NULL,
    quantity INT NOT NULL,
    CONSTRAINT item_values_nonnegative
        CHECK (price >= 0 AND quantity >= 0)
);
~~~

## 7. Name constraints

Names help you understand an error and later alter the table.

~~~sql
CREATE TABLE account (
    account_id INT PRIMARY KEY,
    email VARCHAR(254) NOT NULL,
    CONSTRAINT account_email_unique UNIQUE (email),
    CONSTRAINT account_email_format CHECK (email LIKE '%_@_%._%')
);
~~~

The example pattern is only a simple illustration. Real email validation is more nuanced and should be applied according to the application's needs. A constraint should express a clear domain rule, not an overly complicated approximation.

## 8. Add a constraint after table creation

~~~sql
ALTER TABLE product
ADD CONSTRAINT product_price_nonnegative CHECK (price >= 0);
~~~

The existing rows must satisfy the new constraint. If invalid rows already exist, the statement can fail. Before adding a rule, query for rows that violate the proposed condition and repair them intentionally.

For example:

~~~sql
SELECT product_id, price
FROM product
WHERE price < 0;
~~~

Do not hide a failed constraint creation and continue as if protection is active. Verify the rule exists and test both valid and invalid examples.

## 9. Constraints and delete behavior

Suppose a category has products. A foreign key may prevent deleting a category while its products remain. This protects data from becoming orphaned.

Before choosing a cascading action, ask:

- Should deleting a parent really delete the children?
- Should the child relationship become empty?
- Should the database block the operation until the child rows are handled?

Use CASCADE only when deleting dependent records is the correct business rule. For historical records such as invoices, preserving the parent or using a deliberate archival design is often preferable.

## 10. Diagnose a constraint violation

A constraint violation means the proposed change would make the database inconsistent. Read the SQLState and constraint name, then inspect the statement's values.

Common causes include:

- A duplicate primary key.
- A NULL in a NOT NULL column.
- A child key that has no matching parent.
- A value outside the allowed CHECK range.
- A duplicate value covered by UNIQUE.

Fix the data or the intended rule. Do not remove a valid constraint simply to make an invalid row insert successfully.

## Worked examples

### Example A: Prevent negative stock

~~~sql
CREATE TABLE stock (
    sku VARCHAR(20) PRIMARY KEY,
    quantity INT NOT NULL CHECK (quantity >= 0)
);
~~~

An insert of quantity 7 succeeds. An insert of quantity -2 fails.

### Example B: Prevent duplicate enrollment

~~~sql
CREATE TABLE enrollment (
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    PRIMARY KEY (student_id, course_id)
);
~~~

The same student and course pair cannot be inserted twice.

### Example C: Require a valid department

A staff table can reference a department key. The department must exist before the staff record is inserted. This prevents a typo from silently creating an unknown department.

## Exercises with answers

### 1. What does a primary key guarantee?

**Answer:** Each row has a unique, non-NULL key value.

### 2. What does a foreign key protect against?

**Answer:** A child row referring to a parent row that does not exist.

### 3. Does CHECK (points >= 0) always reject NULL?

**Answer:** No. A check condition that evaluates to unknown because of NULL can pass. Use NOT NULL as well when the value is required.

### 4. Why combine NOT NULL and UNIQUE for an email field?

**Answer:** UNIQUE prevents duplicate non-NULL values, while NOT NULL ensures every row actually has an email value.

### 5. What happens when existing rows violate a new CHECK rule?

**Answer:** Adding the rule can fail. Find and repair invalid data before applying the constraint.

### 6. When should ON DELETE CASCADE be selected?

**Answer:** Only when deleting a parent should intentionally delete every dependent child row.

### 7. Is an empty string the same as NULL?

**Answer:** No. An empty string is a present text value; NULL represents missing or unknown data.

## Coding challenge: Design consistent library tables

Create tables for MEMBER, BOOK, and LOAN. Members and books have primary keys. A loan references both, has a checkout date and optional return date, and must not have a return date earlier than its checkout date. Prevent a member from borrowing the same book more than once on the same checkout date.

### Solution

~~~sql
CREATE TABLE member (
    member_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(254) NOT NULL,
    CONSTRAINT member_email_unique UNIQUE (email)
);

CREATE TABLE book (
    book_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(160) NOT NULL
);

CREATE TABLE loan (
    loan_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    member_id INT NOT NULL,
    book_id INT NOT NULL,
    checked_out_on DATE NOT NULL,
    returned_on DATE,
    CONSTRAINT loan_member_fk
        FOREIGN KEY (member_id) REFERENCES member (member_id),
    CONSTRAINT loan_book_fk
        FOREIGN KEY (book_id) REFERENCES book (book_id),
    CONSTRAINT loan_dates_valid
        CHECK (returned_on IS NULL OR returned_on >= checked_out_on),
    CONSTRAINT loan_member_book_day_unique
        UNIQUE (member_id, book_id, checked_out_on)
);
~~~

The foreign keys prevent missing members or books. The date check allows an open loan with returned_on NULL and rejects an earlier return date. The unique rule prevents a duplicate checkout record for the same member, book, and date.

## Chapter recap

- Constraints keep invalid and inconsistent data out of the database.
- Primary keys identify rows; foreign keys preserve relationships.
- UNIQUE prevents duplicate values, and NOT NULL requires a value.
- CHECK enforces a condition, but NULL may need a separate NOT NULL rule.
- Name important constraints and inspect existing data before adding new rules.
- Cascading deletes should match an intentional data-retention rule.
