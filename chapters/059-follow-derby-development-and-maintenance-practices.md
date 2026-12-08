# Chapter 059 - Follow Derby Development and Maintenance Practices

## What you will learn

- Keep database and application changes reviewable.
- Maintain schema migrations, backups, tests, and operational notes.
- Separate maintenance, runtime, and administrative access.
- Plan for Derby's read-only retired status.
- Make a responsible support decision for existing and new systems.

## 1. Keep changes traceable

Store schema migrations, application queries, and configuration templates in version control. Each change should explain what changed, how to test it, and how to recover if deployment fails.

Do not commit production database files, passwords, private keys, or sensitive exports.

## 2. Keep versions explicit

Record the Derby release, Java runtime, JDBC mode, and library modules used by each application. Keep matching Derby modules aligned and test the exact version set in a clean environment.

Do not assume another Derby release will be published to address a future runtime or vulnerability.

## 3. Understand project status

Apache Derby was retired to read-only status on 2025-10-10. Development and bug fixing have ended, no further releases are planned, and the project site is frozen.

The last release line for Java 21 and higher is 10.17.1.0. The 10.16.1.1 line supports Java 17 and higher. Select an existing release only after checking its runtime compatibility and security needs.

For a new production system, assess whether a retired database meets support, compliance, platform, and vulnerability-response requirements. A learning repository can still teach Derby concepts, but production adoption requires an explicit maintenance plan.

## 4. Maintain dependencies and runtime

Keep Java and Derby versions within their supported compatibility range. Track security advisories affecting the selected release and its transitive environment. Because Derby no longer publishes fixes, define how the organization will respond if a vulnerability or incompatibility is discovered.

Do not run an unsupported combination merely because it worked on a developer laptop.

## 5. Maintain database changes

Use versioned migrations. Test fresh database creation, upgrades from the prior schema, constraints, reports, and rollback or repair procedures.

Keep application behavior compatible during deployment. Use expand-and-contract changes when multiple application versions may access the database at once.

## 6. Maintain backups and restore tests

Set a backup schedule, retain multiple restore points if needed, and store copies away from the database host. Test restoring into an isolated environment.

Record who may access backups and how they are protected. Do not assume an export file is a complete database backup.

## 7. Maintain security

- Require configured authentication for shared services.
- Use SQL authorization and least privilege.
- Keep credentials and keys out of source control.
- Use TLS for network traffic across untrusted paths.
- Restrict database and log directories.
- Review user and role grants periodically.
- Test administrative shutdown and restore access.

## 8. Maintain operational visibility

Monitor connection failures, lock waits, storage use, query latency, and backup completion. Preserve useful logs while excluding secrets and unnecessary personal data.

Write runbooks for startup, shutdown, backup, restore, certificate rotation, and failed migrations.

## 9. Plan a future migration

For an application that must remain supported, identify a destination database and create an exit plan:

1. Inventory schema, routines, constraints, and application queries.
2. Map Derby-specific behavior to the target system.
3. Design a repeatable migration and validation process.
4. Test data conversion and application behavior.
5. Plan cutover and rollback.
6. Keep the Derby system available during a controlled transition.
7. Retire old data securely after acceptance and retention needs are met.

The migration timeline should account for the application's risk and support obligations.

## 10. Learning and production are different

Use Derby for learning SQL, JDBC, embedded databases, and legacy maintenance. For production, evaluate project maintenance status alongside technical features. Ease of setup does not guarantee long-term support.

## Worked examples

### Example A: Existing desktop application

Pin the exact Java and Derby versions, keep a tested installer, verify backups, and document that the engine is retired. Plan an alternative before a mandatory runtime upgrade makes the current stack unusable.

### Example B: New service decision

Compare Derby's embedding and SQL features with the organization's support requirements. If active security response is required, do not select a retired release without a formal risk acceptance and mitigation plan.

### Example C: Legacy migration

Build tests that capture Derby-specific SQL behavior, then map those tests to a supported destination system. Validate row counts, constraints, reports, and transaction semantics before cutover.

## Exercises with answers

### 1. What does read-only retired status mean for Derby?

**Answer:** Development and bug fixing have ended, no further releases are planned, and project resources are frozen.

### 2. Why record exact Derby and Java versions?

**Answer:** Reproducible builds and deployments depend on the precise compatibility combination.

### 3. Is Derby's easy embedded mode proof it is suitable for every new production system?

**Answer:** No. Support and security maintenance requirements must also be assessed.

### 4. What should a migration plan test?

**Answer:** Schema, data types, constraints, queries, routines, transactions, application behavior, cutover, and rollback or repair steps.

### 5. Why store backups separately from the database host?

**Answer:** A host or disk failure could destroy both the database and a nearby backup.

### 6. What should happen to credentials in a repository?

**Answer:** They should not be committed. Use protected runtime configuration and rotate any exposed secrets.

### 7. What is a runbook?

**Answer:** An operational document describing procedures such as startup, backup, restore, and incident response.

## Coding challenge: Create a Derby maintenance record

Write a concise maintenance record for a Derby application including versions, mode, backup and restore status, security configuration, and a support decision.

### Solution

~~~text
Application: LibraryDesk
Database mode: Embedded
Derby version: 10.17.1.0
Java runtime: 21
Database directory: configured external data directory
Authentication: enabled for shared access
Authorization: application user has required table privileges only
Network TLS: not applicable in embedded mode
Backup: weekly supported backup procedure
Restore test: completed in isolated environment on recorded date
Schema: migrations stored and tested from empty and prior versions
Project status: Derby is retired; no further releases are planned
Decision: retain for this existing application with pinned runtime and migration plan
Owner: database service maintainer
~~~

Update the record whenever versions, permissions, backup procedures, or the support decision changes.

## Chapter recap

- Keep versions, migrations, and configuration reviewable.
- Test backups, restores, security, and deployment procedures.
- Apache Derby is retired, so plan for fixed-version support and possible migration.
- Assess support requirements before using Derby in a new production system.
- Preserve a practical exit plan for applications that need ongoing maintenance.
