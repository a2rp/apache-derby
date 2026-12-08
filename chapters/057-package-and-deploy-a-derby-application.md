# Chapter 057 - Package and Deploy a Derby Application

## What you will learn

- Package a Java application with the Derby libraries it needs.
- Separate embedded and Network Client deployment.
- Configure database paths and credentials outside source code.
- Prepare a release and verify it in a clean environment.
- Understand the current maintenance status of Derby.

## 1. Choose the deployment mode

Embedded deployment includes the Derby engine in the application process. It fits a standalone app that owns its database lifecycle.

Network Client deployment separates the application from the Derby Network Server. It requires a server process, client driver, network configuration, authentication, authorization, and TLS as appropriate.

Choose the mode before packaging because the required libraries and operational responsibilities differ.

## 2. Include matching Derby libraries

Include the Derby modules required for the selected mode. Typical components include:

- Shared library classes.
- Embedded engine for embedded mode.
- Client driver for a Network Client application.
- Network Server module on the server host.
- Tools module if the application invokes Derby utilities.

Keep Derby components on the same release line. Avoid bundling several different Derby versions in the same runtime classpath.

In a managed Java build, declare dependencies explicitly and lock or otherwise record resolved versions. In a manually assembled package, include only the required JAR files.

## 3. Select a compatible Java runtime

The Derby release and Java runtime must be compatible. The last Derby release family, 10.17.1.0, supports Java 21 and higher. The 10.16.1.1 release supports Java 17 and higher. Check the selected binaries and runtime together before deployment.

Apache Derby was retired to read-only status on 2025-10-10. Development and bug fixing have ended, and no further releases are planned. Treat Derby as a fixed-version dependency and assess maintenance and security requirements before choosing it for a new production system.

## 4. Package application configuration

Keep environment-specific values outside the application JAR:

- Database path or server address.
- Port and database name.
- Authentication credentials.
- TLS trust configuration.
- Logging and backup directories.

Do not package production passwords in source code or public configuration files. Restrict permissions on the deployed configuration.

## 5. Embedded deployment

An embedded application needs its engine libraries and a stable writable database directory.

~~~java
String databasePath = config.getDatabasePath();
String url = "jdbc:derby:" + databasePath + ";create=true";

try (Connection connection = DriverManager.getConnection(url)) {
    // Application work.
}
~~~

The operating-system account running the application must have access to the database directory. Back up the database using a supported Derby process, not by copying live files.

The application should coordinate engine shutdown after its connections and pool are closed.

## 6. Network Client deployment

The application package includes the client driver. The server host runs the Network Server and owns the database files.

~~~text
jdbc:derby://db-host.internal:1527/libraryDB
~~~

Use protected authentication settings, least-privilege accounts, and TLS when required. Open only necessary firewall paths.

Do not include Network Server libraries in the client unless the client also hosts the server intentionally.

## 7. Prepare a release artifact

A release package should include:

- Application binaries.
- Required Derby libraries.
- Runtime configuration template without secrets.
- Schema migration files.
- Startup and shutdown procedures.
- Backup and restore instructions.
- Version and compatibility information.
- License and notices required by bundled components.

Record the exact Java and Derby versions used to test the package.

## 8. Deploy and initialize

At first start, initialize the schema with a migration rather than dropping and recreating tables. At later starts, verify the schema version and apply pending migrations in order.

Run the application under a dedicated operating-system account. Confirm that files are created in the configured database directory, not an accidental working directory.

## 9. Test a clean installation

Install the package in a clean environment with no developer classpath or local Derby configuration. Verify:

- Driver loading and connection.
- Database creation or server connection.
- Schema migration.
- Authentication and privileges.
- Read and write operations.
- Restart persistence.
- Backup and restore.
- Log locations and permissions.
- Shutdown behavior.

## 10. Upgrade and rollback

Because Derby is no longer maintained, version changes may not be available. Keep the deployed version explicit and tested. Do not assume an upgrade path exists for a future Java runtime or platform.

For application releases, make database migrations backward-compatible when possible. Define a recovery plan before deploying changes that alter stored data.

## Worked examples

### Example A: Standalone desktop app

Package the application and embedded Derby modules, configure a per-user data directory, and run migrations on startup. The desktop app owns its database lifecycle.

### Example B: Internal service

Package the client driver with the service. Configure the Network Server separately with authentication and TLS. Give the service account only the privileges needed for its queries.

### Example C: Clean-room release test

Start a fresh virtual machine or container, install only the declared Java runtime and package, create a test database, perform sample operations, restart, and verify data persistence.

## Exercises with answers

### 1. What changes between embedded and Network Client packaging?

**Answer:** Embedded includes the engine in the application process. Network Client includes the client driver, while the server runs separately with its own engine libraries.

### 2. Why keep database paths in configuration?

**Answer:** It avoids dependence on the process working directory and allows environment-specific locations.

### 3. Which Derby release line supports Java 21 and higher?

**Answer:** Derby 10.17.1.0.

### 4. What is Apache Derby's maintenance status?

**Answer:** It was retired to read-only status on 2025-10-10; development and bug fixes ended and no further releases are planned.

### 5. Why test a package in a clean environment?

**Answer:** A developer machine may supply undeclared libraries or configuration that production does not have.

### 6. Should production credentials be included in the application JAR?

**Answer:** No. Supply them through protected environment configuration or a secret-management mechanism.

### 7. What should a deployment include besides code?

**Answer:** Required libraries, migrations, configuration guidance, version information, and operational backup and recovery procedures.

## Coding challenge: Design a deployment manifest

Write a short manifest for a standalone embedded Derby app. Include Java version, Derby modules, database directory, configuration, migrations, backup plan, and release verification.

### Solution

~~~text
Application mode: Embedded
Java runtime: Java 21
Derby release: 10.17.1.0
Libraries: application JAR, derbyshared, derby engine, required tools module
Database path: configured writable application data directory
Configuration: external file with no committed secrets
Schema: ordered migrations with recorded version
Backup: supported online or offline procedure, stored separately
Restore check: tested on an isolated copy before release
Verification: clean install, create/open database, CRUD test, restart persistence,
              authentication review, logs, and graceful shutdown
~~~

The manifest records fixed dependencies and verifies runtime behavior. Since Derby is retired, review whether its maintenance status fits the application's risk and support requirements before adopting it for a new deployment.

## Chapter recap

- Package libraries for the selected embedded or Network Client mode.
- Keep versions aligned and record the tested Java runtime.
- Keep database paths and secrets in protected configuration.
- Test a clean installation, migrations, restart, backup, and restore.
- Apache Derby is retired, so new development and bug-fix releases are not expected.
