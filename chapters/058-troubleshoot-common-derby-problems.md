# Chapter 058 - Troubleshoot Common Derby Problems

## What you will learn

- Diagnose installation and driver issues.
- Resolve database path and connection problems.
- Fix schema, SQL, and constraint errors.
- Investigate locks, authentication, TLS, and backup failures.
- Follow a safe troubleshooting sequence.

## 1. Start with evidence

When a problem occurs, record the exact operation, timestamp, Derby and Java versions, connection mode, sanitized URL, SQLState, vendor code, and exception chain.

Avoid changing several settings at once. Reproduce the issue in a test copy when possible.

## 2. Driver not found

Symptoms include no suitable driver or a missing driver class.

Check:

1. Required Derby JARs are on the runtime classpath.
2. Client and embedded libraries match the connection mode.
3. Derby JAR versions are aligned.
4. The application launches with the expected build configuration.
5. JDBC driver discovery is available for the selected libraries.

## 3. Database not found or unexpectedly empty

Check the exact URL, database path, current schema, and process working directory. A relative embedded path may resolve differently when launched from a service, IDE, or command prompt.

Use an absolute configured path and confirm which folder the running process opens.

## 4. Network connection refused or timed out

Check that Network Server is running, listening on the intended interface and port, and reachable through routing and firewall rules. Confirm the server's working directory and database name.

Connection refused often means there is no listener. Timeout often means traffic is blocked or the server is unresponsive.

## 5. Table or column not found

Check:

- Current schema and object ownership.
- Identifier case, especially quoted mixed-case names.
- Whether the migration ran.
- Column spelling and aliases.
- Whether the query connects to the expected database.

Use schema-qualified names and JDBC metadata to inspect objects.

## 6. Constraint violation

Read the constraint name and inspect the row values. Common causes are duplicate keys, NULL in a required column, check range failure, or missing foreign-key parent.

Keep the integrity constraint and repair the input or application behavior. Do not remove constraints simply to bypass bad data.

## 7. Authentication and authorization failures

A failed login indicates authentication or credential configuration. A user who connects but cannot update a table has an authorization problem.

Test as the actual application user. Check role membership, direct grants, schema privileges, and whether the correct database owner is configured.

## 8. TLS handshake failure

Check server SSL mode, client URL SSL attribute, certificate trust, host name, expiry, protocol compatibility, and private key access. Do not disable certificate validation as a workaround.

Capture sanitized logs from both client and server.

## 9. Lock timeout or deadlock

Find long-running transactions and code paths holding connections while waiting on unrelated work. Shorten transaction duration, use consistent row update ordering, and retry only known transient failures with an idempotent transaction.

Check SQLState and affected-row counts. Do not retry a constraint violation as though it were a temporary lock.

## 10. Shutdown behavior

Embedded database shutdown may report a specific SQLException as its expected signal. Verify the SQLState. In Network Server mode, stop the server through its service lifecycle rather than from an ordinary client request.

Close pooled connections before shutting down an embedded engine.

## 11. Backup and restore problems

Use a supported backup method or shut down Derby before a filesystem copy. In Network Server mode, server-side paths refer to the server host. Restore into an isolated location first and verify the database before switching traffic.

## 12. Storage or file permission failures

Check disk capacity, directory ownership, operating-system permissions, and whether another process holds files. Do not delete database or log files to clear an error. Preserve evidence and recover through a tested backup procedure.

## Worked examples

### Example A: App shows no rows after restart

Verify the same database path is used, confirm the write was committed, and query the expected schema. A second relative database directory is a common cause.

### Example B: Login works but UPDATE fails

Authentication succeeded. Inspect SQL authorization grants for UPDATE on the target table and any required schema or role membership.

### Example C: Server accepts local but not remote connections

Check the bind address and firewall. A server listening only on loopback cannot accept remote clients.

## Exercises with answers

### 1. What information should be captured for a database error?

**Answer:** Timestamp, operation, version, connection mode, SQLState, vendor code, chained exceptions, and sanitized context.

### 2. What should you check when an embedded database appears empty?

**Answer:** The exact database path and working directory, as well as transaction commit and schema.

### 3. What is the difference between authentication and authorization failure?

**Answer:** Authentication prevents establishing identity; authorization denies an operation to an authenticated user.

### 4. Should a TLS validation error be fixed by disabling certificate checks?

**Answer:** No. Correct certificate trust, host name, expiry, or protocol configuration.

### 5. What can reduce deadlocks?

**Answer:** Short transactions, consistent lock order, selective queries, and prompt resource release.

### 6. Is copying live database files a safe backup?

**Answer:** Not as an ordinary offline copy. Use Derby's supported backup procedure or shut the engine down.

### 7. What should you do with suspected storage corruption?

**Answer:** Stop unsafe writes, preserve files and logs, and follow a tested restore or investigation procedure.

## Coding challenge: Troubleshooting decision tree

Write the first checks for these symptoms: driver not found, connection refused, table missing, and constraint violation.

### Solution

- Driver not found: inspect classpath, driver modules, and version alignment.
- Connection refused: verify server process, bind address, port, and firewall.
- Table missing: verify URL/path, schema, identifier case, and migration state.
- Constraint violation: inspect the failing rule and input values, then correct the data or business logic.

For each case, capture SQLState or startup diagnostics and change one cause at a time.

## Chapter recap

- Collect structured evidence before changing configuration.
- Trace path and schema problems to the actual database the process opened.
- Separate connection, authentication, authorization, SQL, constraint, lock, and storage failures.
- Preserve database files during storage incidents.
- Restore verified backups and test the fix before resuming normal operations.
