# Apache Derby Notes

A complete beginner-friendly course for learning Apache Derby, relational database fundamentals, SQL, JDBC, and database-backed Java projects.

The course contains **65 completed chapters**. Every chapter includes plain-language explanations, practical examples, exercises with answers, and a coding challenge with its solution. The examples are designed for learning in a disposable practice database.

## Project status

Apache Derby is a retired project. Treat it as a legacy database choice, confirm the exact Derby release and Java runtime compatibility, and assess maintenance and security requirements before using it in a new production system. These notes teach the technology and do not imply that a retired database is suitable for every new application.

## Who these notes are for

These notes are for learners who want to understand relational databases and use Derby from Java. Basic command-line use is helpful, but SQL and JDBC concepts are introduced step by step. The first chapters explain the foundations before moving into application code and operations.

## What you will learn

- Relational database concepts, Derby modes, setup, connections, schemas, and metadata.
- SQL types, tables, keys, constraints, inserts, queries, joins, grouping, views, and indexes.
- Transactions, isolation, concurrency, JDBC, prepared statements, result sets, and connection pools.
- Stored routines, triggers, data import and export, backups, security, configuration, and troubleshooting.
- Java application projects for a library catalog, student records, and inventory management.

## How to use this repository

1. Read the chapters in order or begin at the milestone closest to your experience.
2. Use a Java runtime compatible with the Derby release selected for the exercise.
3. Type and run examples in a disposable local database. Do not experiment on important data.
4. Attempt each exercise and coding challenge before reading its answer.
5. Test both successful operations and boundary cases, such as missing rows, duplicates, and failed transactions.
6. Check the example connection mode and release assumptions before adapting a command to another setup.

## Prerequisites

- A Java Development Kit compatible with the Derby release you choose.
- A terminal or Java IDE for compiling and running examples.
- A Derby distribution and JDBC driver matching the selected embedded or network mode.
- A disposable practice database and permission to create tables and run SQL.

The notes explain where embedded and network setups differ. Driver names, connection URLs, and supported features can depend on the Derby release and runtime, so record the versions used in your own project.

## Course chapters

### Foundations and setup
- [Chapter 001: Start Your Apache Derby Learning Path](chapters/001-start-your-apache-derby-learning-path.md)
- [Chapter 002: Understand Apache Derby And Its Use Cases](chapters/002-understand-apache-derby-and-its-use-cases.md)
- [Chapter 003: Learn Relational Database Foundations](chapters/003-learn-relational-database-foundations.md)
- [Chapter 004: Explore Derby Architecture And Run Modes](chapters/004-explore-derby-architecture-and-run-modes.md)
- [Chapter 005: Prepare Java And Your Development Environment](chapters/005-prepare-java-and-your-development-environment.md)
- [Chapter 006: Install And Verify Apache Derby](chapters/006-install-and-verify-apache-derby.md)
- [Chapter 007: Choose A Derby Distribution And Layout](chapters/007-choose-a-derby-distribution-and-layout.md)
- [Chapter 008: Configure Derby Environment Variables](chapters/008-configure-derby-environment-variables.md)

### Working with databases and schemas
- [Chapter 009: Use The Ij Interactive SQL Tool](chapters/009-use-the-ij-interactive-sql-tool.md)
- [Chapter 010: Create And Connect To An Embedded Database](chapters/010-create-and-connect-to-an-embedded-database.md)
- [Chapter 011: Start And Connect To The Network Server](chapters/011-start-and-connect-to-the-network-server.md)
- [Chapter 012: Understand Derby JDBC Drivers And Connection Urls](chapters/012-understand-derby-jdbc-drivers-and-connection-urls.md)
- [Chapter 013: Create Shut Down And Reopen Databases Safely](chapters/013-create-shut-down-and-reopen-databases-safely.md)
- [Chapter 014: Explore Databases Schemas And Catalogs](chapters/014-explore-databases-schemas-and-catalogs.md)

### Model data and define tables
- [Chapter 015: Choose SQL Data Types](chapters/015-choose-sql-data-types.md)
- [Chapter 016: Create Tables With Data Definition Language](chapters/016-create-tables-with-data-definition-language.md)
- [Chapter 017: Protect Data With Constraints](chapters/017-protect-data-with-constraints.md)
- [Chapter 018: Insert Rows And Generate Primary Keys](chapters/018-insert-rows-and-generate-primary-keys.md)

### Read and query data
- [Chapter 019: Read Data With Select](chapters/019-read-data-with-select.md)
- [Chapter 020: Filter Rows With Where Conditions](chapters/020-filter-rows-with-where-conditions.md)
- [Chapter 021: Sort And Limit Query Results](chapters/021-sort-and-limit-query-results.md)
- [Chapter 022: Use SQL Operators Expressions And NULL](chapters/022-use-sql-operators-expressions-and-null.md)
- [Chapter 023: Work With Built In SQL Functions](chapters/023-work-with-built-in-sql-functions.md)
- [Chapter 024: Summarize Data With Aggregate Functions](chapters/024-summarize-data-with-aggregate-functions.md)
- [Chapter 025: Combine Tables With Joins](chapters/025-combine-tables-with-joins.md)
- [Chapter 026: Use Subqueries And Common Query Patterns](chapters/026-use-subqueries-and-common-query-patterns.md)

### Views, indexes, and data types
- [Chapter 027: Create And Query Views](chapters/027-create-and-query-views.md)
- [Chapter 028: Improve Lookups With Indexes](chapters/028-improve-lookups-with-indexes.md)
- [Chapter 029: Update And Delete Rows Safely](chapters/029-update-and-delete-rows-safely.md)
- [Chapter 030: Work With Dates Times And Timestamps](chapters/030-work-with-dates-times-and-timestamps.md)
- [Chapter 031: Handle Text Collation And Character Encoding](chapters/031-handle-text-collation-and-character-encoding.md)

### Transactions and JDBC
- [Chapter 032: Manage Transactions With Commit And Rollback](chapters/032-manage-transactions-with-commit-and-rollback.md)
- [Chapter 033: Understand Isolation Locks And Concurrent Work](chapters/033-understand-isolation-locks-and-concurrent-work.md)
- [Chapter 034: Connect A Java Program With JDBC](chapters/034-connect-a-java-program-with-jdbc.md)
- [Chapter 035: Use Prepared Statements And Parameters](chapters/035-use-prepared-statements-and-parameters.md)
- [Chapter 036: Read Query Results With Resultset](chapters/036-read-query-results-with-resultset.md)
- [Chapter 037: Perform Batch Updates And Transactional Writes](chapters/037-perform-batch-updates-and-transactional-writes.md)
- [Chapter 038: Inspect Database Metadata With JDBC](chapters/038-inspect-database-metadata-with-jdbc.md)
- [Chapter 039: Handle SQL Exceptions And Resource Cleanup](chapters/039-handle-sql-exceptions-and-resource-cleanup.md)
- [Chapter 040: Use Connection Pools With Derby Applications](chapters/040-use-connection-pools-with-derby-applications.md)

### Routines, data movement, and backups
- [Chapter 041: Create And Call Stored Procedures](chapters/041-create-and-call-stored-procedures.md)
- [Chapter 042: Create And Call SQL Functions](chapters/042-create-and-call-sql-functions.md)
- [Chapter 043: Automate Changes With Triggers](chapters/043-automate-changes-with-triggers.md)
- [Chapter 044: Import And Export Data](chapters/044-import-and-export-data.md)
- [Chapter 045: Back Up And Restore Derby Databases](chapters/045-back-up-and-restore-derby-databases.md)

### Security and configuration
- [Chapter 046: Configure Authentication And Database Authorization](chapters/046-configure-authentication-and-database-authorization.md)
- [Chapter 047: Manage Users Roles And Privileges](chapters/047-manage-users-roles-and-privileges.md)
- [Chapter 048: Secure Network Server Connections](chapters/048-secure-network-server-connections.md)
- [Chapter 049: Use Tls For Client And Server Connections](chapters/049-use-tls-for-client-and-server-connections.md)
- [Chapter 050: Configure Derby Database Properties](chapters/050-configure-derby-database-properties.md)

### Operations, performance, and migration
- [Chapter 051: Read Logs And Diagnose Database Problems](chapters/051-read-logs-and-diagnose-database-problems.md)
- [Chapter 052: Measure And Improve Query Performance](chapters/052-measure-and-improve-query-performance.md)
- [Chapter 053: Plan Schema Changes And Migrations](chapters/053-plan-schema-changes-and-migrations.md)
- [Chapter 054: Move Data From Another Database To Derby](chapters/054-move-data-from-another-database-to-derby.md)

### Applications and guided projects
- [Chapter 055: Build A Java Command Line Database Application](chapters/055-build-a-java-command-line-database-application.md)
- [Chapter 056: Test Derby Database Code](chapters/056-test-derby-database-code.md)
- [Chapter 057: Package And Deploy A Derby Application](chapters/057-package-and-deploy-a-derby-application.md)
- [Chapter 058: Troubleshoot Common Derby Problems](chapters/058-troubleshoot-common-derby-problems.md)
- [Chapter 059: Follow Derby Development And Maintenance Practices](chapters/059-follow-derby-development-and-maintenance-practices.md)
- [Chapter 060: Project Build A Library Catalog](chapters/060-project-build-a-library-catalog.md)
- [Chapter 061: Project Build A Student Records Manager](chapters/061-project-build-a-student-records-manager.md)
- [Chapter 062: Project Build A JDBC Inventory Application](chapters/062-project-build-a-jdbc-inventory-application.md)

### Review and continued study
- [Chapter 063: Review With Exercises Quiz And Coding Challenges](chapters/063-review-with-exercises-quiz-and-coding-challenges.md)
- [Chapter 064: Use The Apache Derby Glossary](chapters/064-use-the-apache-derby-glossary.md)
- [Chapter 065: Follow The Syllabus And Study Plan](chapters/065-follow-the-syllabus-and-study-plan.md)

## Suggested milestones

- **Foundations and setup:** Chapters 001-014
- **Data modeling and SQL:** Chapters 015-031
- **Transactions and JDBC:** Chapters 032-040
- **Database routines and operations:** Chapters 041-045
- **Security and configuration:** Chapters 046-050
- **Operations, migration, and projects:** Chapters 051-062
- **Review and study plan:** Chapters 063-065

## Content format

Each chapter explains its topic in beginner-friendly language, demonstrates it with examples, and includes exercises with answers plus a solved coding challenge. Code samples are learning examples. Adapt them to your Derby release, runtime, application requirements, and security practices before using them elsewhere.

## License

This repository is distributed under the MIT License. See [LICENSE](LICENSE).

