# Chapter 002: Understand Apache Derby and Its Use Cases

## What you will learn

- Describe Derby as a relational database engine written for Java applications.
- Explain what the embedded and Network Server modes do.
- Recognize situations where Derby can be useful and where another choice may fit better.
- Account for the project's retired status when planning real work.

## What is Apache Derby?

Apache Derby is a relational database system implemented in Java. It stores structured information in databases and tables, accepts SQL statements, and can be accessed from Java through JDBC. A Derby database can run inside the same Java Virtual Machine as an application, or a Derby server can accept connections from client programs.

Think of a database engine as a program that manages stored records. It checks SQL instructions, finds or changes data, applies constraints, and coordinates transactions. An application does not need to understand how every record is stored on disk. It asks the engine to perform a defined operation.

For example, a library application may ask:

```sql
SELECT title, author
FROM books
WHERE book_id = 12;
```

Derby evaluates the query and returns the matching values to the application. The application can then display them to a person.

## Derby has two common connection shapes

### Embedded mode

In embedded mode, the Java application and the Derby engine run in the same JVM. The application loads the embedded JDBC driver and uses a JDBC connection. The engine reads and writes the database files locally.

```text
One Java process
  Application code
  JDBC calls
  Derby engine
  Database files
```

This arrangement can be convenient for a single-user desktop tool, a local utility, or an application that needs its database to live beside the application. Embedded mode does not mean that a database is merely a Java object in memory. The database can be stored persistently on disk.

### Network Server mode

In Network Server mode, the Derby engine runs in a server process. A Java client connects to it over a network using a client JDBC driver.

```text
Java client process  -- JDBC connection over a network -->  Derby server process
```

This lets multiple client JVMs communicate with one database engine. The server process controls access to the database files. A client should connect through the server rather than trying to open those same files directly.

The two modes have different operational requirements. In embedded mode, the application process must load the embedded engine. In Network Server mode, the server must be started and kept available, and client applications must have the matching client driver.

## Example 1: A desktop reading tracker

Suppose one person uses a Java desktop program to record books they plan to read. The program and database can run together on the same computer. A typical interaction is:

1. The user opens the application.
2. The Java application opens an embedded Derby connection.
3. The user adds a book, so the application sends an `INSERT` statement.
4. The application closes the connection when it exits.

This use case is a good way to learn embedded database access. For a real deployment, the developer must also consider backups, database-file protection, upgrade behavior, and whether the database can be accessed safely by more than one process.

## Example 2: Several classroom workstations

Imagine several Java programs in a classroom need to use shared student records. Running one server process and connecting the workstations to it can be a better fit than each workstation independently opening the same database directory.

The key idea is ownership. One Derby engine owns and manages the database files. Clients send requests to that engine. Two independent embedded engines should not casually open the same database files at the same time.

## Example 3: A small automated test

A Java test can create a disposable database, insert a few rows, check the application's result, and then shut down the database. This keeps test data separate from a person's important data. A test can verify behavior such as:

```text
Given: a member with id 25 exists
When: the application searches for member 25
Then: it returns the expected member name
```

Testing with a database is useful because code can appear correct while using the wrong SQL, parameters, or transaction boundaries. The testing chapters build this pattern in more detail.

## When Derby may fit

Derby can be useful when:

- You are learning SQL, JDBC, transactions, and relational database behavior.
- You need to understand or maintain an existing Java application that uses Derby.
- A small Java program needs an embedded relational database and the project's constraints permit the chosen Derby release.
- You want a compact environment for a local exercise or a carefully controlled test.

These are examples of fit, not a guarantee that Derby is the right choice for every production system. Consider the application's support needs, the Java version, deployment model, concurrency expectations, backups, security, and operational ownership.

## Important project status

The Apache Derby project was retired on October 10, 2025. Project development and bug fixing have ended, and no further releases are planned. Existing distributions remain available on an as-is basis, but learners should not treat the project as an actively maintained database product.

This matters when choosing software for a new application. Learning Derby can still teach relational database concepts and help with existing systems. For a new production system, compare currently maintained products and check their support, compatibility, security updates, and operational requirements before making a choice.

The status also affects these notes: examples should be understood in the context of the specific Derby version and Java runtime in use. Older documentation and examples can use older Java versions, old driver-loading patterns, or behavior that differs from a later release. Do not assume that every code snippet for a past release applies to every current Java setup.

## Questions to ask before selecting a database

Use these questions to structure a decision:

1. Is the database for one local process, or do multiple client processes need access?
2. Which Java versions must the application support?
3. Which database versions and JDBC drivers work with those Java versions?
4. How will database files be backed up and restored?
5. Who will apply security fixes and maintain the database over time?
6. Does the application require features that the selected product actually supports?
7. What happens if the database or server becomes unavailable?

Write down answers rather than choosing based only on a short code example.

## Key ideas

- Derby is a Java relational database engine that applications can access using JDBC.
- Embedded mode places the engine in the application's JVM.
- Network Server mode lets client processes connect to an engine running in a server process.
- One engine should own and manage a database directory at a time.
- Derby can remain useful for learning and for existing applications.
- The project is retired, so support and maintenance must be considered carefully.

## Exercises with solutions

### Exercise 1

A single-user desktop program runs on one laptop. Which connection mode is a natural starting point for a learning example?

**Solution:** Embedded mode is a natural starting point because the application and Derby engine can run in the same JVM. Real deployment decisions still depend on file access, backups, Java compatibility, and maintenance needs.

### Exercise 2

Five separate Java clients need to use one database. Should all five directly open the same database directory in embedded mode?

**Solution:** No. A safer architecture is to run one Derby Network Server and have clients connect to it with the client driver. The server process owns access to the database files.

### Exercise 3

Does embedded mode mean all database data disappears when the Java program closes?

**Solution:** No. Embedded describes where the engine runs. A Derby database can be stored persistently on disk and reopened later. Temporary or in-memory database configurations are a different setup.

### Exercise 4

You are starting a brand-new production service and need long-term security updates. What does Derby's retired status mean for this decision?

**Solution:** Derby should not be assumed to receive future development or bug-fix releases. The team should evaluate maintained database options and their support policies. Derby may still be appropriate for learning or maintaining a system that already depends on it, but the choice requires explicit risk review.

## Coding challenge with solution

### Challenge: Choose a connection shape

For each application below, choose a reasonable Derby mode for a learning exercise and explain the main reason:

1. A personal desktop journal used by one person on one computer.
2. A shared classroom application with several independent Java clients.
3. A unit test that needs a fresh database for each test run.

### One solved answer

1. **Personal journal:** Embedded mode is a reasonable learning choice because the application can run with the engine in one JVM. Store the database safely and plan a backup process.
2. **Classroom clients:** Network Server mode is a reasonable learning choice because one server can own the database and accept client connections. Protect the server and network access.
3. **Automated test:** An embedded database is a straightforward learning choice for an isolated test process. Create test data before the assertion and cleanly shut down or discard the test database afterward.

For a new production deployment, these answers are not enough by themselves. Check product maintenance status, supported Java and driver versions, security, backups, and operational needs before deciding.
