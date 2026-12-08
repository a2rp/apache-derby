# Chapter 010: Create and Connect to an Embedded Database

## What you will learn

- Create or open a disk-backed Derby database in embedded mode.
- Understand how a relative database name determines its folder.
- Connect through JDBC and run a small SQL statement.
- Reopen a database to confirm that its data persists.
- Avoid confusing database creation with creating a table.

## Database versus table

A database is the larger container managed by Derby. It can contain schemas, tables, indexes, views, and other objects. A table is one object inside that database. Connecting to a database does not automatically create every table an application needs.

The following URL names an embedded database called `libraryDb`:

```text
jdbc:derby:libraryDb;create=true
```

The `jdbc:derby:` prefix selects Derby's embedded JDBC connection form. `create=true` asks Derby to create the database if it is missing. If the database already exists, Derby opens it. It does not erase existing tables or return the database to a blank state.

## The working directory controls a relative location

If the URL contains a relative name such as `libraryDb`, Derby normally locates the database relative to the Java process's current working directory.

```text
Current working directory: D:\practice\my-app
URL database name:         libraryDb
Likely database folder:    D:\practice\my-app\libraryDb
```

If you start the program from another directory, the same relative URL may point somewhere else. This is a common reason a learner thinks data disappeared. The program may have opened a different database directory.

In Java, you can inspect the working directory with:

```java
System.out.println(System.getProperty("user.dir"));
```

Choose a stable project folder for practice and run the program from that folder consistently.

## Example 1: Create a database from `ij`

Start `ij`, then run:

```sql
CONNECT 'jdbc:derby:libraryDb;create=true';
```

This opens or creates an embedded database at the location represented by `libraryDb`. Create a table in it:

```sql
CREATE TABLE books (
    book_id INTEGER PRIMARY KEY,
    title VARCHAR(100) NOT NULL
);

INSERT INTO books (book_id, title)
VALUES (1, 'First Steps with SQL');
```

The database directory stores the database state. The `books` table is an object inside that state.

## Example 2: Connect from Java

The application needs the compatible embedded Derby libraries on its Java class path. A small connection example is:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

public class EmbeddedConnectionExample {
    public static void main(String[] args) throws SQLException {
        String url = "jdbc:derby:libraryDb;create=true";

        try (Connection connection = DriverManager.getConnection(url);
             Statement statement = connection.createStatement()) {
            statement.executeUpdate(
                    "INSERT INTO books (book_id, title) "
                    + "VALUES (2, 'Java and Data')");
            System.out.println("Connected and inserted one row.");
        }
    }
}
```

This example assumes that the `books` table from the previous example already exists and that key `2` has not already been used. It uses try-with-resources so that the statement and connection close when the block finishes, including when an exception occurs.

If you run it repeatedly, the second run tries to reuse the same primary key and fails. That is useful feedback: the database persisted the earlier row. Later chapters show safer repeatable inserts and prepared statements.

## Example 3: Use an absolute location

An absolute database location can make an application's storage folder more predictable. A Windows URL could look like:

```java
String url = "jdbc:derby:C:/derby-data/libraryDb;create=true";
```

The parent folder should exist or be writable as required by the environment. Use a location the application is allowed to write to. Do not put a database inside a source-code folder that is shared publicly or automatically packaged into an application unless that is intentional.

## Example 4: Reopen the same database

After closing the application, run it again from the same working directory with the same database name:

```text
jdbc:derby:libraryDb;create=true
```

Then query the table:

```sql
SELECT book_id, title
FROM books
ORDER BY book_id;
```

Previously committed rows should still be present. If not, check the working directory, the exact URL, whether the transaction was committed, and whether the application used another database path.

## Creation and connection errors

- **The engine cannot create the database:** Check the parent directory and write permissions.
- **The wrong data appears:** Print `user.dir` and inspect the actual URL.
- **A table is missing:** The database may exist without that table, or the application may have connected to another database.
- **A primary key duplicate appears:** The earlier insert persisted. Use a new key or design the operation to check existing data.
- **A different program is using the database:** Ensure one embedded engine owns the database, or use the Network Server for separate clients.

## Key ideas

- `create=true` creates a missing database and opens an existing one.
- It does not recreate an existing database or clear its tables.
- A relative database name is resolved from the Java process's working directory.
- Database files preserve data between runs when the database is disk-backed.
- Close JDBC resources and make the storage location deliberate.

## Exercises with solutions

### Exercise 1

Does `jdbc:derby:readingDb;create=true` create a table named `readingDb`?

**Solution:** No. It opens or creates a database named `readingDb`. A separate `CREATE TABLE` statement creates a table inside that database.

### Exercise 2

The same program appears to show an empty database when launched from an IDE but shows data when launched from a terminal. What should you compare?

**Solution:** Compare each process's working directory and the exact connection URL. The relative database name may resolve to different folders.

### Exercise 3

What does `create=true` do when the named database already exists?

**Solution:** It opens the existing database. It does not erase existing data or rebuild every table.

### Exercise 4

Why does the Java example fail on a second run if the same `book_id` is inserted again?

**Solution:** The first insert persists, and `book_id` is the primary key. A second row cannot use the same key. Use another key or check whether the row exists before inserting.

### Exercise 5

Where should a real application store its embedded database?

**Solution:** In a deliberate writable application-data location appropriate to the operating system and deployment. Avoid relying on an accidental current directory or storing private user data in a publicly shared source folder.

## Coding challenge with solution

### Challenge: Create a first-run notes database

Write a Java program that connects to an embedded database named `notesDb` and prints the process working directory. It should create one table and insert one sample row on the first run. Explain why the same setup code cannot blindly create and insert the same records every time.

### One solved answer

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

public class NotesDatabaseStart {
    public static void main(String[] args) throws SQLException {
        System.out.println("Working directory: "
                + System.getProperty("user.dir"));

        String url = "jdbc:derby:notesDb;create=true";
        try (Connection connection = DriverManager.getConnection(url);
             Statement statement = connection.createStatement()) {
            statement.executeUpdate(
                    "CREATE TABLE notes ("
                    + "note_id INTEGER PRIMARY KEY, "
                    + "title VARCHAR(80) NOT NULL) ");
            statement.executeUpdate(
                    "INSERT INTO notes (note_id, title) "
                    + "VALUES (1, 'My first saved note')");
            System.out.println("Created the table and saved a note.");
        }
    }
}
```

This is a first-run demonstration. A second run will fail because the table already exists. A production-style application needs controlled schema initialization and repeatable data setup, which later lessons will build instead of hiding errors with broad exception handling.
