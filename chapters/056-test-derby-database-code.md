# Chapter 056 - Test Derby Database Code

## What you will learn

- Test repository methods against a real Derby engine.
- Create isolated databases for tests.
- Arrange schema and sample data consistently.
- Verify both successful behavior and constraint failures.
- Keep tests independent and clean up resources.

## 1. Why test database code?

A repository can compile while its SQL is wrong. Database tests verify table definitions, queries, constraints, and transaction behavior against Derby.

Useful layers include:

- Unit tests for validation that does not need a database.
- Integration tests for repository methods and SQL.
- Migration tests that build a database from an empty state.
- End-to-end tests for a full application workflow.

## 2. Use an isolated test database

Each test or test suite should use a database that cannot modify a developer's or production data. A Derby in-memory URL can be useful for short-lived tests:

~~~text
jdbc:derby:memory:testDB;create=true
~~~

In-memory databases are not persistent. Their lifecycle depends on the Derby engine and database shutdown behavior. Verify how the selected Derby release keeps them alive across connections and test cases.

A temporary directory database can be a better choice when persistence or restart behavior must be tested. Remove only the test-owned directory after the engine is shut down.

## 3. Arrange schema and fixtures

Create tables using the same migration or schema setup used by the application. Insert small, explicit fixture rows.

~~~sql
INSERT INTO category (category_id, category_name)
VALUES (1, 'Fiction');

INSERT INTO book (book_id, title, category_id)
VALUES (10, 'River Atlas', 1);
~~~

Use unique keys and predictable values. Avoid depending on insertion order; query with ORDER BY.

## 4. Test repository behavior

A test for listing books can verify:

- The expected row is returned.
- The title maps to the right field.
- A filter excludes non-matching rows.
- Empty results return an empty list rather than null.
- Resources close even if reading fails.

## 5. Test constraints and invalid cases

Test invalid data as well as valid data:

- Duplicate primary key.
- Missing required value.
- Missing foreign-key parent.
- CHECK range violation.
- Duplicate unique value.

Assert the expected failure category or SQLState carefully, while allowing the test to report unexpected database errors.

## 6. Test transactions

For a multi-step operation, verify both success and failure cases:

- Successful operation commits all rows.
- Failed second step rolls back earlier changes.
- A retry does not create duplicates.
- A conflict affects the expected row count.

Use a fresh database or clean fixtures between tests so one test's transaction does not affect another.

## 7. Test migrations

Run the migration sequence against an empty database, and upgrade a database created from the previous version. Assert that required tables, columns, constraints, and data transformations exist.

A migration test should catch accidental dependence on a developer's local database state.

## 8. Test embedded and Network Client separately

Embedded mode and Network Client mode have different drivers, URLs, processes, and security configuration. A test suite should cover the modes the application deploys, especially authentication and TLS if required.

Do not assume a successful embedded test proves server setup is correct.

## 9. Test data and time deterministically

Avoid tests that depend on the current clock or random sample data unless the behavior is specifically under test. Pass dates as parameters and use fixed fixture values. For timestamp boundary tests, include fractional seconds and period boundaries.

## 10. Test cleanup

Close ResultSets, statements, and connections even after assertion failures. Shut down or discard test-owned databases according to the lifecycle rules of the chosen mode.

Do not delete database files while Derby is still using them.

## Worked examples

### Example A: Empty result

Call a repository method with a category ID that has no books. Assert that the returned collection is empty.

### Example B: Foreign key violation

Attempt to insert an enrollment for a course that does not exist. Assert that Derby rejects it and that the test database remains usable afterward.

### Example C: Rollback verification

Start a transaction, insert a parent, force a child insert to fail, roll back, then query the parent table and confirm the parent row is absent.

## Exercises with answers

### 1. Why should database tests use an isolated database?

**Answer:** To prevent tests from modifying developer or production data and to make results repeatable.

### 2. What should a test do when a query has no matching rows?

**Answer:** Verify the intended empty result behavior, such as an empty collection.

### 3. Why test constraint violations?

**Answer:** They confirm database integrity rules are active and application errors are handled correctly.

### 4. Does an embedded test prove Network Server TLS works?

**Answer:** No. Network mode and transport security need separate tests.

### 5. Why use deterministic date values in tests?

**Answer:** Tests should not change behavior based on the day or time when they run.

### 6. What must happen before deleting a test database directory?

**Answer:** The Derby engine must no longer be using it, and the directory must belong to the test.

### 7. Why test migrations from an empty and prior schema?

**Answer:** New installations and upgrades follow different paths and both must work.

## Coding challenge: Test an inventory reservation

Write a test plan and core assertion for a repository method that reserves stock. It should succeed when enough inventory exists, fail when stock is insufficient, and never leave a negative quantity.

### Solution

Test setup inserts one stock row with quantity 5. Call reserve for quantity 3 and assert success. Query the row and assert quantity is 2. Then call reserve for quantity 4 and assert it returns false. Query again and assert quantity remains 2. Also test quantity zero and a missing SKU.

The repository update should be atomic:

~~~sql
UPDATE stock_item
SET quantity = quantity - ?
WHERE sku = ?
  AND quantity >= ?;
~~~

The result is successful only when exactly one row changes. A database CHECK constraint quantity >= 0 provides another layer of protection.

## Chapter recap

- Test database code against an isolated Derby database.
- Build schema and fixtures deterministically.
- Test success, empty results, constraints, transactions, and migrations.
- Test Network Client behavior separately from embedded mode.
- Keep date/time tests deterministic.
- Shut down test databases before removing their files.
