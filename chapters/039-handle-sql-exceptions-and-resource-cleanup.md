# Chapter 039 - Handle SQL Exceptions and Resource Cleanup

## What you will learn

- Read useful information from SQLException.
- Inspect SQLState, vendor code, and chained exceptions.
- Close JDBC resources reliably.
- Roll back failed transactions.
- Report errors without leaking credentials or sensitive data.

## 1. What is SQLException?

JDBC reports database access failures with SQLException. It can include a message, SQLState, vendor-specific error code, and a chain of additional exceptions.

~~~java
catch (SQLException error) {
    System.err.println(error.getMessage());
    System.err.println(error.getSQLState());
    System.err.println(error.getErrorCode());
}
~~~

Do not rely only on the message text. Messages can vary by driver and release. SQLState categorizes errors, while the vendor code provides database-specific detail.

## 2. Inspect chained exceptions

A driver may provide more than one SQLException:

~~~java
for (SQLException current = error;
     current != null;
     current = current.getNextException()) {
    System.err.println("SQLState=" + current.getSQLState()
            + ", code=" + current.getErrorCode()
            + ", message=" + current.getMessage());
}
~~~

Log enough context to diagnose the failure, but do not log passwords, access tokens, or sensitive personal values.

## 3. Use try-with-resources

JDBC resources should close even if code fails. Try-with-resources is the preferred pattern:

~~~java
String sql = "SELECT member_id, full_name FROM member WHERE active = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setBoolean(1, true);
    try (ResultSet rows = statement.executeQuery()) {
        while (rows.next()) {
            System.out.println(rows.getString("full_name"));
        }
    }
}
~~~

Resources close in reverse order. A ResultSet closes before its statement, and the statement closes before the connection if all are declared in one block.

## 4. Roll back a failed transaction

When auto-commit is disabled, a failed operation should lead to a deliberate rollback or recovery.

~~~java
connection.setAutoCommit(false);
try {
    performChanges(connection);
    connection.commit();
} catch (SQLException error) {
    try {
        connection.rollback();
    } catch (SQLException rollbackError) {
        error.addSuppressed(rollbackError);
    }
    throw error;
}
~~~

Suppressed exceptions preserve the original failure while recording that rollback also failed. In reusable code, save and restore the previous auto-commit state, and ensure the method owns the transaction it manages.

## 5. Handle expected errors narrowly

Sometimes an application expects a specific error, such as a duplicate value. Compare SQLState or a known constraint name for the Derby version in use.

Do not catch every SQLException and continue as if the operation succeeded. A connection failure, permission error, syntax error, or disk problem requires a different response.

For a create-if-missing schema task, a migration tool or explicit metadata check can be clearer than catching a broad exception from CREATE TABLE.

## 6. Separate user messages from diagnostics

Users should see a helpful message such as "The record could not be saved. Please retry." Logs can contain a request identifier, SQLState, and a sanitized error context.

Avoid showing raw SQL, database paths, internal hostnames, or stack traces to untrusted users. Do not hide details from trusted logs needed for diagnosis.

## 7. Retry only transient failures

A deadlock or temporary lock timeout may be retryable. A malformed SQL statement or a constraint violation is usually not fixed by repeating it.

A retry policy should:

- Recognize only known transient SQLStates.
- Limit the number of attempts.
- Wait briefly between attempts when appropriate.
- Retry the whole transaction, not just one statement in the middle.
- Ensure repeated actions are safe or idempotent.

## 8. Close connections and pools carefully

A Connection should be closed when its unit of work ends. With a pool, close usually returns the logical connection to the pool. Always finish or roll back the transaction and restore connection settings first.

Do not keep ResultSets or statements open after returning the connection.

## 9. Common error categories

- Syntax or object-name error: check SQL spelling, schema, and case.
- Constraint violation: check the row values and relationships.
- Authentication or authorization error: check configured identity and privileges.
- Connection error: check driver, URL, server, and network.
- Transaction rollback or lock error: inspect SQLState and retry policy.
- Storage or I/O failure: stop unsafe writes and follow recovery procedures.

## Worked examples

### Example A: Report a missing row

An update with a primary key condition changes zero rows. This is not necessarily a SQLException. Check the update count and report that the record was not found.

### Example B: Duplicate email

An insert violates a unique constraint. Keep the database integrity rule, translate the known failure into a clear "email already exists" response, and preserve diagnostics for unexpected SQLStates.

### Example C: Rollback also fails

If a statement fails and rollback also fails, keep both exceptions. The original statement error explains the initiating failure; the rollback error warns that transaction cleanup was not confirmed.

## Exercises with answers

### 1. Why is SQLState useful?

**Answer:** It categorizes the error more reliably than parsing a message string.

### 2. How do you inspect the next SQLException in a chain?

**Answer:** Call getNextException repeatedly until it returns null.

### 3. What does try-with-resources do for JDBC objects?

**Answer:** It closes them automatically when the block ends, including when an exception occurs.

### 4. What should happen to a manual-commit transaction after a failed operation?

**Answer:** Roll it back or follow a defined recovery path before reusing the connection.

### 5. Should every SQLException be retried?

**Answer:** No. Retry only known transient failures and safe operations.

### 6. What is a suppressed exception useful for?

**Answer:** It preserves a secondary cleanup failure, such as rollback failure, alongside the original exception.

### 7. Should database credentials appear in logs?

**Answer:** No. Credentials and other secrets must be excluded from logs.

## Coding challenge: Add a safe transaction wrapper

Write a method that runs two SQL updates in a transaction, commits when both succeed, rolls back on SQLException, and preserves a rollback error as suppressed. Restore the previous auto-commit setting.

### Solution

~~~java
static void runTransfer(Connection connection, int fromId, int toId,
                        BigDecimal amount) throws SQLException {
    boolean oldAutoCommit = connection.getAutoCommit();
    connection.setAutoCommit(false);

    try {
        updateAccount(connection, fromId, amount.negate());
        updateAccount(connection, toId, amount);
        connection.commit();
    } catch (SQLException error) {
        try {
            connection.rollback();
        } catch (SQLException rollbackError) {
            error.addSuppressed(rollbackError);
        }
        throw error;
    } finally {
        connection.setAutoCommit(oldAutoCommit);
    }
}
~~~

A complete implementation should validate the amount and check each update count. The wrapper preserves rollback failure details and restores the connection mode. If restoring auto-commit fails, that exception also needs to be surfaced or recorded by the caller.

## Chapter recap

- SQLException provides message, SQLState, vendor code, and chained exceptions.
- Use SQLState and known constraint information instead of parsing messages.
- Try-with-resources closes connections, statements, and result sets.
- Roll back failed manual transactions and preserve cleanup errors.
- Retry only known transient failures with a bounded policy.
- Keep credentials and sensitive data out of user messages and logs.
