# Chapter 009: Use the ij Interactive SQL Tool

## What you will learn

- Start Derby's `ij` tool from the distribution runner.
- Connect to an embedded database using a JDBC URL.
- Enter SQL statements and understand the semicolon terminator.
- Run a saved SQL script and exit the tool.
- Distinguish a SQL client tool from a database engine or server.

## What is `ij`?

`ij` is a small interactive tool for sending SQL statements to a JDBC database connection. It is useful for learning and for trying a query before putting it into an application. It is a client tool. It does not replace Derby's database engine and it is not itself the Network Server.

You can start it through the distribution's runner. In PowerShell, if `DERBY_HOME` is set:

```powershell
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" ij
```

The tool opens a prompt that looks similar to:

```text
ij>
```

Commands entered at this prompt belong to `ij`. They are not PowerShell commands. To return to PowerShell, exit `ij` first.

## Connect to an embedded database

At the `ij>` prompt, connect with a Derby JDBC URL:

```sql
CONNECT 'jdbc:derby:practiceDb;create=true';
```

The URL names an embedded database called `practiceDb`. The `create=true` attribute asks Derby to create it if it does not exist. Derby may create a directory for the database relative to the process's working directory. Check where your terminal is before creating practice databases.

The command should return a connection message. If you connect to a different database name, you may create or open a different database directory.

## Run a few SQL statements

SQL statements are usually terminated by a semicolon. `ij` can accept a statement across several lines and execute it when it sees the terminator.

```sql
CREATE TABLE notes (
    note_id INTEGER PRIMARY KEY,
    title VARCHAR(80) NOT NULL
);

INSERT INTO notes (note_id, title)
VALUES (1, 'First Derby note');

SELECT note_id, title
FROM notes;
```

The `SELECT` displays the row just inserted. If you paste the statements into `ij`, enter each statement including its final semicolon.

## Example 1: Create a database and inspect a result

At the `ij>` prompt:

```sql
CONNECT 'jdbc:derby:bookDb;create=true';

CREATE TABLE books (
    book_id INTEGER PRIMARY KEY,
    title VARCHAR(100) NOT NULL
);

INSERT INTO books (book_id, title)
VALUES (7, 'A Small SQL Guide');

SELECT title
FROM books
WHERE book_id = 7;
```

The result contains `A Small SQL Guide`. If you run the `CREATE TABLE` statement a second time in the same database, Derby reports that the table already exists. This is expected because the first run changed persistent database state.

## Example 2: Use separate connections

You can connect to another embedded database during a session:

```sql
CONNECT 'jdbc:derby:practiceDb;create=true';
```

Connect to one database at a time in this simple workflow. Use a distinct database name for a separate experiment so that tables from one exercise do not interfere with another.

## Example 3: Run a saved SQL script

Create a text file named `setup.sql` with SQL statements:

```sql
CONNECT 'jdbc:derby:scriptDb;create=true';

CREATE TABLE colors (
    color_id INTEGER PRIMARY KEY,
    color_name VARCHAR(40) NOT NULL
);

INSERT INTO colors (color_id, color_name)
VALUES (1, 'Blue');

SELECT color_name FROM colors;
```

Run it from PowerShell with:

```powershell
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" ij setup.sql
```

The relative path `setup.sql` is resolved from the current working directory. If the file is elsewhere, provide its path and quote it when it contains spaces.

## Finish a session

Close the connection before leaving the tool:

```sql
DISCONNECT;
```

Then exit `ij`:

```text
exit;
```

Some versions also accept `quit;`. If a statement is incomplete, check that the statement has a semicolon and balanced quotes and parentheses. Do not close the terminal window as a substitute for understanding the open database connection.

## Read error messages carefully

If Derby reports a syntax error, check:

1. Is the SQL keyword spelled correctly?
2. Are text values inside single quotes?
3. Are commas between columns and values?
4. Is each statement terminated with a semicolon?
5. Did the table already exist from a previous run?
6. Are you connected to the database you intended?

An error often includes a SQL state or message that helps identify the operation that failed. Later chapters teach structured error handling in Java.

## Key ideas

- `ij` is a SQL client tool that opens a JDBC connection.
- Start it with `derbyrun.jar ij` when using the full distribution.
- Use a `CONNECT` command to choose the database.
- A semicolon ends an SQL statement in normal `ij` usage.
- Saved scripts make repeated learning exercises easier to run.
- Disconnect and exit intentionally, and keep experiments in separate databases.

## Exercises with solutions

### Exercise 1

What command starts `ij` using the runner when `DERBY_HOME` is set in PowerShell?

**Solution:** `java -jar "$env:DERBY_HOME\lib\derbyrun.jar" ij`.

### Exercise 2

What does `create=true` do in `jdbc:derby:practiceDb;create=true`?

**Solution:** It asks Derby to create `practiceDb` if it does not already exist. If that database already exists, the connection opens it instead of creating another empty database.

### Exercise 3

Why does a second run of `CREATE TABLE books` report an error?

**Solution:** The first run created the table in persistent database storage. The second run tries to create a table with the same name again. Use a new practice database, remove or rename the table through a deliberate schema change, or make the script's setup logic suitable for repeat runs.

### Exercise 4

How do you leave `ij` after closing the connection?

**Solution:** Run `DISCONNECT;`, then run `exit;` at the `ij` prompt.

## Coding challenge with solution

### Challenge: Create and query a tiny reading table

Write an `ij` script that connects to a new `readingPractice` database, creates a `reading_items` table with an integer key, title, and `finished` flag, inserts two rows, and displays the unfinished title.

### One solved answer

Save this as `reading-practice.sql`:

```sql
CONNECT 'jdbc:derby:readingPractice;create=true';

CREATE TABLE reading_items (
    item_id INTEGER PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    finished BOOLEAN NOT NULL
);

INSERT INTO reading_items (item_id, title, finished)
VALUES (1, 'SQL by Example', TRUE);

INSERT INTO reading_items (item_id, title, finished)
VALUES (2, 'Java Database Basics', FALSE);

SELECT title
FROM reading_items
WHERE finished = FALSE;

DISCONNECT;
```

Run it from its containing folder with `java -jar "$env:DERBY_HOME\lib\derbyrun.jar" ij reading-practice.sql`. The query returns `Java Database Basics`. The script creates a persistent database, so use a fresh database name if you need to replay the table-creation statement from the beginning.
