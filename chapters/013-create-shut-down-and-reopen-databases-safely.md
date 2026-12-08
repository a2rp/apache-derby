# Chapter 013 - Create, Shut Down, and Reopen Databases Safely

## What you will learn

- Create a Derby database with a JDBC URL or `ij`.
- Tell the difference between creating a database and connecting to an existing one.
- Close connections and shut down a database cleanly.
- Reopen the same database and confirm its data is still there.
- Understand why a shutdown may report an exception even when it worked.

## 1. A database is a persistent store

A database is more than a Java object or a terminal session. Derby stores its tables and rows in files so that they remain after your program exits. A connection is a temporary conversation with that database. Closing a connection ends that conversation; it does not normally erase the stored data.

Think of a database as a notebook kept on disk. A connection opens the notebook for work. Closing the connection puts it away. Creating a database makes a new notebook, while connecting to one that already exists opens the existing notebook.

## 2. Creating and connecting with `ij`

The `ij` tool accepts SQL and Derby connection URLs. A database path is relative to the directory from which `ij` starts unless you provide an absolute path.

```text
ij> connect 'jdbc:derby:schoolDB;create=true';
ij> create table learner (learner_id int primary key, name varchar(40));
ij> insert into learner values (1, 'Mina');
ij> commit;
ij> disconnect;
```

The `create=true` attribute asks Derby to create `schoolDB` if it does not exist. If it already exists, Derby connects to it. Use that option deliberately: a misspelled path can create a different, empty database instead of revealing the intended one.

You can check what you opened by querying known data:

```sql
SELECT learner_id, name FROM learner;
```

When finished, exit `ij` with `exit;`. Disconnecting closes the connection. To make the database perform a clean shutdown, use the database shutdown URL in a JDBC program, or use the appropriate tool command for the Derby distribution you installed.

## 3. Creating a database from Java

A JDBC connection can create the database on the first run. Later runs use the same URL and open the existing database.

```java
String url = "jdbc:derby:schoolDB;create=true";
try (Connection connection = DriverManager.getConnection(url)) {
    // Create tables or perform application work here.
}
```

The URL names a local embedded database. The `create=true` attribute does not mean "delete and recreate". It means "create only if absent, otherwise connect".

A common safe startup pattern is:

1. Open the connection.
2. Create the schema only when this is a first-time setup, or use a versioned migration.
3. Read and write application data.
4. Commit or roll back the transaction.
5. Close statements and connections.
6. Shut down the Derby engine when the application owns it and is exiting.

Do not blindly run `DROP TABLE` or recreate the database on every program launch. That would destroy stored work.

## 4. Close the connection before shutdown

Close statements and connections before shutting down an embedded Derby engine. Try-with-resources handles normal cleanup even if an exception occurs.

```java
try (Connection connection = DriverManager.getConnection("jdbc:derby:schoolDB")) {
    try (Statement statement = connection.createStatement()) {
        statement.executeUpdate(
            "INSERT INTO learner (learner_id, name) VALUES (2, 'Ravi')"
        );
    }
    connection.commit();
}
```

If you disable auto-commit, remember to commit successful work or roll it back after a failure. Closing a connection with an unfinished transaction does not replace an intentional commit decision.

## 5. Shut down an embedded database

For an embedded application, Derby is running inside the Java process. A database shutdown request is made by connecting with `shutdown=true` after ordinary work and connections have been closed.

```java
String shutdownUrl = "jdbc:derby:schoolDB;shutdown=true";
try {
    DriverManager.getConnection(shutdownUrl);
    System.out.println("Unexpected: Derby accepted the shutdown without its usual signal.");
} catch (SQLException expectedShutdownSignal) {
    System.out.println("Derby shut down. SQLState: "
            + expectedShutdownSignal.getSQLState());
}
```

Derby signals a successful embedded shutdown by throwing an `SQLException`. This is unusual but intentional. Do not treat every exception as success: check that the SQLState indicates the expected shutdown condition for your Derby version and setup. Other SQLStates can signal a real failure.

A system-wide shutdown uses a different URL form and stops the embedded engine, not just one named database. Use it only when the application is responsible for the entire engine and has finished with every database it uses.

## 6. Shut down a Network Server database

When a Network Server is running, client applications connect over the network and close their own client connections when done. The server process has its own lifecycle. Shut it down with the server control command for your installation after clients have finished.

A client should not attempt to stop a shared server just because one user's session ended. A server administrator or the application supervisor should coordinate server shutdown.

## 7. Reopen and verify persistence

After a clean shutdown, start a new process or open a new `ij` session and connect to the same database path without `create=true`:

```text
ij> connect 'jdbc:derby:schoolDB';
ij> select learner_id, name from learner order by learner_id;
```

Expected rows include both `Mina` and `Ravi`. If the table is missing or empty, check the current working directory, exact database path, and connection URL. A relative path can resolve differently when a command is launched from another directory.

A useful test is to insert a small row, commit it, close the connection, stop the process, reopen the database, and select the row again. This distinguishes persistent storage from data held only in memory.

## 8. In-memory databases

Some Derby configurations support in-memory databases. Their data lives only while the relevant engine and database are alive. When the database is shut down, the contents disappear. In-memory storage is useful for short-lived tests, but it is not a substitute for a persistent database when data must survive a restart.

## 9. Safe shutdown checklist

Before stopping an application or server:

1. Stop accepting new work.
2. Let current operations finish or cancel them safely.
3. Commit completed transactions and roll back failed ones.
4. Close result sets, statements, and connections.
5. Shut down the embedded database or server using the matching method.
6. Record unexpected errors and inspect their SQLState.
7. Reopen and verify important data when testing a deployment or backup procedure.

Avoid forcibly deleting database files while Derby is running. That can leave the database inconsistent or prevent it from reopening.

## 10. Worked examples

### Example A: First launch and second launch

On the first launch, `jdbc:derby:schoolDB;create=true` creates the database. The program creates its table and inserts initial rows. On the next launch, the same URL connects to the existing database. The program should check whether its schema already exists instead of trying to create the same table unconditionally.

### Example B: Prevent accidental database duplication

A developer runs the program from `D:\projects\app` once and `D:\projects\app\build` another time. A relative URL such as `jdbc:derby:schoolDB` can make two separate directories named `schoolDB`. Choose a stable working directory or a configured absolute database path.

### Example C: Shutdown exception

A program requests `jdbc:derby:schoolDB;shutdown=true`. The driver throws an exception carrying the expected shutdown SQLState. The program recognizes that one expected state and logs a normal shutdown. If it receives a different SQLState, it reports an error rather than hiding it.

### Example D: A pooled application

A web application returns a connection to its pool after each request. It must not shut down Derby after each request, because the pool and other requests still need the engine. Shutdown belongs to application lifecycle handling, after the pool has stopped and connections are no longer in use.

## Exercises with answers

### 1. What does `create=true` do when a database already exists?

**Answer:** It connects to the existing database. It does not erase or recreate it.

### 2. Does closing a normal connection delete its tables?

**Answer:** No. It releases the connection. Persistent database files and committed rows remain.

### 3. Why should a program close open connections before shutting down embedded Derby?

**Answer:** Active connections or operations may still be using the engine. Close work cleanly first so transactions and resources are handled before the engine stops.

### 4. Why can `shutdown=true` produce an exception on success?

**Answer:** Derby uses a particular SQL exception as its signal that embedded shutdown completed. The program should check the SQLState rather than accepting every exception.

### 5. What is a likely cause of seeing a new empty database after a restart?

**Answer:** The program may be using a different relative path or working directory, so it opened or created another database folder.

### 6. Should a single web request shut down a shared Derby server?

**Answer:** No. It should close its client connection. The server lifecycle is controlled centrally after all clients have finished.

### 7. When is an in-memory database a poor choice?

**Answer:** When application data must remain available after the process or database is shut down.

## Coding challenge: Create, verify, and shut down safely

Write a small Java program that creates or opens an embedded database called `practiceDB`, creates a table only if it is not already present, inserts a row, reads the rows, closes its connection, and then requests database shutdown. It should print the SQLState for the shutdown exception and should not mistake unrelated SQL errors for successful shutdown.

### Solution outline

A production-ready solution should use a schema migration or inspect metadata before creating a table. The following compact example demonstrates the flow. It catches the duplicate-table SQLState for the setup step and checks the documented shutdown state for the Derby version in use.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class SafeDerbyLifecycle {
    private static final String URL = "jdbc:derby:practiceDB;create=true";

    public static void main(String[] args) throws SQLException {
        try (Connection connection = DriverManager.getConnection(URL)) {
            try (Statement statement = connection.createStatement()) {
                try {
                    statement.executeUpdate(
                        "CREATE TABLE visit (visit_id INT PRIMARY KEY, note VARCHAR(80))"
                    );
                } catch (SQLException error) {
                    // Derby's table-already-exists SQLState is commonly X0Y32.
                    // Confirm the state for the Derby release used by the project.
                    if (!"X0Y32".equals(error.getSQLState())) {
                        throw error;
                    }
                }

                statement.executeUpdate(
                    "INSERT INTO visit (visit_id, note) VALUES (1, 'first run')"
                );
                connection.commit();

                try (ResultSet rows = statement.executeQuery(
                        "SELECT visit_id, note FROM visit ORDER BY visit_id")) {
                    while (rows.next()) {
                        System.out.println(rows.getInt("visit_id") + ": "
                                + rows.getString("note"));
                    }
                }
            }
        }

        try {
            DriverManager.getConnection("jdbc:derby:practiceDB;shutdown=true");
            throw new IllegalStateException("Expected Derby shutdown signal was not received");
        } catch (SQLException shutdownSignal) {
            System.out.println("Shutdown SQLState: " + shutdownSignal.getSQLState());
            // Replace this placeholder with the exact expected SQLState for the
            // Derby release being used; do not suppress other SQLExceptions.
        }
    }
}
```

For repeated runs, change the inserted key or use a generated key so the primary key does not collide. In a real application, do not leave the shutdown-state check as a placeholder: verify the release-specific SQLState and accept only that value as normal shutdown.

### Challenge review

- The connection and statement are closed using try-with-resources.
- Data is committed before the connection closes.
- A repeated table creation is handled only for the known duplicate-table state.
- The shutdown signal is separated from normal query failures.
- Repeated inserts need unique identifiers or an idempotent setup strategy.

## Chapter recap

- A connection is temporary; committed database contents are persistent.
- `create=true` creates a database only when it does not already exist.
- Relative database paths depend on the process working directory.
- Close application resources and finish transactions before shutdown.
- Embedded shutdown may report success through a specific SQL exception.
- Reopen the same path and query data to verify persistence.
- A client connection should not control a shared Network Server's lifecycle.
