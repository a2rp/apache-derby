# Chapter 053 - Plan Schema Changes and Migrations

## What you will learn

- Treat schema changes as versioned migrations.
- Track which migrations have run.
- Plan compatible changes for active applications.
- Back up and validate data before migration.
- Recover safely from a failed schema change.

## 1. What is a migration?

A migration is a controlled change to database structure or data. Examples include adding a column, creating an index, backfilling values, or removing an obsolete table.

A migration should be recorded, reviewed, tested, and applied in a known order. Avoid making manual production changes that are not represented in the repository.

## 2. Track schema version

Create a small table to record applied migration identifiers:

~~~sql
CREATE TABLE schema_version (
    version_id INT PRIMARY KEY,
    description VARCHAR(200) NOT NULL,
    applied_at TIMESTAMP NOT NULL
);
~~~

After a migration succeeds, insert its version record. A deployment process checks the current version and applies only migrations that have not run.

Do not mark a migration complete before its schema changes and data checks have succeeded.

## 3. Make migrations ordered and repeatable

Give each migration a unique sequence or version. Keep changes small enough to test and review. Do not assume that rerunning a statement is safe; many CREATE or ALTER statements fail if the object already exists.

A migration runner can record completion and stop on the first failure. If a migration partially applies, determine the database state before deciding whether to retry or repair.

## 4. Expand and contract for running applications

For a field rename or larger change, use several deployments:

1. Add the new nullable column or structure.
2. Deploy application code that can read both old and new forms and writes the new form.
3. Backfill existing rows in controlled batches.
4. Verify data consistency.
5. Deploy code that reads only the new form.
6. Remove the old structure in a later migration.

This allows old and new application versions to overlap during deployment.

## 5. Backfill carefully

A large UPDATE can hold locks and create substantial log activity. Backfill in bounded chunks when appropriate, track progress, and make the update safe to resume.

~~~sql
UPDATE customer
SET display_name = first_name
WHERE display_name IS NULL;
~~~

Before running a backfill, count and inspect rows that will change. Validate results afterward.

## 6. Constraints and existing data

A new NOT NULL, UNIQUE, CHECK, or foreign key constraint may fail if existing rows violate it. Query for violations and repair them before adding the constraint.

For a new required field, a common plan is add nullable, backfill, validate, then enforce NOT NULL.

## 7. Index and table changes

Creating or dropping indexes can affect query plans and write cost. Test query behavior after the migration. Renaming or dropping a column can break application queries, views, triggers, stored procedures, and external reporting jobs.

Search code and metadata for dependencies before removing an object.

## 8. Transaction and DDL behavior

Do not assume every DDL operation has the same rollback behavior as a row update. Derby DDL statements can affect transaction boundaries. Back up important data and test migration and recovery behavior with the exact Derby release.

For a migration that contains both DDL and DML, document which parts may commit independently and how to recover if a later step fails.

## 9. Backup and recovery plan

Before a high-impact migration:

- Create a database backup using a supported procedure.
- Verify the backup can be restored.
- Record the database version and application version.
- Test the migration on a copy with realistic data.
- Define whether to roll forward with a repair migration or restore the backup.
- Keep enough time to verify the result before accepting traffic.

A rollback migration is not always a true inverse. Data discarded by a change may not be recoverable from a reverse DDL statement.

## 10. Test a migration

Test:

- Fresh database creation from all migrations.
- Upgrade from the previous released schema.
- Existing data with edge cases and NULL values.
- Constraints, indexes, views, triggers, and procedures.
- Application compatibility during the transition.
- Runtime and lock duration.
- Backup restoration and repair steps.

## 11. Common migration mistakes

- Editing a production database manually without recording the change.
- Dropping an old column before every application version stops using it.
- Adding NOT NULL without backfilling existing rows.
- Assuming DDL can always be rolled back.
- Re-running a partially applied migration without inspecting state.
- Skipping restore tests.
- Combining unrelated changes into one hard-to-debug migration.

## Worked examples

### Example A: Add a required phone field

Add phone as nullable, deploy code that captures it, backfill or request values for existing rows, inspect for remaining NULL values, then enforce NOT NULL if the business rule requires it.

### Example B: Rename a product label

Add new_label, copy values from label, update code to write both temporarily, verify, switch reads to new_label, and later remove label after all application versions are compatible.

### Example C: Add a uniqueness rule

Query for duplicate values, resolve duplicates according to business rules, then add a UNIQUE constraint. Do not simply discard records to force migration success.

## Exercises with answers

### 1. What is a schema migration?

**Answer:** A versioned, controlled change to database structure or data.

### 2. Why keep a schema_version table?

**Answer:** It records which migrations have been applied so deployments can proceed in a known order.

### 3. What is the expand-and-contract approach?

**Answer:** Add compatible structure, deploy code that supports it, migrate data, switch usage, then remove the old structure later.

### 4. Why can adding NOT NULL fail on an existing table?

**Answer:** Existing rows may have no value for the new column.

### 5. Is a reverse DDL statement always a complete rollback?

**Answer:** No. Removed data or changed values may not be recoverable by reversing structure alone.

### 6. What should you do after a migration partially fails?

**Answer:** Inspect the actual database state and decide on a repair or recovery path before retrying.

### 7. Why test restoration before a high-impact migration?

**Answer:** A backup is useful only if it can be restored within the required time and verified.

## Coding challenge: Plan a safe email migration

A table has optional contact_name, and the application will begin requiring it. Plan a migration that adds required contact_email without breaking the currently deployed application.

### Solution

1. Add contact_email as nullable.
2. Deploy a version that writes contact_email when available and can read rows where it is still NULL.
3. Backfill addresses from a verified source or request users to provide them.
4. Report remaining NULL rows and validate email uniqueness if required.
5. Deploy a version that requires the value for new records.
6. Confirm all existing rows satisfy the business rule.
7. Add NOT NULL and any appropriate uniqueness constraint.
8. Remove fallback code only after all old application versions are retired.
9. Keep the migration record and verified backup.

## Chapter recap

- Represent schema changes as ordered migrations.
- Track applied versions and inspect state after failures.
- Use expand-and-contract to support application rollout.
- Backfill before enforcing constraints.
- Test dependencies, data, timing, and restore procedures.
- Never assume DDL rollback or reverse migrations will restore lost data.
