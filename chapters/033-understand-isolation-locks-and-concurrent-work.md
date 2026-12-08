# Chapter 033 - Understand Isolation, Locks, and Concurrent Work

## What you will learn

- Understand how concurrent transactions interact.
- Recognize dirty reads, non-repeatable reads, and phantom rows.
- Choose a JDBC isolation level deliberately.
- Reduce lock conflicts and handle deadlocks.
- Design updates that remain correct under concurrent requests.

## 1. Why isolation matters

Several users may read or update the same database at the same time. Isolation controls how one transaction sees work performed by another transaction before that work is committed.

A database uses locks and other concurrency mechanisms to protect consistency. More isolation can provide stronger guarantees, but may reduce concurrency or increase waiting.

## 2. Common concurrency problems

- Dirty read: a transaction reads another transaction's uncommitted change.
- Non-repeatable read: a transaction reads a row twice and gets different committed values.
- Phantom row: repeating a range query returns a different set because another transaction inserted or deleted matching rows.
- Lost update: two writers overwrite each other's changes because both used an outdated value.

Isolation levels and application design address these problems in different ways.

## 3. JDBC isolation levels

JDBC defines these common isolation levels:

- TRANSACTION_READ_UNCOMMITTED
- TRANSACTION_READ_COMMITTED
- TRANSACTION_REPEATABLE_READ
- TRANSACTION_SERIALIZABLE

A connection reports its current level with getTransactionIsolation and can request another with setTransactionIsolation. The database may not support every level or every behavior exactly as expected. Confirm the Derby version's supported levels and test the application's requirements.

~~~java
int currentLevel = connection.getTransactionIsolation();
connection.setTransactionIsolation(Connection.TRANSACTION_SERIALIZABLE);
~~~

Set isolation before starting the transaction. Restore the expected value before returning a pooled connection.

## 4. Isolation level overview

- Read uncommitted offers the weakest visibility guarantees and can permit dirty reads where supported.
- Read committed prevents reading uncommitted changes, but another transaction may change a row between reads.
- Repeatable read keeps previously read rows stable for the transaction, but a new row matching a range may still appear depending on database semantics.
- Serializable aims to make concurrent transactions behave like a serial order, often with more blocking or retries.

Do not select the strongest level automatically. Choose based on correctness requirements, then measure contention.

## 5. Derby locking

Derby uses locks to coordinate concurrent operations. A transaction can wait for a lock held by another transaction. A lock timeout can cause a statement or transaction to fail. A deadlock occurs when transactions wait on each other in a cycle.

A deadlock victim is typically rolled back by the database, and the application must handle the failure and retry the whole transaction when safe. Derby reports SQLStates for transaction rollback and lock errors; inspect the actual SQLState and vendor code for the installed release.

## 6. Reduce lock conflicts

- Keep transactions short.
- Update rows in a consistent order across code paths.
- Avoid waiting for users or external services while a transaction is open.
- Use selective WHERE conditions and suitable indexes.
- Read only the data needed.
- Commit promptly after the business operation is complete.
- Retry only transient transaction failures, with a bounded retry policy.

## 7. Prevent lost updates with a version column

An optimistic locking pattern stores a version number:

~~~sql
UPDATE document
SET body = ?, version_no = version_no + 1
WHERE document_id = ?
  AND version_no = ?;
~~~

The application supplies the version it read. If another transaction already changed the row, the update affects zero rows. The application can reload the latest value or ask the user to resolve the conflict.

A timestamp can also serve as a version marker, but a numeric version is often clearer and avoids timestamp precision assumptions.

## 8. Use atomic conditional updates

Instead of reading a quantity, calculating a new one in the application, and writing it back, express the condition and update together:

~~~sql
UPDATE stock_item
SET quantity = quantity - ?
WHERE sku = ?
  AND quantity >= ?;
~~~

Check the affected-row count. This avoids overselling when concurrent requests attempt to decrement the same stock.

## 9. Transaction retry rules

Retry a transaction only when the failure is transient and the operation is safe to repeat. The transaction should be designed to be idempotent or protected by unique request identifiers where necessary.

Never blindly retry every SQLException. A syntax error, constraint violation, missing row, or permission error will not be fixed by repeating the same statement.

## Worked examples

### Example A: Two users reserve the last seat

Both users read available_seats = 1. A naive read-then-write can let both believe they reserved it. Use a conditional update that decrements only when the current value is greater than zero, and require exactly one affected row.

### Example B: Consistent update order

One process updates account A then B, while another updates B then A. They can deadlock. If all code updates account IDs in ascending order, lock acquisition becomes more consistent and deadlock risk can be reduced.

### Example C: Conflict with a document version

A user opens document version 8. Another user saves version 9. The first user's update with WHERE version_no = 8 affects zero rows, revealing the conflict instead of overwriting the newer content silently.

## Exercises with answers

### 1. What is a dirty read?

**Answer:** Reading a value another transaction has changed but not committed.

### 2. Which JDBC level aims for the strongest serial behavior?

**Answer:** TRANSACTION_SERIALIZABLE.

### 3. Why are short transactions helpful?

**Answer:** They hold locks and database resources for less time, reducing contention.

### 4. What does an update affecting zero rows mean in optimistic locking?

**Answer:** The row may have changed since it was read, or it may no longer meet the WHERE condition.

### 5. Should an application retry every database error?

**Answer:** No. Retry only errors known to be transient and operations safe to repeat.

### 6. How can consistent row ordering reduce deadlocks?

**Answer:** Transactions acquire locks in the same order, reducing circular wait patterns.

### 7. Why use one conditional UPDATE for stock decrement?

**Answer:** The database checks the current quantity and performs the decrement atomically, preventing concurrent requests from taking the same last item.

## Coding challenge: Reserve inventory without overselling

Write JDBC code to decrease stock by a requested positive quantity only if enough stock exists. Use a prepared statement and report success only when one row changed.

### Solution

~~~java
static boolean reserve(Connection connection, String sku, int requested)
        throws SQLException {
    if (requested <= 0) {
        throw new IllegalArgumentException("Requested quantity must be positive");
    }

    String sql =
        "UPDATE stock_item " +
        "SET quantity = quantity - ? " +
        "WHERE sku = ? AND quantity >= ?";

    try (PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setInt(1, requested);
        statement.setString(2, sku);
        statement.setInt(3, requested);
        return statement.executeUpdate() == 1;
    }
}
~~~

When auto-commit is disabled, the caller should commit the successful reservation or roll back the surrounding transaction. The database constraint quantity >= 0 provides an additional guard against invalid data.

## Chapter recap

- Isolation determines what concurrent transactions can observe.
- Dirty reads, non-repeatable reads, phantoms, and lost updates are different problems.
- JDBC exposes standard isolation levels, but verify Derby support and behavior.
- Short transactions and consistent update ordering reduce lock conflicts.
- Conditional updates and version checks help prevent lost updates.
- Retry only known transient failures and only when repeating the operation is safe.
