# Chapter 029 - Update and Delete Rows Safely

## What you will learn

- Change existing rows with UPDATE.
- Remove rows with DELETE.
- Use WHERE conditions to target the intended records.
- Check affected-row counts before committing.
- Use transactions and parameters to make changes safer.

## 1. UPDATE changes existing values

UPDATE changes one or more columns in rows that match a condition.

~~~sql
UPDATE product
SET price = 19.99
WHERE product_id = 12;
~~~

The WHERE clause is essential. Without it, every row in the table is updated.

~~~sql
-- Changes every product price. Use only when that is intended.
UPDATE product
SET price = 19.99;
~~~

Before an important update, run a SELECT with the same WHERE condition and review which rows match.

## 2. Update more than one column

~~~sql
UPDATE member
SET full_name = 'Asha Rao',
    email = 'asha.rao@example.test'
WHERE member_id = 101;
~~~

Values must satisfy types and constraints. A duplicate email may violate a UNIQUE constraint, and NULL may violate NOT NULL.

## 3. Use expressions in UPDATE

A column can be updated using its current value:

~~~sql
UPDATE stock_item
SET quantity = quantity - 1
WHERE sku = 'PEN-BLUE'
  AND quantity > 0;
~~~

The condition prevents quantity from becoming negative. Check the affected-row count to learn whether an item was actually changed.

## 4. UPDATE with PreparedStatement

~~~java
String sql = "UPDATE member SET email = ? WHERE member_id = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setString(1, newEmail);
    statement.setInt(2, memberId);
    int changed = statement.executeUpdate();
    if (changed == 0) {
        System.out.println("No member matched that ID");
    } else if (changed > 1) {
        throw new SQLException("Expected at most one member");
    }
}
~~~

Parameters are values. They cannot replace a table name or column name. Use a fixed allow-list if the application must choose among identifiers.

## 5. DELETE removes rows

DELETE removes matching rows but leaves the table structure in place:

~~~sql
DELETE FROM task
WHERE task_id = 50;
~~~

Without WHERE, every row is removed. A primary key condition is a clear way to target one row.

Before a bulk delete, run a SELECT with the same condition and review the result. Foreign key rules can prevent deletion or cascade changes according to the schema's design.

## 6. Delete with a subquery

~~~sql
DELETE FROM product
WHERE discontinued = TRUE
  AND NOT EXISTS (
      SELECT 1
      FROM sale_line s
      WHERE s.product_id = product.product_id
  );
~~~

This removes discontinued products that have no sale lines. Confirm the condition matches retention requirements before executing it.

## 7. A safe change workflow

For important changes:

1. Begin a transaction when the connection uses manual commit.
2. Select and review the rows to be changed.
3. Run the update or delete with a narrow condition.
4. Check the affected-row count.
5. Query the result to verify the change.
6. Commit only if it matches expectations; otherwise roll back.

Auto-commit may commit each statement immediately. Set transaction behavior intentionally before relying on rollback.

## 8. Optimistic checks

A program can include the old value in the WHERE clause to avoid overwriting a concurrent change:

~~~sql
UPDATE product
SET price = ?
WHERE product_id = ?
  AND price = ?;
~~~

If the affected-row count is zero, the row may have changed since it was read or may no longer match. The application can reload and ask the user to retry.

## 9. Cascading relationships

A delete may fail when child rows reference the target parent. This is referential protection. Decide whether to delete children, archive them, or prevent parent deletion. Do not remove constraints merely to force a delete.

## 10. Avoid accidental mass changes

- Never concatenate raw input into SQL.
- Avoid running destructive statements without a WHERE check.
- Use primary keys or narrowly scoped conditions.
- Log the business action without logging secrets.
- Check row counts, especially when expecting exactly one row.
- Back up important data and test restore procedures.

## Worked examples

### Example A: Correct a member's email

First inspect:

~~~sql
SELECT member_id, email
FROM member
WHERE member_id = 101;
~~~

Then update by primary key and confirm the result.

### Example B: Reduce stock only when enough remains

~~~sql
UPDATE stock_item
SET quantity = quantity - 3
WHERE sku = 'PEN-BLUE'
  AND quantity >= 3;
~~~

If the affected-row count is zero, the SKU might not exist or the available quantity was insufficient.

### Example C: Remove expired temporary records

~~~sql
DELETE FROM temporary_token
WHERE expires_at < CURRENT_TIMESTAMP;
~~~

Check the number of affected rows and ensure the table is intended to contain only temporary tokens.

## Exercises with answers

### 1. What happens if UPDATE has no WHERE clause?

**Answer:** Every row in the table is updated.

### 2. What does DELETE remove?

**Answer:** Matching rows, while leaving the table structure in place.

### 3. Why preview a DELETE with SELECT?

**Answer:** The SELECT helps confirm which rows the same condition will target before removal.

### 4. What does executeUpdate return for an UPDATE or DELETE?

**Answer:** The number of affected rows reported by the driver.

### 5. How can the application avoid overwriting a newer value?

**Answer:** Include the previously read value in the WHERE condition and check whether a row was updated.

### 6. Can rollback undo a statement already committed under auto-commit?

**Answer:** No. Once committed, the transaction cannot be rolled back.

### 7. What should happen if an update affects more rows than expected?

**Answer:** Roll back if still possible, investigate the condition, and avoid committing unintended changes.

## Coding challenge: Update a student's score safely

Write JDBC code that updates a learner's score only if it is between 0 and 100 and the learner exists. The update should change exactly one row. Use a transaction and roll back if the expected row count is not one.

### Solution

~~~java
static void updateScore(Connection connection, int learnerId, int score)
        throws SQLException {
    if (score < 0 || score > 100) {
        throw new IllegalArgumentException("Score must be from 0 through 100");
    }

    boolean previousAutoCommit = connection.getAutoCommit();
    connection.setAutoCommit(false);

    try (PreparedStatement statement = connection.prepareStatement(
            "UPDATE exam_result SET score = ? WHERE learner_id = ?")) {
        statement.setInt(1, score);
        statement.setInt(2, learnerId);

        int changed = statement.executeUpdate();
        if (changed != 1) {
            connection.rollback();
            throw new SQLException("Expected exactly one learner row");
        }

        connection.commit();
    } catch (SQLException error) {
        connection.rollback();
        throw error;
    } finally {
        connection.setAutoCommit(previousAutoCommit);
    }
}
~~~

In a larger system, ensure this method owns the transaction before changing auto-commit. If a caller already manages a transaction, let that caller decide whether to commit or roll back.

## Chapter recap

- UPDATE changes values; DELETE removes rows.
- A missing WHERE clause can change or remove every row.
- Preview target rows, use parameters, and check affected-row counts.
- Transactions allow a group of changes to commit or roll back together.
- Constraints and foreign keys protect related data.
- Optimistic conditions can detect concurrent changes.
