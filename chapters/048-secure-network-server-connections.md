# Chapter 048 - Secure Network Server Connections

## What you will learn

- Understand the Network Server connection path.
- Configure a server address and port deliberately.
- Require authentication and restrict network reachability.
- Protect server files and administrative operations.
- Diagnose connection failures without exposing credentials.

## 1. How a Network Client connects

In Network Client mode, the application connects to a separate Derby Network Server process. The server process opens the database and handles client requests.

~~~text
Java client -> network -> Derby Network Server -> database files
~~~

The default Network Server port is commonly 1527. Use the configured host and port in the client URL.

~~~text
jdbc:derby://localhost:1527/libraryDB
~~~

## 2. Bind to the intended interface

A server that listens only on a loopback interface accepts local machine connections. To allow remote connections, the server must be configured to listen on an appropriate network interface.

Do not bind to every interface by habit. Expose only the address required for the application, and use a firewall to restrict which hosts may connect.

For a local development server, keep it local:

~~~text
java -jar derbyrun.jar server start
~~~

For a remote deployment, use the server startup option supported by the installed Derby release to bind to a specific host. Confirm the address and exposure using operating-system network tools.

## 3. Require user authentication

Configure Derby authentication before allowing untrusted clients. A Network Server port being open does not establish user identity. Use a supported authentication provider and create separate application users.

A JDBC URL can carry user credentials, but do not place a password directly in source code or logs. Prefer a protected configuration source and ensure authentication is actually enabled.

## 4. Use TLS for network traffic

Authentication protects access, but credentials and database traffic can still be exposed if the network connection is unencrypted. Configure TLS for client-server communication when traffic can cross an untrusted network.

Use valid certificates, protect private keys, and verify hostname and certificate behavior in the client setup. TLS configuration is covered in the next chapter.

## 5. Limit network exposure

- Bind the server to the required interface only.
- Restrict the server port at the host firewall.
- Permit only application hosts and administrative hosts.
- Keep the server off public networks unless a secure architecture requires it.
- Avoid exposing development instances to the internet.
- Monitor connection attempts and server health.

A firewall does not replace authentication, authorization, or TLS.

## 6. Protect the server process and files

Run the server using a dedicated operating-system account with limited file permissions. That account should access the database directory and required logs, but not unrelated user files.

Do not run production database services as a broad administrator account. Restrict access to backup directories, configuration, logs, and Java routine classes.

## 7. Administrative operations

The client process should not control a shared server's lifecycle. Start and stop the Network Server with its service manager or an administrator command. Require appropriate credentials for protected administrative tasks.

Before shutdown, stop new requests and let active transactions finish. Confirm application pools reconnect correctly after planned restart.

## 8. Connection URL and credentials

A Network Client URL identifies host, port, and database:

~~~text
jdbc:derby://db-host.internal:1527/libraryDB
~~~

Credentials can be supplied using a DataSource or connection properties rather than embedded in application source. Never print a URL if it includes a password.

In a remote server setup, database paths are interpreted by the server process. The client does not directly select a local path on its own machine.

## 9. Common network errors

- Connection refused: server is stopped, wrong port, or no listener on the address.
- Timeout: firewall, routing, or server overload may block the request.
- Unknown host: DNS or host configuration is wrong.
- Authentication failure: credentials or provider configuration do not match.
- Database not found: the server's database home or URL name is incorrect.
- TLS failure: certificate, hostname, protocol, or trust configuration is wrong.

Collect sanitized client and server logs, SQLState, and connection context. Do not expose credentials in diagnostic output.

## 10. Production readiness checklist

Before accepting application traffic:

1. Confirm the intended server bind address.
2. Enable and test authentication.
3. Configure SQL authorization and least-privilege accounts.
4. Enable TLS for untrusted network paths.
5. Restrict port access with a firewall.
6. Run Derby as a dedicated operating-system user.
7. Verify backup and restore procedures.
8. Test shutdown and restart behavior.
9. Monitor connection count, errors, and storage.
10. Keep the server and Java runtime versions aligned.

## Worked examples

### Example A: Local-only development

Run the Network Server on the development machine's loopback interface and connect to localhost. Do not expose it to other devices unless needed for a controlled test.

### Example B: Private application network

Bind to the service's private interface, allow the application hosts through the firewall, require authentication, and enable TLS when the network is not fully trusted.

### Example C: Server process versus client process

The server reads database files and export paths. A remote client does not have access to the server's local filesystem merely because it can connect to the database.

## Exercises with answers

### 1. What process opens database files in Network Server mode?

**Answer:** The Derby Network Server process.

### 2. What is the commonly used default server port?

**Answer:** 1527, unless configured otherwise.

### 3. Should a server bind to every network interface by default?

**Answer:** No. Bind only to the required interface and limit access with a firewall.

### 4. Does authentication encrypt the network connection?

**Answer:** No. TLS is used to protect network traffic.

### 5. Where is a database path resolved for a remote client URL?

**Answer:** On the server side, because the server process opens the database files.

### 6. Should the application client stop a shared Network Server when it exits?

**Answer:** No. Server lifecycle belongs to service management or an administrator.

### 7. What should a production server use instead of a broad administrator account?

**Answer:** A dedicated operating-system account with only required file access.

## Coding challenge: Draw a secure deployment checklist

Write the minimal architecture for a remote Java application connecting to a Derby server. Identify the client, network protections, server process, database directory, and least-privilege account.

### Solution

- Java application uses the Derby Network Client driver and a DataSource.
- Client connects to the server's private hostname and configured port.
- Firewall permits only the application hosts.
- TLS protects traffic on untrusted network paths.
- Derby authentication verifies a dedicated application user.
- SQL authorization grants that user only required table and procedure access.
- Network Server runs under a restricted operating-system account.
- Database and backup directories have limited filesystem permissions.
- Administrative startup and shutdown are controlled by service management.
- Monitoring and tested backup restoration are part of operations.

## Chapter recap

- Network Server mode separates the client process from the database engine.
- Bind to a deliberate interface and restrict access to the port.
- Authentication verifies identity; SQL authorization limits operations.
- TLS protects traffic; firewalls limit network reachability.
- The server process owns database files and server-side file paths.
- Use restricted operating-system accounts and test recovery before production.
