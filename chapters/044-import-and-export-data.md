# Chapter 044 - Import and Export Data

## What you will learn

- Move table data through delimited text files.
- Use Derby import and export procedures.
- Choose delimiters and character encoding.
- Validate files before and after moving data.
- Protect data and understand the transaction behavior of the procedures.

## 1. Plan a data transfer

Import and export move rows between a Derby table and a file. Before beginning, decide:

- Which table and columns are involved.
- Whether existing rows should be appended to or replaced.
- How values are separated and quoted.
- Which character encoding is used.
- How NULL values and empty strings are represented.
- Where the file will be read or written.

Create a backup before a replacement import or any large migration.

## 2. Export a table

Derby provides SYSCS_UTIL.SYSCS_EXPORT_TABLE to export table data to a delimited file.

~~~sql
CALL SYSCS_UTIL.SYSCS_EXPORT_TABLE(
    'APP',
    'MEMBER',
    'D:/data/member_export.del',
    ',',
    '"',
    'UTF-8'
);
~~~

The output file must not already exist. Choose a new path for each export or move the prior file aside. In Network Server mode, the path is on the server machine, because the server process reads or writes the file.

## 3. Export a query result

Derby also provides a query export procedure for exporting the results of a SELECT. Use it when only a filtered or selected subset is needed.

A query export is still a file operation performed by the Derby engine. Validate the SQL and destination path before running it.

## 4. Import a table

SYSCS_UTIL.SYSCS_IMPORT_TABLE imports file data into all table columns:

~~~sql
CALL SYSCS_UTIL.SYSCS_IMPORT_TABLE(
    'APP',
    'MEMBER',
    'D:/data/member_export.del',
    ',',
    '"',
    'UTF-8',
    0
);
~~~

The final argument controls replacement behavior. A value of 0 appends rows; a value of 1 replaces existing table data according to the procedure's behavior. Confirm the release-specific procedure signature and replacement semantics before use.

The input field order must match the table's columns for a full-table import. For a subset of columns, use the appropriate import-data procedure and specify target columns and source positions.

## 5. Delimited file basics

A comma-delimited record might look like:

~~~text
101,"Asha Rao","asha@example.test"
102,"Jin Park","jin@example.test"
~~~

The character delimiter allows a field to contain a delimiter as quoted text, according to the import/export format rules. Test fields that contain commas, quotes, line breaks, or non-ASCII characters.

Do not split a delimited file by commas using a simple string split in application code. Quoted fields can contain delimiters and require a proper parser.

## 6. Character encoding

Choose an explicit code set such as UTF-8 when importing or exporting. Ensure the file was created in the same encoding.

If encoding is mismatched, names may appear corrupted. Test a round trip containing accents and non-Latin text before transferring production data.

## 7. Transaction behavior

Derby's import and export procedures issue a COMMIT or ROLLBACK after they run: successful execution commits, and failure rolls back. Complete or roll back any prior transaction before calling them, because the procedure can affect the transaction boundary.

Do not assume you can combine an import procedure with unrelated updates and later roll back the whole sequence. Use a staging table and a deliberate validation workflow if the import must be reviewed before modifying production rows.

## 8. Validate the transfer

Before import:

- Check the file's row count and encoding.
- Confirm the target table and column order.
- Test with a small sample.
- Check duplicate keys and foreign-key parent rows.
- Confirm required columns have values.

After import:

- Compare expected and actual row counts.
- Query sample rows, including boundary and special-character values.
- Check constraints and aggregate totals.
- Review errors and logs.
- Keep the source file until the result is verified.

## 9. Large objects

Large text and binary values can require special import/export procedures or separate LOB files. Use the LOB-specific procedure appropriate to the table and Derby version. Verify that file references resolve on the machine running the Derby engine.

## 10. Security and file paths

Import and export procedures access files using the Derby process's permissions. In Network Server mode, the server accesses the file, not the remote client. Restrict directories and permissions so database users cannot read or overwrite unrelated files.

Never place database exports in a public web directory if they contain personal or confidential data. Delete temporary files securely according to your organization's retention policy.

## Worked examples

### Example A: Export before a migration

Export the source table to a new file, record the row count, and keep the file in a protected backup location. The export procedure will not overwrite an existing target file.

### Example B: Import a fresh table

Create the target table with the correct column types and constraints, then import a test file. If constraints reject rows, correct the source or stage the data for review rather than disabling constraints casually.

### Example C: Append new rows

Use append behavior only when the file contains records not already present. A repeated import may violate primary or unique keys or create duplicate business records.

## Exercises with answers

### 1. What does SYSCS_UTIL.SYSCS_EXPORT_TABLE do?

**Answer:** It exports all rows from a table to a delimited operating-system file.

### 2. Can the export procedure overwrite an existing output file?

**Answer:** No. Use a new destination file or move the old one first.

### 3. Which machine reads the file in Network Server mode?

**Answer:** The machine running the Derby server process.

### 4. Why should the file encoding be specified?

**Answer:** To preserve characters consistently and avoid relying on machine defaults.

### 5. What transaction behavior should you expect from import/export procedures?

**Answer:** Derby commits after success and rolls back after failure, so finish any prior transaction before invoking them.

### 6. Why validate after importing?

**Answer:** To confirm row counts, field values, encoding, constraints, and relationships match expectations.

### 7. Why is a simple comma split unsafe for delimited text?

**Answer:** Quoted fields can contain commas, quotes, and line breaks, which require a format-aware parser.

## Coding challenge: Export and verify a member table

Write SQL to export all APP.MEMBER rows as UTF-8 comma-delimited data with double-quoted character fields. Then provide verification queries to count and inspect the source rows before export.

### Solution

~~~sql
SELECT COUNT(*) AS member_count
FROM APP.MEMBER;

SELECT member_id, full_name, email
FROM APP.MEMBER
ORDER BY member_id
FETCH FIRST 10 ROWS ONLY;

CALL SYSCS_UTIL.SYSCS_EXPORT_TABLE(
    'APP',
    'MEMBER',
    'D:/data/member_export.del',
    ',',
    '"',
    'UTF-8'
);
~~~

Choose a new output path that does not exist. In Network Server mode, create the destination directory and grant appropriate access on the server machine. Compare the export row count with the source count and inspect special characters before using the file elsewhere.

## Chapter recap

- Derby import and export procedures move table or query data to files.
- Choose delimiters, quoting, encoding, and file paths deliberately.
- In Network Server mode, file operations happen on the server host.
- Import behavior must match the target column order and duplicate policy.
- Import/export procedures commit on success and roll back on failure.
- Verify counts, values, constraints, and permissions before relying on a transfer.
