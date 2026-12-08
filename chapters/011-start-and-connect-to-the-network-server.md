# Chapter 011: Start and Connect to the Network Server

## What you will learn

- Start the Derby Network Server from a local terminal.
- Keep the server and client in separate terminal sessions.
- Connect to the server with `ij` and a network JDBC URL.
- Recognize common server connection errors.
- Stop the server cleanly and keep practice access local.

## How the Network Server fits together

In this setup the server process runs Derby and owns access to its database files. A separate client uses the Derby Network Client driver and sends JDBC requests over a network connection.

```text
Terminal A: Derby Network Server -> database directory
                                      ^
                                      | local network connection
                                      v
Terminal B: ij or Java client -------+
```

The server and client can be on the same computer for practice. Keeping them in separate terminals makes it easy to see which process has which job.

## Start a local practice server

Open Terminal A, set `DERBY_HOME`, and start the server with the distribution runner. In PowerShell:

```powershell
$env:DERBY_HOME = 'C:\tools\db-derby-example-bin'
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" server start
```

Use your real distribution folder. Keep Terminal A open while testing. The current working directory of the server process affects where relative database names are found, so start it from a deliberate practice folder.

By default, the server commonly listens on port `1527` and accepts local loopback connections. A server's configured host and port can differ. This local default is for a learning exercise, not a recommendation to expose an unauthenticated server on a network.

## Check the server in another terminal

Open Terminal B. Use the same Derby distribution to ping the local server:

```powershell
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" server ping
```

If Terminal B does not have `DERBY_HOME` set, set it there too, or use the full runner path. A successful ping means a Derby server responded at the selected host and port. It does not prove that a particular database exists or that application permissions are configured correctly.

## Connect with `ij`

Start `ij` in Terminal B:

```powershell
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" ij
```

Connect to the local server:

```sql
CONNECT 'jdbc:derby://localhost:1527/classroomDb;create=true';
```

The `//localhost:1527` portion identifies the server address and port. `classroomDb` is the database name. `create=true` creates the database if it is missing, or opens it if it already exists.

Create a small table and query it:

```sql
CREATE TABLE rooms (
    room_id INTEGER PRIMARY KEY,
    room_name VARCHAR(60) NOT NULL
);

INSERT INTO rooms (room_id, room_name)
VALUES (1, 'North Lab');

SELECT room_name FROM rooms;
```

For a second run, the database and table already exist. Use another database name for a fresh experiment or intentionally prepare a repeatable setup script.

## Example 1: Run the client from another computer

When a client is on another computer, `localhost` means the client computer itself. It does not mean the server computer. The URL must use a host name or address reachable from the client, and the server must be configured to listen on the corresponding interface.

Remote connections require a deliberate security configuration, including authentication, authorization, and transport protection. Do not change the host binding to accept outside connections just to make a failed practice connection work. Keep early exercises on the local machine.

## Example 2: Use a Java network client

The client project needs the Derby network client driver libraries from the same compatible Derby distribution. A small connection shape looks like this:

```java
String url = "jdbc:derby://localhost:1527/classroomDb";
try (Connection connection = DriverManager.getConnection(url)) {
    System.out.println("Connected to the local Derby server.");
}
```

The complete Java program should import JDBC classes and handle `SQLException`. If the server has authentication enabled, the client must provide valid credentials using an appropriate JDBC method. Do not put a real password directly in source code.

## Stop the server

Close the `ij` connection first:

```sql
DISCONNECT;
exit;
```

Then stop the server from Terminal B:

```powershell
java -jar "$env:DERBY_HOME\lib\derbyrun.jar" server shutdown
```

Confirm the server stopped before starting another copy on the same port. Always stop a practice server cleanly. An abandoned server process can keep a port occupied and make the next start fail.

## Common connection problems

- **Connection refused:** The server may not be running, or the URL host and port do not match it.
- **Port already in use:** Another process may already be listening on that port. Stop the intended old server or configure a different practice port.
- **Database not found:** Check the server's working directory, database name, and `create=true` setting.
- **`localhost` used by a remote client:** Use the actual server host for a properly secured remote setup.
- **Driver class or library missing:** Make sure the client application has a compatible network client driver.
- **Authentication failed:** Provide configured credentials. Do not disable authentication to hide the error.
- **The server remains after a terminal closes:** Check running Java processes and stop the server using its shutdown command.

## Key ideas

- The Network Server process owns and manages database files.
- Start the server in one terminal and use a separate client terminal.
- A common local practice URL uses `jdbc:derby://localhost:1527/databaseName`.
- `localhost` always refers to the computer running the client.
- Keep learning setups local and stop the server cleanly.

## Exercises with solutions

### Exercise 1

What does the server process manage in Network Server mode?

**Solution:** The Derby engine runs in the server process and manages access to the database files. Clients communicate with that process through the network client driver.

### Exercise 2

What does `localhost` mean when it appears in a client URL?

**Solution:** It means the same computer on which that client process is running. A client on a different computer must use the server's reachable host name or address in a secured configuration.

### Exercise 3

The ping command succeeds, but a query says a table does not exist. What should you check?

**Solution:** Check that the client connected to the intended database name, that the table was created there, and that the server started from the expected working directory when a relative database path is used.

### Exercise 4

Why should you keep the first Network Server exercise bound to local connections?

**Solution:** A local practice server avoids exposing a database service to other machines. Remote exposure requires deliberate authentication, authorization, network, and encryption settings.

### Exercise 5

What is the purpose of the server shutdown command?

**Solution:** It asks the Network Server process to stop cleanly and release its resources and listening port.

## Coding challenge with solution

### Challenge: Connect to the local server and count rooms

Write a Java program that connects to `classroomDb` on local port `1527`, queries the number of rows in `rooms`, prints the count, and closes JDBC resources safely.

### One solved answer

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class RoomCountClient {
    public static void main(String[] args) throws SQLException {
        String url = "jdbc:derby://localhost:1527/classroomDb";

        try (Connection connection = DriverManager.getConnection(url);
             Statement statement = connection.createStatement();
             ResultSet result = statement.executeQuery(
                     "SELECT COUNT(*) FROM rooms")) {
            if (result.next()) {
                System.out.println("Room count: " + result.getInt(1));
            }
        }
    }
}
```

Run the server first, create the `rooms` table and its sample row through `ij`, then run this client with the compatible network client libraries on its class path. Try the client with the server stopped and observe the connection error. Restart the server and run it again.
