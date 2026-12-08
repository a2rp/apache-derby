# Chapter 037 - Perform Batch Updates and Transactional Writes

## What you will learn

- Add many parameter sets to one JDBC batch.
- Execute batch inserts and updates efficiently.
- Interpret update counts.
- Wrap a batch in a transaction.
- Handle failures and avoid partial application state.

## 1. What is a JDBC batch?

A batch groups repeated executions of a statement. It is useful when many rows use the same SQL structure but different values, such as importing a list of products.

Without batching, the application executes the statement once for each row. With batching, it adds parameter sets and executes them together.

## 2. Batch inserts with PreparedStatement

~~~java
String sql = "INSERT INTO product (product_id, product_name, price) " +
             "VALUES (?, ?, ?)";

try (PreparedStatement statement = connection.prepareStatement(sql)) {
    for (Product product : products) {
        statement.setInt(1, product.id());
        statement.setString(2, product.name());
        statement.setBigDecimal(3, product.price());
        statement.addBatch();
    }

    int[] counts = statement.executeBatch();
    System.out.println("Batch entries: " + counts.length);
}
~~~

Each call to addBatch stores the current parameter values for execution. The same statement can be reused with new values.

## 3. Read update counts

executeBatch returns an array of update counts. A positive number usually indicates how many rows were changed. SUCCESS_NO_INFO means the command succeeded but the exact count is not known. EXECUTE_FAILED indicates a failed command in drivers that continue processing.

~~~java
for (int count : counts) {
    if (count == Statement.EXECUTE_FAILED) {
        throw new SQLException("A batch item failed");
    }
}
~~~

The driver may stop at the first failure or continue, depending on its behavior. A BatchUpdateException can contain partial update counts. Inspect the exception and the database transaction state rather than assuming all commands succeeded or failed uniformly.

## 4. Use a transaction for all-or-nothing imports

If all rows must be inserted together, disable auto-commit and commit only after the full batch succeeds.

~~~java
boolean oldAutoCommit = connection.getAutoCommit();
connection.setAutoCommit(false);

try {
    // Prepare and execute one or more batches.
    connection.commit();
} catch (SQLException error) {
    connection.rollback();
    throw error;
} finally {
    connection.setAutoCommit(oldAutoCommit);
}
~~~

Transactions define the atomic outcome. Batching groups statement execution; it does not by itself guarantee all-or-nothing behavior.

## 5. Chunk very large imports

A batch containing millions of parameter sets can consume substantial memory. Process records in chunks, such as a few hundred or a few thousand at a time, and commit based on the application's recovery requirements.

For a single all-or-nothing import, chunk batches inside one transaction if the transaction size is reasonable. For larger jobs, commit per chunk and track progress so the import can resume safely.

## 6. Validate before adding to a batch

Validate data before placing it in the batch:

- Required fields are present.
- Numeric values are in range.
- Text lengths fit the schema.
- Foreign key parents exist or are included earlier.
- Duplicate keys are handled according to the import rule.

Database constraints remain the final integrity check.

## 7. Clear and reuse a batch

After executeBatch, clearBatch can remove any pending commands before adding another group:

~~~java
statement.executeBatch();
statement.clearBatch();
~~~

Many drivers clear the batch after execution, but explicit clearing makes reuse intent clear. Do not accidentally execute stale entries twice.

## 8. Batch updates

A batch can reuse an UPDATE statement for many keys:

~~~java
String sql = "UPDATE stock_item SET quantity = ? WHERE sku = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    for (StockChange change : changes) {
        statement.setInt(1, change.quantity());
        statement.setString(2, change.sku());
        statement.addBatch();
    }
    int[] counts = statement.executeBatch();
}
~~~

Check counts when each requested key must match exactly one row. A zero count may mean the key was missing or the value did not change, depending on driver semantics.

## 9. Batch with generated keys

Batch inserts that generate identity keys may have driver-specific generated-key behavior. Do not assume keys are returned in the same convenient form across drivers. If each generated key is required, verify Derby and JDBC driver support for the exact version, or use a strategy that inserts and retrieves keys in a controlled way.

## 10. Diagnose batch failures

When a batch fails:

1. Read the BatchUpdateException and its chained exceptions.
2. Inspect returned update counts.
3. Determine whether the transaction is still active.
4. Roll back the intended transaction when atomicity is required.
5. Find the offending input row.
6. Fix or reject that row and retry according to policy.

Do not log secrets or full sensitive records while diagnosing failures.

## Worked examples

### Example A: Insert an import chunk

~~~java
for (int start = 0; start < rows.size(); start += chunkSize) {
    int end = Math.min(start + chunkSize, rows.size());
    for (int i = start; i < end; i++) {
        bindRow(statement, rows.get(i));
        statement.addBatch();
    }
    statement.executeBatch();
    statement.clearBatch();
}
~~~

The chunk size should be measured for the workload. It is not a universal constant.

### Example B: All-or-nothing update

Run each batch inside a transaction. If any row violates a constraint, roll back the transaction so no partial updates remain.

### Example C: Partial progress import

For a large resumable import, commit one chunk at a time and record the last completed source record. Make each chunk safe to retry, perhaps with a unique source key and merge policy.

## Exercises with answers

### 1. What does addBatch do?

**Answer:** It records the current parameter values as one command to be executed in the batch.

### 2. Does batching automatically make operations atomic?

**Answer:** No. Use a transaction when the group must commit or roll back together.

### 3. What is SUCCESS_NO_INFO?

**Answer:** The command succeeded, but the driver cannot report an exact affected-row count.

### 4. Why divide a very large import into chunks?

**Answer:** To bound memory and execution size, and to allow progress or recovery planning.

### 5. What should an application inspect after BatchUpdateException?

**Answer:** Update counts, chained exceptions, and transaction state.

### 6. When should a batch be rolled back?

**Answer:** When the operation's required atomic group has failed and partial results are not acceptable.

### 7. Are generated keys from batch inserts always portable?

**Answer:** No. Support and returned key ordering depend on driver behavior and should be verified.

## Coding challenge: Import products in one transaction

Write a method that inserts a list of products using PreparedStatement batching. If any batch fails, roll back all inserted rows. Restore the original auto-commit setting.

### Solution

~~~java
static void insertProducts(Connection connection, List<Product> products)
        throws SQLException {
    boolean oldAutoCommit = connection.getAutoCommit();
    connection.setAutoCommit(false);

    String sql =
        "INSERT INTO product (product_id, product_name, price) VALUES (?, ?, ?)";

    try (PreparedStatement statement = connection.prepareStatement(sql)) {
        for (Product product : products) {
            statement.setInt(1, product.id());
            statement.setString(2, product.name());
            statement.setBigDecimal(3, product.price());
            statement.addBatch();
        }

        statement.executeBatch();
        connection.commit();
    } catch (SQLException error) {
        connection.rollback();
        throw error;
    } finally {
        connection.setAutoCommit(oldAutoCommit);
    }
}
~~~

The method uses a batch for repeated inserts and a transaction for atomicity. A production implementation should confirm it owns the transaction and may split large lists into carefully managed chunks.

## Chapter recap

- Batches group repeated statement executions with different parameter values.
- Update counts and BatchUpdateException provide clues about success and failure.
- A transaction, not the batch itself, controls atomic commit or rollback.
- Chunk large imports and make retry behavior deliberate.
- Validate input before batching and keep database constraints as the final integrity check.
- Generated-key behavior for batches must be checked for the driver in use.
