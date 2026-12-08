# Chapter 012: Understand Derby JDBC Drivers and Connection URLs

## What you will learn

- Explain the job of a JDBC driver and a database connection URL.
- Tell an embedded URL apart from a Network Server URL.
- Choose the general Derby libraries required by each run mode.
- Use JDBC 4 driver auto-loading and know when old code may load a driver explicitly.
- Pass connection properties without mixing them up with SQL.

## What does a JDBC driver do?

JDBC is Java's standard API for connecting to relational databases. A JDBC driver implements the connection behavior for a particular database system. Java application code calls common JDBC interfaces such as `Connection`, `Statement`, and `ResultSet`; the driver communicates with Derby.

```text
Java program -> JDBC API -> Derby JDBC driver -> Derby engine or server
```

The driver and the URL must match the chosen connection mode. A URL starting with `jdbc:derby:` describes embedded access. A URL starting with `jdbc:derby://` describes a connection through the Network Server.

## Embedded connection URL

The general form is:

```text
jdbc:derby:databaseName;attribute=value
```

For example:

```text
jdbc:derby:practiceDb;create=true
```

The driver and Derby engine run in the application's JVM. The application needs a compatible set of Derby engine libraries, usually including `derby.jar` and the shared module for the selected distribution. Tools and driver classes may require additional libraries.

## Network client connection URL

The general form is:

```text
jdbc:derby://host:port/databaseName;attribute=value
```

For local practice:

```text
jdbc:derby://localhost:1527/practiceDb
```

The Java client uses the Derby Network Client driver. The server process must already be running, and the client application must include a compatible network client library, such as `derbyclient.jar`, plus any shared classes required by that release.

The client does not need to open the server's database files directly. It sends requests to the Network Server.

## Common Derby library roles

| Library | General role |
| --- | --- |
| `derbyshared.jar` | Common classes used across Derby configurations in releases that package it separately |
| `derby.jar` | Embedded engine; also used by the server-side engine |
| `derbyclient.jar` | Network Client JDBC driver for client applications |
| `derbynet.jar` | Network Server components |
| `derbytools.jar` | Tools and some driver-related classes, depending on the distribution |
| `derbyrun.jar` | Executable convenience runner for tools and server commands |

This list is not a universal class path recipe. Derby packaging and module requirements vary by release. Use libraries from one compatible distribution and follow that release's packaging guidance. Do not solve a class-loading problem by copying random JARs from several versions into one folder.

## Driver auto-loading

With JDBC 4 or later and a compatible Derby distribution, the JDBC driver can usually be discovered automatically when the application calls `DriverManager.getConnection` and the required JARs are on the application's class path.

```java
Connection connection = DriverManager.getConnection(
        "jdbc:derby:practiceDb;create=true");
```

Older examples may explicitly load a class such as:

```java
Class.forName("org.apache.derby.jdbc.EmbeddedDriver");
```

For a network client, an older explicit class name can be:

```java
Class.forName("org.apache.derby.jdbc.ClientDriver");
```

Do not add explicit loading automatically to every new program. First ensure that the correct driver JAR is present and compatible. Driver auto-loading depends on the runtime and libraries actually used by the program.

## Connection URL attributes

Derby URL attributes follow the database name and are separated by semicolons:

```text
jdbc:derby:practiceDb;create=true;territory=en_US
```

Only use attributes supported by the Derby release and intended for the task. Common examples include:

- `create=true` requests creation if a database is missing.
- `shutdown=true` requests a shutdown and deliberately reports completion as an exception to the JDBC caller.
- `territory=...` can affect locale-related database behavior when creating a database.

Creation and shutdown deserve special handling, so later chapters explain their safe use. A URL does not mean every attribute belongs in every connection.

## Database paths inside URLs

The `databaseName` portion can be a simple database name or a path. Derby uses forward slashes in database paths inside connection URLs, including Windows examples:

```text
jdbc:derby:C:/derby-data/practiceDb;create=true
```

Do not put a URL scheme such as `file:` in front of the database path. A Windows drive colon is allowed after the drive letter, but arbitrary colons in database names are not. When possible, use a short relative name in a known system directory or a deliberately chosen absolute path.

## Example 1: Connect with an embedded URL

```java
String url = "jdbc:derby:localNotes;create=true";
try (Connection connection = DriverManager.getConnection(url)) {
    System.out.println("Embedded connection opened.");
}
```

The example assumes the embedded Derby libraries are available and authentication is not configured to require credentials. The database will be created if absent and opened if present.

## Example 2: Connect through the Network Server

```java
String url = "jdbc:derby://localhost:1527/classroomDb";
try (Connection connection = DriverManager.getConnection(url)) {
    System.out.println("Network connection opened.");
}
```

This version requires a running local server and the network client driver libraries on the client application's class path. If authentication is enabled, valid credentials must also be supplied.

## Example 3: Pass connection properties separately

When a server requires a user and password, one JDBC approach is to pass a `Properties` object:

```java
Properties properties = new Properties();
properties.setProperty("user", configuredUser);
properties.setProperty("password", configuredPassword);

Connection connection = DriverManager.getConnection(url, properties);
```

Here `configuredUser` and `configuredPassword` are variables supplied by an appropriate configuration mechanism. Do not commit real credentials to source control, and do not print them in logs. The authentication chapter discusses identity and authorization in more detail.

## Example 4: A quick mode check

Read the URL from left to right:

```text
jdbc:derby:myDb
```

There is no `//host:port` section, so this is the embedded form.

```text
jdbc:derby://localhost:1527/myDb
```

This includes a host and port, so it is the Network Client form. The punctuation is meaningful; use the exact form for the driver mode.

## Troubleshooting by layer

If `DriverManager` reports that no suitable driver exists, check the driver JAR and URL prefix first. If the driver loads but a connection is refused, check that the Network Server is running and that the host and port match. If the connection reaches the server but authentication fails, check configured credentials and server security settings.

Keep the problem layers separate:

```text
Missing suitable driver -> check client libraries and URL shape
Connection refused      -> check server, host, port, and network
Authentication failure  -> check configured identity and credentials
SQL error after connect -> check database objects and query
```

## Key ideas

- JDBC provides common Java interfaces; the driver implements Derby access.
- Embedded URLs start with `jdbc:derby:`.
- Network URLs start with `jdbc:derby://host:port/`.
- The driver, libraries, and URL must all fit the selected mode.
- JDBC 4 driver discovery usually avoids manual `Class.forName` calls.
- URL attributes use semicolons, and database paths in URLs use forward slashes.

## Exercises with solutions

### Exercise 1

Which URL indicates embedded mode: `jdbc:derby:booksDb` or `jdbc:derby://localhost:1527/booksDb`?

**Solution:** `jdbc:derby:booksDb` is the embedded form. The second URL includes a host and port and uses the Network Client form.

### Exercise 2

Which driver library does a separate Java client need to communicate with the Network Server?

**Solution:** It needs the compatible Derby Network Client library, commonly named `derbyclient.jar`, plus supporting libraries required by the chosen release.

### Exercise 3

Why might `DriverManager.getConnection` report that no suitable driver exists?

**Solution:** The required driver JAR may be missing from the application class path, the URL prefix may be wrong for the available driver, or the JAR version may not be compatible with the runtime.

### Exercise 4

How should a Windows absolute path be written in a Derby URL?

**Solution:** Use the drive letter followed by a forward-slash path, such as `jdbc:derby:C:/derby-data/myDb;create=true`.

### Exercise 5

Should a new program always call `Class.forName` before connecting?

**Solution:** No. With JDBC 4 or later and compatible Derby libraries, drivers are normally discovered automatically. An explicit load may be necessary for older setups or special cases, but it should not be copied without understanding why.

## Coding challenge with solution

### Challenge: Select a URL and open a JDBC connection

Write a Java method that accepts a boolean indicating whether the caller wants embedded mode or local Network Server mode. It should construct the correct URL for database `practiceDb` and return an open connection. Include creation only for the embedded learning database.

### One solved answer

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DerbyConnections {
    public static Connection open(boolean useNetwork)
            throws SQLException {
        String url;
        if (useNetwork) {
            url = "jdbc:derby://localhost:1527/practiceDb";
        } else {
            url = "jdbc:derby:practiceDb;create=true";
        }
        return DriverManager.getConnection(url);
    }
}
```

The caller is responsible for closing the returned connection with try-with-resources. The network branch assumes that a local server is running and that the database already exists. In a secured server, add credentials through configuration rather than hard-coding them.
