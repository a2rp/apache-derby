# Chapter 054 - Move Data from Another Database to Derby

## What you will learn

- Plan a migration from a source database to Derby.
- Map source data types to Derby types.
- Extract, transform, and load data safely.
- Preserve relationships and generated keys.
- Validate migrated rows and handle failures.

## 1. Plan before moving data

A database migration is more than copying table rows. It includes schema, data, constraints, indexes, views, routines, permissions, and application behavior.

Inventory the source:

- Tables and row counts.
- Primary and foreign keys.
- Data types, precision, and NULL rules.
- Indexes and constraints.
- Views, triggers, and procedures.
- Encodings, collations, and time-zone assumptions.
- Application queries and transaction expectations.

## 2. Design the Derby schema

Do not copy source DDL blindly. Map each column to a Derby type and confirm ranges, lengths, decimal precision, time semantics, and NULL behavior.

Examples:

- Source integer identifiers may map to INT or BIGINT.
- Exact monetary values should map to DECIMAL with suitable precision and scale.
- Variable text should map to VARCHAR with an appropriate maximum.
- Calendar dates should map to DATE.
- Time instants require an explicit time-zone policy.
- Large text or binary data may need CLOB or BLOB.

Document any transformation such as trimming text or normalizing codes.

## 3. Choose a migration method

For a small or medium transfer, a Java program can connect to both databases through JDBC, read rows from the source, transform them, and insert them into Derby.

For file-based transfer, export data from the source into a delimited format and use Derby's import tools or procedures. This requires careful handling of quoting, encoding, column order, NULLs, and file locations.

For large production data, use a staged and restartable migration plan rather than a one-off script with no progress tracking.

## 4. Extract with stable ordering

When using JDBC to copy records, read them in a deterministic order such as the primary key. A stable order helps resume and compare progress.

~~~sql
SELECT customer_id, customer_name, created_at
FROM source_customer
ORDER BY customer_id;
~~~

If the source is changing during extraction, define a snapshot or cutoff strategy. Otherwise, rows added during the migration may be missed or copied twice.

## 5. Transform carefully

Transform values according to documented business rules:

- Convert empty strings and NULL only when the meaning is understood.
- Preserve leading zeroes in identifiers by using text.
- Normalize date and timestamp representations with an explicit zone.
- Handle precision loss before loading decimal values.
- Resolve duplicates before applying unique constraints.
- Convert reserved words or unsupported object names.
- Review characters that differ under Derby collation.

Log transformation failures with a source key, not with sensitive row contents.

## 6. Load in dependency order

Load parent tables before child tables when foreign keys require it. Create the schema and constraints before or after loading based on validation and performance needs, but do not leave integrity unverified.

A typical order is:

1. Reference and lookup tables.
2. Main parent entities.
3. Child and junction tables.
4. Large objects and optional detail records.
5. Indexes and remaining constraints if the migration plan delays them.
6. Views, routines, and application metadata.

## 7. Preserve or remap keys

If the application depends on existing IDs, preserve them only when the target type and identity rules permit it. If Derby generates new keys, maintain a source-to-target key map and transform foreign keys accordingly.

Do not assume identity sequences automatically advance to the correct next value after importing explicit IDs. Verify the identity behavior and adjust it using the supported Derby method for the release.

## 8. Use transactions and batches

Batch repeated inserts with PreparedStatement. Choose transaction boundaries based on recovery needs and memory/log capacity.

For moderate imports, a transaction per chunk can make progress restartable. Record completed chunks and make retry behavior idempotent, such as by checking source IDs or using unique constraints.

Derby import/export procedures have their own commit behavior, so do not combine them with unrelated work under an assumption of one rollback boundary.

## 9. Validate counts and relationships

Compare source and destination counts for every table. Validate:

- Primary key uniqueness.
- Foreign key consistency.
- Required fields and NULL counts.
- Decimal totals and numeric ranges.
- Date/time boundaries.
- Representative text with accents and non-Latin characters.
- Aggregate business totals.
- Application-level reports and critical queries.

Counts alone are insufficient: two tables can have equal counts while values differ.

## 10. Cutover plan

A controlled cutover can:

1. Run an initial bulk copy.
2. Capture changes made since the copy began.
3. Pause writes briefly or use a defined change-replay process.
4. Apply final changes.
5. Run validation checks.
6. Switch the application to Derby.
7. Monitor errors and performance.
8. Keep the source available for rollback according to the cutover plan.

Avoid allowing both databases to accept independent writes after cutover unless a synchronization design exists.

## 11. Recovery and security

Keep a verified backup of both source and target. Protect export files because they may contain all application data. Remove temporary files according to the retention policy after the migration is accepted.

## Worked examples

### Example A: Migrate customer and order tables

Load customers first, then orders that reference customer IDs. Validate unmatched order customer IDs before enabling or relying on the foreign key.

### Example B: Convert approximate prices to exact decimals

Inspect source values for rounding. Decide the currency scale and rounding rule, convert to DECIMAL, and compare totals before and after transformation.

### Example C: Restart a batch migration

Record the last fully committed source key. On restart, continue after that key and use target uniqueness rules to detect accidental duplicates.

## Exercises with answers

### 1. Why not copy source DDL without review?

**Answer:** Data types, constraints, routines, collation, and SQL behavior may differ between database products.

### 2. Why load parent tables before child tables?

**Answer:** Child foreign keys require the referenced parent rows to exist.

### 3. Why is deterministic ordering useful for extraction?

**Answer:** It supports reproducible validation and resumable progress.

### 4. What should happen to foreign keys when IDs are remapped?

**Answer:** Each child relationship must use the corresponding new target key from the source-to-target mapping.

### 5. Are equal row counts enough to prove a migration is correct?

**Answer:** No. Validate key relationships, values, aggregate totals, and representative application queries too.

### 6. Why define a time-zone policy?

**Answer:** A timestamp without a clear zone interpretation can shift or be misread during conversion.

### 7. Why should export files be protected?

**Answer:** They can contain a full copy of sensitive application data.

## Coding challenge: Design a resumable customer migration

Write a migration outline that copies customers in batches, maps source IDs to Derby IDs, inserts customers before orders, records progress, and validates counts before cutover.

### Solution

1. Create the Derby schema and a migration progress table.
2. Read customers from the source ordered by source customer ID.
3. Convert types and validate each customer.
4. Insert a batch into Derby and commit the batch.
5. Store source ID to target ID mappings.
6. Record the last committed source ID.
7. Load orders using the mapping so foreign keys reference target customer IDs.
8. Resume from the last committed key after a failure.
9. Compare per-table counts and required aggregates.
10. Check for missing parent mappings and rejected rows.
11. Run application smoke tests and switch traffic only after checks pass.
12. Keep source backups and export files protected until the migration is approved.

## Chapter recap

- Migrations require schema and behavior planning, not just row copying.
- Map types, identifiers, NULL values, collation, and time semantics deliberately.
- Load tables in dependency order and preserve relationships.
- Batch data with restartable transaction boundaries.
- Validate counts, values, totals, keys, and application queries.
- Protect export files and use a controlled cutover plan.
