# Chapter 032 - Manage Transactions with COMMIT and ROLLBACK

## What you will learn

- Understand transactions as groups of database operations.
- Commit successful work and roll back failed work.
- Control JDBC auto-commit behavior.
- Use savepoints for partial rollback.
- Design transactions that keep related changes consistent.

## 1. What is a transaction?

A transaction is a unit of work. It can contain one statement or several statements that should succeed or fail together.

For example, transferring money between two accounts requires subtracting from one and adding to the other. If only one change succeeds, the data is wrong. A transaction groups both updates.

## 2. COMMIT makes changes permanent

COMMIT ends the current transaction and makes its successful changes permanent.

~~~sql
UPDATE account
SET balance = balance - 25.00
WHERE account_id = 1;

UPDATE account
SET balance = balance + 25.00
WHERE account_id = 2;

COMMIT;
~~~

Do not commit until every required operation has succeeded and the application has checked the outcomes.

## 3. ROLLBACK cancels uncommitted changes

ROLLBACK abandons changes made in the current transaction since its start or last commit.

~~~sql
UPDATE inventory
SET quantity = quantity - 1
WHERE sku = 'PEN-BLUE';

ROLLBACK;
~~~

After rollback, the uncommitted update is undone. A rollback cannot undo work that has already been committed.

## 4. JDBC auto-commit

A new JDBC connection commonly begins with auto-commit enabled. In this mode, each completed statement is committed automatically.

For a multi-step operation, disable auto-commit and explicitly decide the outcome:

~~~java
connection.setAutoCommit(false);
try {
    // Run related statements.
    connection.commit();
} catch (SQLException error) {
    connection.rollback();
    throw error;
}
~~~

Restore the previous setting when writing reusable code, and do not unexpectedly change a connection owned by another component.

## 5. A transfer example

~~~java
static void transfer(Connection connection, int fromId, int toId,
                     BigDecimal amount) throws SQLException {
    boolean previousAutoCommit = connection.getAutoCommit();
    connection.setAutoCommit(false);

    try {
        int debited;
        try (PreparedStatement debit = connection.prepareStatement(
                "UPDATE account SET balance = balance - ? " +
                "WHERE account_id = ? AND balance >= ?")) {
            debit.setBigDecimal(1, amount);
            debit.setInt(2, fromId);
            debit.setBigDecimal(3, amount);
            debited = debit.executeUpdate();
        }

        if (debited != 1) {
            throw new SQLException("Source account missing or balance too low");
        }

        int credited;
        try (PreparedStatement credit = connection.prepareStatement(
                "UPDATE account SET balance = balance + ? WHERE account_id = ?")) {
            credit.setBigDecimal(1, amount);
            credit.setInt(2, toId);
            credited = credit.executeUpdate();
        }

        if (credited != 1) {
            throw new SQLException("Destination account does not exist");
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

A production method should also validate that the amount is positive, that the account IDs differ if required, and that the caller owns the transaction. This sample demonstrates the atomic outcome: both account updates commit, or neither update remains.

## 6. Savepoints

A savepoint marks a place inside a transaction. You can roll back to it without abandoning earlier work.

~~~java
Savepoint savepoint = connection.setSavepoint("after_header");
try {
    // Attempt an optional group of detail operations.
} catch (SQLException error) {
    connection.rollback(savepoint);
    // The transaction can continue from the savepoint.
}
~~~

Use savepoints only when partial rollback matches the business rule. A final commit or full rollback still ends the transaction.

## 7. Transaction boundaries

Keep a transaction as short as practical. Do not hold locks while waiting for a user to fill a form or while making a slow network request.

A transaction should usually include the database reads and writes needed for one consistent business action. Validate user input before starting it where possible.

## 8. Statement errors and transaction state

After a statement fails, decide whether to roll back the whole transaction or recover using a savepoint. Do not continue blindly after a failure. Some constraints or database errors may leave the transaction unable to proceed until rollback.

Preserve the original exception if rollback also fails. Log both errors so the failure can be diagnosed.

## 9. DDL and transaction caution

Schema changes may have transaction behavior different from ordinary row updates. Do not assume that every DDL statement can be rolled back. Handle DDL through migration steps, backups, and tested recovery procedures.

## 10. Auto-commit and connection pools

A pooled connection is reused. Return it in a clean state: close statements, commit or roll back, and restore connection settings required by the pool. Never return a connection with an unfinished transaction.

## Worked examples

### Example A: All-or-nothing order

Insert an order header and its line items in one transaction. If any item insert fails, roll back the header and all lines. Otherwise commit them together.

### Example B: Optional audit detail

If the main order must succeed but an optional annotation may fail, a savepoint can allow the application to roll back just the annotation, provided the business rule permits that result.

### Example C: A failed validation

If the user requests a transfer amount larger than the source balance, the debit update affects zero rows. Roll back and report the business error without crediting the destination account.

## Exercises with answers

### 1. What does COMMIT do?

**Answer:** It ends the transaction and makes its changes permanent.

### 2. What does ROLLBACK do?

**Answer:** It cancels uncommitted changes in the current transaction.

### 3. Can rollback undo an already committed update?

**Answer:** No. A commit is permanent from the transaction's perspective.

### 4. Why disable auto-commit for a money transfer?

**Answer:** The debit and credit must succeed or fail together.

### 5. What is a savepoint used for?

**Answer:** It marks a place within a transaction so the application can roll back part of the work while preserving earlier work.

### 6. Why should transactions be short?

**Answer:** Long transactions can hold locks and resources longer, increasing contention and the chance of conflicts.

### 7. What should a pooled connection do before it is returned?

**Answer:** Finish or roll back its transaction, close resources, and restore expected connection settings.

## Coding challenge: Place an order atomically

Write a transaction outline that inserts an order header and then inserts two lines. If either line fails, roll back the entire order. Commit only after both lines succeed.

### Solution

~~~java
connection.setAutoCommit(false);
try {
    long orderId = insertOrderHeader(connection, customerId);

    insertOrderLine(connection, orderId, firstProductId, firstQuantity);
    insertOrderLine(connection, orderId, secondProductId, secondQuantity);

    connection.commit();
} catch (SQLException error) {
    connection.rollback();
    throw error;
}
~~~

The helper methods should use PreparedStatement and verify their affected-row counts. In reusable code, record and restore the previous auto-commit mode and ensure the method does not take over a transaction owned by its caller.

## Chapter recap

- Transactions group operations that must succeed or fail together.
- COMMIT makes changes permanent; ROLLBACK cancels uncommitted work.
- JDBC auto-commit commits statements individually unless disabled.
- Savepoints support deliberate partial rollback.
- Keep transactions short and check the outcome of every important statement.
- Return pooled connections in a clean transaction state.
