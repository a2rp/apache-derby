# Chapter 004: Explore Derby Architecture and Run Modes

## What you will learn

- Identify the application, JDBC driver, Derby engine, and database files.
- Trace a request through embedded and Network Server modes.
- Select a connection shape for a small example.
- Explain why database files should have one engine owner at a time.

## The parts of a Derby application

A Java program does not normally read Derby's database files itself. It uses JDBC to send a request to a driver, and the driver communicates with the Derby engine.

```text
Java application
      |
      | JDBC calls
      v
JDBC driver
      |
      v
Derby engine
      |
      v
Database files
```

The driver is the Java component that implements the database connection behavior. The engine understands Derby's SQL and manages the database. The database files preserve information between program runs when the database is disk-backed.

The main difference between Derby's common run modes is where the engine runs and how the application reaches it.

## Embedded mode: application and engine share a process

In embedded mode, the application and engine run in the same Java Virtual Machine. The embedded JDBC driver calls the engine directly inside that JVM.

```text
JVM A
  Java application
      |
      | embedded JDBC driver
      v
  Derby engine
      |
      v
  ./libraryDb database directory
```

For a learning example, an embedded connection URL can look like this:

```java
String url = "jdbc:derby:libraryDb;create=true";
Connection connection = DriverManager.getConnection(url);
```

`libraryDb` is the database name or location chosen for this example. `create=true` asks Derby to create the database when it does not already exist. Whether the exact driver and Java runtime combination works depends on the Derby distribution in use, so choose compatible libraries as described in the setup chapters.

Embedded mode is often convenient for a small local program. The application process starts the engine when it opens a connection. When the process shuts down, the engine is no longer running in that JVM. The stored database can be opened again later by a compatible Derby process.

## Network Server mode: clients call a separate server

In Network Server mode, the engine runs in a server process. A client application uses the network client driver to send JDBC requests to the server.

```text
JVM A: Java client  -- client JDBC driver -- network -->  JVM B: Derby Network Server
                                                             |
                                                             v
                                                        Database files
```

A client connection URL may look like:

```java
String url = "jdbc:derby://localhost:1527/libraryDb;create=true";
Connection connection = DriverManager.getConnection(url);
```

The `localhost` host name means the server is on the same computer as the client. Port `1527` is the common default for the Derby Network Server, though a server can be configured to use a different port. In a real network, the host, port, credentials, TLS settings, and firewall policy must match the server configuration.

The server owns the database access. Several client JVMs can communicate with that engine. A client normally does not need direct filesystem access to the database directory.

## Compare the modes

| Question | Embedded mode | Network Server mode |
| --- | --- | --- |
| Where does the engine run? | In the application's JVM | In a separate server process or JVM |
| How does the application reach it? | Direct embedded driver calls | Client driver over a network connection |
| Is a separate server process required? | No | Yes |
| Can separate client processes share access through one engine? | Not by independently opening the directory | Yes, through the server |
| What must be available to the application? | Compatible embedded Derby libraries | Compatible network client library and reachable server |

The table describes the general arrangement. Different releases and configuration choices can affect particular capabilities. Verify the exact Derby release, Java runtime, driver, and settings used by an application.

## Example 1: One local desktop tool

A personal desktop tool stores its own settings and reading list. It is launched as one Java program and normally used by one person at a time. Embedded mode can keep the first learning example simple:

```text
Open application
  -> application opens embedded JDBC connection
  -> application reads or changes rows
  -> application closes its connection
  -> application shuts down cleanly
```

The application should still protect the database directory. A user should not copy a changing database as if it were a static text file. Backup and shutdown practices are covered later.

## Example 2: Shared data for multiple clients

A small office has separate desktop clients that need to read and update shared records. Each client is a separate process. A Network Server can own the database and accept client connections:

```text
Client 1 --\
Client 2 ----> Derby Network Server ---> shared database directory
Client 3 --/
```

The server must be available before clients can connect. The team also needs a plan for authentication, network exposure, upgrades, backups, and restart behavior.

## Example 3: Why not share a folder directly?

Imagine two separate Java processes both trying to start an embedded engine over the same database directory. This is not the same as two clients asking a single server to manage the database. Database files contain internal state and locks. Letting independent engines compete for the same files can produce connection failures or risk data integrity.

Use one embedded engine for one owning JVM, or use one server engine and connect clients to it. Do not use a shared network folder as a replacement for the Network Server.

## Connection lifecycle

A typical program follows this sequence:

1. Select compatible Derby libraries for the chosen mode.
2. Build the correct JDBC connection URL.
3. Open a `Connection` through JDBC.
4. Create a statement or prepared statement.
5. Run a query or update and process the result.
6. Close the result, statement, and connection even if an error occurs.
7. Shut down the engine or server according to the mode and application lifecycle.

The Java `try`-with-resources feature is a good way to close JDBC resources reliably. A later chapter builds a complete program using it.

## Common misunderstandings

- **"Embedded means temporary."** Embedded says where the engine runs. A disk-backed database can persist after the application closes.
- **"Network mode means the client opens database files."** The server manages the files. The client sends requests through its driver.
- **"A database directory is a normal shared folder."** It contains managed data files and should not be opened by competing engines.
- **"The default port is guaranteed."** A server may be configured differently. Use the actual server settings.
- **"A successful local example proves production security."** Localhost practice does not configure remote access, user permissions, encryption, or backups.

## Key ideas

- The application uses JDBC. A driver connects it to a Derby engine.
- Embedded mode places the engine in the same JVM as the application.
- Network Server mode places the engine in a server process and connects clients over a network.
- One engine should manage a database directory at a time.
- Mode selection affects libraries, URLs, startup, shutdown, and security planning.

## Exercises with solutions

### Exercise 1

In embedded mode, do the application and Derby engine run in separate JVMs?

**Solution:** No. They run in the same JVM. The embedded JDBC driver calls the engine directly within that process.

### Exercise 2

A client uses `jdbc:derby://localhost:1527/libraryDb`. What does `localhost` indicate?

**Solution:** It indicates that the client expects the server on the same computer. The port still has to match the server's configured listening port.

### Exercise 3

Three independent Java programs need concurrent access to one database. What architecture should you investigate?

**Solution:** Investigate one Derby Network Server process with all three clients connecting through the network client driver. Validate that its features, maintenance status, security, and runtime compatibility meet the application's needs.

### Exercise 4

Does `create=true` mean the connection always creates a new empty database?

**Solution:** No. It requests creation when the named database does not already exist. If it exists, the connection opens the existing database.

### Exercise 5

Why is it unsafe to let two independent embedded processes use the same database directory at once?

**Solution:** Each embedded process would start its own engine against the same managed files. The database is designed to be owned by one engine at a time. Use a Network Server for clients that need to share access.

## Coding challenge with solution

### Challenge: Map an architecture

Write two small Java snippets that each declare a connection URL: one for an embedded database named `practiceDb`, and one for a Network Server on `localhost` port `1527` using the same database name. Then state which process owns the database files in each design.

### One solved answer

```java
String embeddedUrl = "jdbc:derby:practiceDb;create=true";
String networkUrl = "jdbc:derby://localhost:1527/practiceDb;create=true";
```

In the embedded design, the application JVM loads the engine and owns access to the database files. In the network design, the Derby server process owns file access, and the client connects through the network driver. The URLs are examples. The project version and configured server must match the application setup.
