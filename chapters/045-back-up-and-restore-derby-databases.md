# Chapter 045 - Back Up and Restore Derby Databases

## What you will learn

- Understand offline and online backups.
- Use Derby's online backup procedure.
- Restore a database copy safely.
- Verify backups instead of assuming they work.
- Plan backup frequency, retention, and recovery tests.

## 1. A backup is useful only if it can be restored

A backup is a copy of database files made in a consistent state. Recovery is the process of bringing that copy back into service. A successful copy command does not prove that the backup is complete or usable.

Keep backups in a separate protected location, ideally on storage independent from the database host. A disk failure, accidental deletion, or compromised host can affect both the database and a backup stored beside it.

## 2. Offline backup

An offline backup copies the database directory while Derby is shut down. Because no process is changing database files, the copy can be made with ordinary filesystem tools.

Never copy a live database directory directly as if it were an offline backup. Files can change during the copy, producing an inconsistent set.

## 3. Online backup procedure

For a database that is running, Derby provides SYSCS_UTIL.SYSCS_BACKUP_DATABASE:

~~~sql
CALL SYSCS_UTIL.SYSCS_BACKUP_DATABASE('D:/backups/library-2026-12-09');
~~~

Use an absolute destination path. Relative paths are interpreted using the Derby engine's working directory, which can be surprising.

The online backup procedure places the database in a safe state and copies the database directory. Writes may be blocked while the copy occurs, although reads can continue. In Network Server mode, the Derby server accesses the destination path.

## 4. Backup transaction behavior

Finish active application transactions before invoking the backup procedure. Derby backup operations can affect transaction and locking behavior. Check the procedure requirements for the installed Derby version and do not assume a surrounding application transaction can roll back the backup.

Use a dedicated administrative connection and appropriate privilege. Monitor the operation and record its completion time and destination.

## 5. What is included?

A database backup contains the database directory contents needed for the database copy, including data and transaction log files. Settings or files stored outside that directory, such as an external properties file, are not automatically included. Back up configuration and encryption keys separately under appropriate protection.

## 6. Restore a database copy

A basic restore process is:

1. Stop the application or server from accessing the target database.
2. Preserve the current database directory if investigation or rollback may be needed.
3. Copy the verified backup into the configured Derby home or database location.
4. Ensure directory names and permissions match the deployment configuration.
5. Start Derby and connect to the restored copy.
6. Run consistency checks and application-level verification.
7. Reopen traffic only after validation succeeds.

Do not copy backup files over a running database. Do not restore by renaming random files within the database directory.

## 7. Verify the backup copy

Restore backups into an isolated test location on a regular schedule. Check that:

- The database boots successfully.
- Core tables and indexes are accessible.
- Expected row counts and sample values match.
- Application queries work.
- Required configuration and routine classes are present.
- The restore process meets the recovery time target.

A backup that has never been restored is an untested assumption.

## 8. Retention and security

Set a retention policy that balances recovery needs and storage capacity. Keep multiple restore points if the application needs to recover from delayed discovery of data corruption.

Protect backups like production data. They may contain all records and credentials stored by the application. Restrict access, encrypt storage where required, and securely remove expired copies.

## 9. Roll-forward recovery

Derby has backup procedures that enable log archive mode for roll-forward recovery. This is more advanced than a simple snapshot restore and requires preserving and applying archived transaction logs correctly.

Use it only with a tested recovery plan. Do not delete logs that are required to roll a backup forward to a desired point.

## 10. Common backup mistakes

- Copying database files while Derby is actively writing without a supported backup process.
- Saving the only backup on the same disk as the database.
- Assuming external configuration files are included.
- Overwriting the only known-good backup before verifying a new one.
- Never testing restoration.
- Exposing exported or backup data in a public location.
- Forgetting server-side paths when using Network Server mode.

## Worked examples

### Example A: Weekly test restore

Create a new backup destination, copy it to an isolated test environment, start Derby from that copy, and run table and application checks. Record any missing configuration.

### Example B: Protect an existing database during a restore

Stop all clients, move the existing database directory to a dated recovery location, copy the chosen backup into the expected path, and verify before restoring normal traffic.

### Example C: Separate backup and configuration

The database backup and external configuration are separate artifacts. Record their versions and store both securely so the restored database uses compatible settings.

## Exercises with answers

### 1. Can you safely use an ordinary file copy on a live Derby database directory?

**Answer:** Not as an offline backup. Use a supported online backup procedure or shut Derby down before copying files.

### 2. Which procedure performs an online backup?

**Answer:** SYSCS_UTIL.SYSCS_BACKUP_DATABASE.

### 3. Where is a relative backup path resolved?

**Answer:** Relative to the working directory of the JVM running the database operation. Use an absolute path to avoid confusion.

### 4. Does a database backup automatically contain external configuration files?

**Answer:** No. Back up required configuration separately.

### 5. How do you know a backup is useful?

**Answer:** Restore it into an isolated location and verify the database and application work.

### 6. Why keep backups away from the database disk?

**Answer:** A disk failure or compromise could destroy both copies if they share the same storage.

### 7. What is roll-forward recovery?

**Answer:** Restoring a backup and applying archived transaction logs to recover later changes or a desired point.

## Coding challenge: Plan and verify a database backup

Write a short SQL command for an online backup to a dated directory. Then write a verification checklist for the restored copy. State where the command runs in Network Server mode.

### Solution

~~~sql
CALL SYSCS_UTIL.SYSCS_BACKUP_DATABASE('D:/backups/library-2026-12-09');
~~~

Verification checklist:

1. Restore to an isolated Derby home.
2. Start the database with the expected Derby version and configuration.
3. Query core tables and compare row counts.
4. Run database consistency checks on the restored copy.
5. Exercise representative application reads and writes in the test copy.
6. Verify routine classes, permissions, and external settings.
7. Record the restore duration and any missing steps.

With Network Server mode, the Derby server process accesses the backup destination directory, so the path and file permissions must be valid on the server host.

## Chapter recap

- Offline backups require Derby to be shut down; online backups use Derby's supported procedure.
- SYSCS_UTIL.SYSCS_BACKUP_DATABASE creates an online database backup.
- Use absolute paths and account for the database process's filesystem permissions.
- Back up external settings separately.
- Protect and retain backups according to recovery needs.
- Test restoration regularly and verify both database and application behavior.
