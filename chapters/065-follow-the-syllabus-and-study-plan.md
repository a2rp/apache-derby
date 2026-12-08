# Chapter 065 - Follow the Apache Derby Syllabus and Study Plan

## How to use this plan

This syllabus turns the 65 chapters into a sequence of learning milestones. Follow them in order if Derby and relational databases are new to you. If you already know SQL or JDBC, review the early milestones and spend more time on transactions, security, deployment, testing, and the projects.

Before starting, choose the Derby release and Java runtime that match the application you plan to build. Check compatibility and maintenance status for that exact release, and use an isolated practice database. Do not put credentials or real personal data in sample exercises.

## Learning outcomes

By the end of the course, you should be able to:

- Explain what Derby is and choose embedded or network access for a suitable scenario.
- Install and configure a local learning environment.
- Create a database, schema, tables, keys, constraints, and indexes.
- Write SQL for filtering, sorting, grouping, joining, and changing data.
- Connect Java code using JDBC and manage statements, results, and transactions.
- Apply basic user, permission, connection, and data-handling safeguards.
- Diagnose common connection, schema, SQL, and performance problems.
- Build and test a small Derby application, plan a backup, and explain deployment constraints.

## Milestone 1: Get oriented

**Chapters 001-008**

Learn what Derby is, where embedded and network modes fit, how the database files relate to an application, which release and runtime you need, and how to start a clean practice database.

**Checkpoint:** Explain in your own words whether a desktop application with one local user should use embedded mode, and why several client applications may need a server process.

**Practice:** Write down your Java version, Derby release, connection mode, database path, and the command or code that confirms a connection works.

## Milestone 2: Manage a local database

**Chapters 009-014**

Create a database, connect and disconnect, shut it down cleanly when required, reopen it, and inspect schemas and catalog metadata.

**Checkpoint:** Create a practice database, create a schema, list its tables through SQL or metadata, then reconnect and verify that expected objects remain.

## Milestone 3: Model correct data

**Chapters 015-018**

Choose SQL types and define tables with primary keys, foreign keys, unique rules, check rules, identity values, and sensible insert behavior.

**Checkpoint:** Design a tiny course-registration schema with student, course, and enrollment tables. Explain why enrollment needs two foreign keys and why its pair of IDs can be a composite primary key.

## Milestone 4: Read data with SQL

**Chapters 019-026**

Practice selecting columns, filtering rows, sorting, limiting results, expressions, null handling, built-in functions, aggregates, grouping, joins, and subqueries.

**Checkpoint:** Write queries that list students in a course, count students per course including empty courses, and find courses with above-average enrollment.

## Milestone 5: Present and organize data

**Chapters 027-031**

Use views and indexes, change or remove rows safely, work with date and time types, and choose text types and comparisons carefully.

**Checkpoint:** Create a useful view for an application report. Identify a frequent search predicate, propose an index, and explain how you would compare query behavior before and after.

## Milestone 6: Protect data changes

**Chapters 032-033**

Group changes into transactions, choose commit or rollback, understand isolation, and recognize lock waits and concurrency risks.

**Checkpoint:** Implement a two-step operation where both changes succeed or neither remains. Force the second step to fail and verify that rollback undoes the first.

## Milestone 7: Use Derby from Java

**Chapters 034-040**

Open JDBC connections, bind prepared-statement values, read result sets, batch work, inspect metadata, handle SQL exceptions, and understand connection pools.

**Checkpoint:** Write a repository method that searches by a parameter, closes its statement and result set, returns an empty list for no matches, and leaves the caller-owned connection open.

## Milestone 8: Database-side routines and data movement

**Chapters 041-045**

Learn how procedures, functions, triggers, imports, exports, and backup or restore processes fit into a database application.

**Checkpoint:** Explain the difference between an application transaction and an import operation. Write a backup checklist and a restore-verification checklist for a disposable database.

## Milestone 9: Secure and configure

**Chapters 046-050**

Review authentication, authorization, roles, network access, encrypted transport, and database properties. Apply least privilege and keep secrets out of source code.

**Checkpoint:** Create a permission matrix for an application reader, writer, and administrator. Identify which account should run routine application queries and which should perform schema changes.

## Milestone 10: Operate and improve

**Chapters 051-054**

Read logs, troubleshoot common failures, measure performance, plan schema migrations, and move data from another database with checks for type and behavior differences.

**Checkpoint:** Given a slow query and a table-not-found error, describe what evidence to collect before changing indexes or database files.

## Milestone 11: Build complete applications

**Chapters 055-062**

Build a Java command-line application, test database code, package and deploy a Derby application, troubleshoot it, follow maintenance practices, and complete the library, student records, and inventory projects.

**Checkpoint:** Demonstrate one project end to end: create its schema, insert data, run a query, update data in a transaction, trigger a validation failure, and explain how to recover and test it.

## Milestone 12: Review and reference

**Chapters 063-065**

Use the review exercises, quiz, glossary, and this study plan to find gaps and choose what to revisit.

**Checkpoint:** Complete the quiz without looking at answers, explain each missed answer in your own words, and then repeat the relevant practical exercise.

## A four-week sample schedule

Adjust the pace to your available study time. A milestone can take more than one day. Understanding and testing matter more than finishing quickly.

### Week 1: Setup, modeling, and SQL foundations

- Days 1-2: Milestones 1-3. Set up the environment and design a small relational schema.
- Days 3-5: Milestone 4. Write filters, joins, and grouped queries against sample data.
- Days 6-7: Review errors, redo exercises without copying, and explain the schema aloud.

### Week 2: SQL depth, transactions, and JDBC

- Days 1-2: Milestones 5-6. Practice views, indexes, row changes, and rollback behavior.
- Days 3-5: Milestone 7. Build Java methods using prepared statements and resource-safe result processing.
- Days 6-7: Test missing IDs, duplicate data, empty query results, and database exceptions.

### Week 3: Routines, operations, and security

- Days 1-2: Milestone 8. Study routines, data movement, and restore procedures.
- Days 3-4: Milestone 9. Review permissions, configuration, and network protection.
- Days 5-7: Milestone 10. Diagnose sample failures, measure a query, and plan a migration.

### Week 4: Projects and final review

- Days 1-2: Build the library catalog project.
- Days 3-4: Build the student records project.
- Day 5: Build or extend the inventory project.
- Day 6: Run project tests and write down unresolved questions.
- Day 7: Complete the review, glossary exercises, and final checklist.

## Suggested project completion checklist

For each project, verify all of the following:

1. Schema creation succeeds on an empty practice database.
2. A second initialization does not silently corrupt or duplicate the schema.
3. Valid inserts work and generated identifiers are retrieved.
4. Duplicate and invalid values are rejected by constraints.
5. Search results use parameters and explicit ordering.
6. Updates check affected-row counts.
7. Multi-step changes commit or roll back together.
8. Connections, statements, and result sets have clear ownership and close correctly.
9. Empty tables and no-match queries show a useful application state.
10. A fresh database can be populated and checked using documented steps.
11. Backup and restore steps are rehearsed on a disposable copy.
12. Runtime and database release compatibility is recorded.

## Exercises with answers

### 1. Should a beginner skip SQL and start with Java code?

**Answer:** No. Learn the table rules and SQL behavior first. Java can call SQL, but it cannot make an unclear data model reliable.

### 2. Which milestones should you revisit if two related writes leave inconsistent data?

**Answer:** Milestone 6 for transaction and rollback behavior, then Milestone 7 for JDBC transaction handling. Also review the project method that owns the transaction.

### 3. Which milestone helps when a student appears twice in a course roster?

**Answer:** Milestone 3 for keys and constraints, and Milestone 4 for joins. A composite primary key on `(student_id, course_id)` can prevent duplicate enrollment rows.

### 4. What should you do when an exercise behaves differently on your installed Derby version?

**Answer:** Check the exact release, runtime compatibility, and supported behavior for that version. Record the difference and adjust the exercise to the installed target instead of assuming all versions behave identically.

### 5. How should you use the answer sections?

**Answer:** Attempt the task first, compare the result, and explain why the answer works. Then change the example and test a boundary or failure case.

### 6. What is a useful sign that you have learned a topic?

**Answer:** You can explain its purpose, write a small example without copying, predict a failure case, and verify the behavior against the database.

## Coding challenge: Build a study progress tracker

Write a Java method that receives a total chapter count and a set of completed chapter numbers. It should return the completion percentage from 0 to 100. Ignore numbers outside the valid range and count duplicate chapter entries only once.

### Solution

~~~java
static int completionPercent(int totalChapters, Set<Integer> completed) {
    if (totalChapters <= 0) {
        throw new IllegalArgumentException(
                "Total chapters must be greater than zero");
    }
    if (completed == null) {
        throw new IllegalArgumentException("Completed chapters are required");
    }

    Set<Integer> valid = new HashSet<>();
    for (Integer chapter : completed) {
        if (chapter != null && chapter >= 1 && chapter <= totalChapters) {
            valid.add(chapter);
        }
    }
    return (valid.size() * 100) / totalChapters;
}
~~~

Example: with 65 chapters and completed set `{1, 2, 2, 70}`, only chapters 1 and 2 count. The result is `3`, because integer division truncates `200 / 65` to 3 percent. If a display needs a decimal percentage, return a `double` and compute `valid.size() * 100.0 / totalChapters`.

## Final self-check

You are ready to move beyond the beginner path when you can explain each item without relying on memorized commands:

- Why tables need keys and constraints.
- How `NULL`, joins, grouping, and ordering affect query results.
- How prepared statements bind values and why identifiers need separate handling.
- How transaction boundaries protect related changes.
- How JDBC resource ownership works.
- How to choose between embedded and network access.
- How to diagnose a failure from its exact message and connection context.
- How to protect credentials, create a recoverable backup, and test a restore.
- How to check compatibility and maintenance status for the release in use.

## Chapter recap

- Study in milestones and build a working example at each checkpoint.
- Revisit weak topics through solved exercises and failure-case tests.
- Prefer explaining and verifying behavior over memorizing commands.
- Record the exact runtime, Derby release, connection mode, and setup steps for your project.
