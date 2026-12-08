# Chapter 034 - Connect a Java Program with JDBC

## What you will learn

- Understand the role of JDBC between Java and Derby.
- Choose embedded or Network Client access.
- Build a connection URL for each mode.
- Open and close a Connection safely.
- Configure Derby libraries and diagnose connection problems.

## 1. What JDBC does

JDBC is Java's standard API for communicating with relational databases. Your program uses interfaces such as Connection, PreparedStatement, and ResultSet. A Derby JDBC driver implements those interfaces and translates the program's requests into Derby operations.

~~~text
Java application -> JDBC API -> Derby driver -> Derby database
~~~

Keep database access in a small service or repository layer so the rest of the application does not need to construct SQL URLs everywhere.

## 2. Choose embedded or Network Client mode

Embedded mode loads the Derby engine into the Java process. It is a simple choice for a standalone application that owns the database lifecycle.

~~~text
jdbc:derby:appDB;create=true
~~~

Network Client mode connects to a running Derby Network Server:

~~~text
jdbc:derby://localhost:1527/appDB
~~~

The server process must be started separately. A client connects to the server host and port; it does not load the database engine into the client process.

## 3. Include the matching Derby libraries

The application must include Derby libraries that match the chosen mode and compatible Derby release.

Typical roles include:

- Embedded engine libraries for embedded use.
- Client driver libraries for a Network Client application.
- Network Server libraries on the server host.
- Shared and tools libraries for supporting classes and utilities.

Do not mix unrelated Derby release versions in one classpath. In a build tool, declare the needed dependencies in the project configuration and keep them aligned.

## 4. Open a connection

~~~java
String url = "jdbc:derby:appDB;create=true";

try (Connection connection = DriverManager.getConnection(url)) {
    System.out.println("Connected to Derby");
}
~~~

With JDBC 4 driver discovery, a driver implementation is normally registered automatically when its library is on the classpath. Older programs may explicitly load a driver class, but new code should not need to do so when driver discovery is configured correctly.

## 5. Connect to Network Server

~~~java
String url = "jdbc:derby://localhost:1527/appDB";
try (Connection connection = DriverManager.getConnection(url, "app_user", password)) {
    System.out.println(connection.getMetaData().getDatabaseProductName());
}
~~~

Avoid storing a real password in source code. Load credentials from a protected configuration mechanism and use an account with only the permissions the application needs.

The hostname localhost is appropriate only when the server runs on the same machine. For a remote host, use its configured name and ensure network access is secured.

## 6. Connection URL attributes

Derby connection URLs can include attributes such as create, user, password, and shutdown. Attributes are separated with semicolons.

~~~text
jdbc:derby:appDB;create=true
~~~

Use only attributes needed for the task. Database paths and URL values should be built carefully, especially when they contain spaces or special characters. Do not expose secrets through logs.

## 7. Use try-with-resources

A Connection holds database resources. Close it when the unit of work ends. Try-with-resources closes it even if an exception occurs.

~~~java
try (Connection connection = DriverManager.getConnection(url);
     PreparedStatement statement = connection.prepareStatement(
             "SELECT product_id, product_name FROM product");
     ResultSet rows = statement.executeQuery()) {
    while (rows.next()) {
        System.out.println(rows.getInt("product_id") + " "
                + rows.getString("product_name"));
    }
}
~~~

ResultSet closes before PreparedStatement, and the statement closes before Connection.

## 8. Embedded database paths

A relative embedded database path depends on the process working directory. Running the same program from different directories can create different database folders.

Choose a stable database directory through configuration and use it consistently. Keep database files outside locations that are automatically deleted during builds.

## 9. Common connection errors

- Driver not found: the required Derby library is missing from the classpath.
- Database not found: the path may be wrong or create=true was omitted.
- Unexpected empty database: a relative path may resolve to another working directory.
- Connection refused: Network Server may not be running or the host/port may be wrong.
- Authentication failed: credentials or authentication configuration may not match.
- Version conflict: multiple or mismatched Derby libraries may be present.

Read the complete SQLException, SQLState, and chained exceptions. Do not report only the first short message.

## 10. Choose a lifecycle owner

In embedded mode, the application usually owns database startup and shutdown. In Network Client mode, the server lifecycle belongs to a service or administrator. A client should close its Connection, not stop a shared server.

## Worked examples

### Example A: Create or open a local database

~~~java
try (Connection connection = DriverManager.getConnection(
        "jdbc:derby:libraryDB;create=true")) {
    // Run application database work.
}
~~~

### Example B: Connect to a local server

~~~java
try (Connection connection = DriverManager.getConnection(
        "jdbc:derby://localhost:1527/libraryDB")) {
    // Use the shared server database.
}
~~~

### Example C: Print product and driver information

~~~java
DatabaseMetaData metadata = connection.getMetaData();
System.out.println(metadata.getDatabaseProductName());
System.out.println(metadata.getDriverName());
System.out.println(metadata.getDriverVersion());
~~~

This can help diagnose which driver is actually running.

## Exercises with answers

### 1. What is JDBC?

**Answer:** Java's standard API for database access.

### 2. What is the main difference between embedded and Network Client mode?

**Answer:** Embedded loads Derby in the application process; Network Client connects to a separate Derby server.

### 3. What does create=true do?

**Answer:** It creates the named embedded database if absent, or connects to it if it already exists.

### 4. Why use try-with-resources for Connection?

**Answer:** It closes the connection automatically even if application code fails.

### 5. What is a likely cause of connection refused in Network Client mode?

**Answer:** The server is not running, or the host or port is incorrect.

### 6. Why avoid a relative database path in deployment?

**Answer:** The process working directory can vary, causing the application to open or create a different database location.

### 7. Should a Network Client close the shared server when its request ends?

**Answer:** No. It closes its own connection. The server lifecycle is managed separately.

## Coding challenge: Create a reusable connection method

Write a Java method that returns an embedded Derby connection using a database path from a configuration value. It should not hard-code a password, should allow the caller to close the connection, and should fail with a clear error if the path is missing.

### Solution

~~~java
static Connection openDatabase(String databasePath) throws SQLException {
    if (databasePath == null || databasePath.isBlank()) {
        throw new IllegalArgumentException("Database path is required");
    }

    String url = "jdbc:derby:" + databasePath + ";create=true";
    return DriverManager.getConnection(url);
}
~~~

The caller owns the returned Connection and must close it, preferably with try-with-resources. In deployed software, validate or normalize the configured path and avoid logging sensitive URL attributes.

## Chapter recap

- JDBC provides a standard Java API and Derby supplies the driver.
- Embedded mode and Network Client mode have different processes and URLs.
- Include matching Derby libraries and avoid mixing versions.
- Use try-with-resources to close JDBC objects.
- Choose a stable database path and protect credentials.
- Close a client connection without stopping a shared server.
