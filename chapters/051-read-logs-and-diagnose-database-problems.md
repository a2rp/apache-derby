# Chapter 051 - Read Logs and Diagnose Database Problems

## What you will learn

- Locate Derby diagnostic output and application logs.
- Read SQLException details and SQLState values.
- Separate connection, SQL, constraint, lock, and storage errors.
- Add context without logging secrets.
- Build a repeatable troubleshooting workflow.

## 1. Why logs matter

An error message shown to a user is often short. Logs provide the details needed to diagnose the failure, such as the operation, SQLState, server time, and related exceptions.

Keep application logs and Derby engine logs available to the operators responsible for the service. Protect them because they can contain database names, query details, or personal information.

## 2. Derby's diagnostic log

Derby commonly writes diagnostic messages to derby.log in the system's working directory. The server's working directory may differ from the client's. Check the process configuration and properties that control Derby error output.

When running Network Server, inspect the server's log, not only the remote application's log. Server-side startup, shutdown, and storage problems appear there.

## 3. Log SQL exception details

~~~java
static void logSQLException(SQLException error) {
    for (SQLException current = error;
         current != null;
         current = current.getNextException()) {
        System.err.println("SQLState=" + current.getSQLState()
                + ", vendorCode=" + current.getErrorCode()
                + ", message=" + current.getMessage());
    }
}
~~~

Preserve chained exceptions. A wrapper exception may contain a useful low-level error in its next-exception chain.

## 4. Include useful application context

Log a request or operation ID, affected entity key when safe, operation name, and whether the transaction rolled back. Avoid logging passwords, full connection URLs with credentials, sensitive row contents, or untrusted input without sanitization.

Use structured logs when available so operators can filter by timestamp, SQLState, request ID, and service.

## 5. Identify common error categories

- Connection failure: driver missing, invalid URL, server stopped, or network blocked.
- Syntax or object error: malformed SQL, wrong schema, or table not found.
- Constraint failure: duplicate key, missing required value, or invalid relationship.
- Authorization failure: user is valid but lacks permission.
- Lock or transaction failure: timeout, deadlock, or rollback.
- Storage failure: disk full, permission issue, or damaged files.
- Shutdown signal: an expected exception may indicate a requested embedded shutdown.

Distinguish expected control-flow exceptions from actual failures using SQLState and context.

## 6. Use SQLState and vendor code

SQLState is a standardized category in a five-character form. Vendor codes and details are Derby-specific. Do not parse the message string as the only signal because wording can change.

For a known expected condition, handle only its documented SQLState and rethrow unexpected errors.

## 7. Troubleshoot a connection failure

1. Confirm the correct Derby driver is on the classpath.
2. Check the JDBC URL and database path.
3. Confirm the server is running if using Network Client.
4. Check host, port, routing, and firewall.
5. Verify authentication and TLS settings.
6. Read both client and server logs.
7. Confirm library versions are compatible.

Do not expose credentials while capturing diagnostic details.

## 8. Troubleshoot a slow query

Confirm the query, parameters, row count, and execution plan. Check indexes, locks, and system load. Compare performance on realistic data and avoid changing several tuning properties at once.

Use a controlled test to tell whether time is spent waiting for a lock, scanning rows, transferring a large result, or processing it in application code.

## 9. Preserve evidence for storage issues

When Derby reports storage or I/O errors, stop unsafe writes and preserve logs and a backup copy before attempting repair. Do not delete log or database files to silence an error.

Follow a tested restore procedure and verify the restored copy. If corruption is suspected, keep the original files unchanged for investigation.

## 10. A practical incident checklist

- Record timestamp, service version, Derby version, and operation ID.
- Capture full exception chain, SQLState, and vendor codes.
- Check Derby engine and server logs.
- Note recent deployments, schema changes, or property changes.
- Identify affected transaction and whether it committed.
- Preserve database and log files for storage failures.
- Recover from a verified backup if required.
- Add a regression test or monitoring alert after resolution.

## Worked examples

### Example A: Table not found

Check the schema-qualified table name, current schema, identifier case, and deployment migration status. Query metadata to confirm whether the table exists.

### Example B: Lock timeout

Find long-running transactions and application paths that hold connections too long. Reduce transaction duration and retry only if the whole operation is safe.

### Example C: Connection refused

Check the Network Server process and its bind address, then verify that firewall rules allow the application host to reach the configured port.

### Example D: Database shutdown exception

If an embedded shutdown was deliberately requested, inspect SQLState to identify the expected shutdown result. Do not suppress unrelated SQLExceptions.

## Exercises with answers

### 1. What is useful beyond SQLException.getMessage?

**Answer:** SQLState, vendor error code, chained exceptions, and sanitized application context.

### 2. Where should you look for Network Server startup errors?

**Answer:** In the server process logs, including Derby's diagnostic output.

### 3. Should an operator delete Derby log files to fix a storage error?

**Answer:** No. Preserve evidence and follow a verified recovery process.

### 4. Why avoid message parsing as the only error handler?

**Answer:** Message wording can vary by driver and release; SQLState and error codes are more structured.

### 5. What should be logged without exposing sensitive values?

**Answer:** Operation name, request ID, timestamp, SQLState, vendor code, and sanitized error detail.

### 6. What should happen after a suspected database corruption?

**Answer:** Stop unsafe writes, preserve files and logs, and restore from a verified backup or follow a tested recovery procedure.

### 7. How do you investigate a slow query?

**Answer:** Inspect query plan, data volume, indexes, lock waits, server load, and application processing time.

## Coding challenge: Build a sanitized JDBC error logger

Write a Java method that logs each SQLException in a chain with SQLState, vendor code, and a request ID. It must not log the SQL password or connection URL.

### Solution

~~~java
static void logDatabaseError(String requestId, SQLException error) {
    for (SQLException current = error;
         current != null;
         current = current.getNextException()) {
        System.err.println("requestId=" + requestId
                + " sqlState=" + current.getSQLState()
                + " vendorCode=" + current.getErrorCode()
                + " message=" + current.getMessage());
    }
}
~~~

Pass only a generated request ID and the exception. Do not include connection credentials or raw user-submitted values in the log call. For production, use a structured logging framework and sanitize any messages that may contain sensitive data.

## Chapter recap

- Read both application and Derby engine logs.
- Record SQLState, vendor code, and chained exceptions.
- Add useful operation context while keeping credentials and sensitive records out of logs.
- Diagnose by category: connection, SQL, constraints, permissions, locks, or storage.
- Preserve files and logs during suspected corruption.
- Recover from a verified backup and test the fix.
