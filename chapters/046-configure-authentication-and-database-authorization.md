# Chapter 046 - Configure Authentication and Database Authorization

## What you will learn

- Separate authentication from authorization.
- Require users to authenticate before connecting.
- Choose an authentication provider.
- Enable SQL standard authorization.
- Plan the database owner and secure configuration before deployment.

## 1. Authentication and authorization are different

Authentication answers: "Who is connecting?" It verifies a user identity and credential.

Authorization answers: "What may this user do?" It controls access to tables, schemas, procedures, and other database objects.

A valid login does not automatically mean the user should be able to update every table. Configure both layers.

## 2. Derby's default is not production authentication

A default Derby setup may not require a user name and password. Do not assume that passing a password in a JDBC URL makes the database secure by itself. Authentication must be enabled and configured.

For a modern production setup, use Derby NATIVE authentication or a suitable external authentication provider, and protect Network Server connections with TLS. Avoid relying on weak sample users and passwords.

## 3. Enable authentication

Derby supports NATIVE authentication, external directory services, or a user-defined authenticator depending on the configuration and release. NATIVE authentication is commonly preferred for a self-contained Derby deployment.

For providers other than NATIVE, authentication can be enabled with the derby.connection.requireAuthentication property. Authentication configuration is a system or database setting, and static settings may require the engine or database to restart before they take effect.

A simplified system property example is:

~~~properties
derby.connection.requireAuthentication=true
derby.authentication.provider=NATIVE:credentialsDB:LOCAL
~~~

The exact NATIVE configuration depends on whether credentials are managed in a credentials database or locally in the target database. Follow the deployment's supported NATIVE setup, create a privileged account, and test administrative shutdown before enabling it for real users.

## 4. Create the database as its intended owner

If SQL authorization will be enabled, create the database while connected as the user who should own it. The database owner has important administrative rights. Choosing the wrong owner can make later administration difficult.

Plan the owner, application users, and administrative user before creating the production database.

## 5. Enable SQL authorization

SQL standard authorization provides fine-grained GRANT and REVOKE control. It requires authentication and should be enabled deliberately for a secured database.

Derby has a database property named derby.database.sqlAuthorization. Changing authorization mode can affect the owner and privilege model. Test the full setup on a fresh test database before applying it to production.

Once enabled, object owners and the database owner can grant specific access to users and roles. The next chapter covers users, roles, and privileges.

## 6. Use least privilege

An application user should receive only the permissions required by its tasks. A read-only reporting account should not have INSERT, UPDATE, or DELETE privileges. A schema migration account should be separate from the ordinary application account.

Separate accounts make accidental or compromised operations more limited and easier to audit.

## 7. Store credentials safely

- Do not commit passwords to source control.
- Do not log credentials or full connection URLs containing passwords.
- Use a protected configuration source or secret manager.
- Rotate credentials through a planned procedure.
- Use a unique account per application or service.
- Restrict access to configuration files.

## 8. Test authentication and authorization

Use separate test identities:

1. A valid user with intended application privileges.
2. An invalid user or password.
3. A user lacking permission for a protected operation.
4. An administrative user with required maintenance rights.

Verify that good credentials connect, bad credentials fail, and authenticated users cannot exceed their permissions.

## 9. Do not lock yourself out

Before turning on authentication or SQL authorization:

- Record the intended database owner.
- Create and test the administrative identity.
- Confirm password and shutdown procedures.
- Keep a recovery plan and verified backup.
- Test access from both embedded and Network Client modes.
- Apply settings in a disposable copy first.

Security changes can prevent access if accounts or properties are misconfigured.

## 10. Common mistakes

- Confusing a JDBC user parameter with active authentication.
- Enabling authentication without creating a usable administrative user.
- Enabling SQL authorization without planning the database owner.
- Giving the app owner-level privileges.
- Storing passwords in source files.
- Exposing an unauthenticated Network Server outside a trusted local environment.
- Treating TLS as a replacement for authentication or authorization.

## Worked examples

### Example A: Read-only report user

The report user authenticates successfully and receives SELECT on reporting views, but no write privileges on application tables.

### Example B: Application service account

A service user can select and update a limited group of tables. It cannot change users, grant privileges, or execute database-wide administrative procedures.

### Example C: Failed login versus denied operation

An invalid password fails authentication before a database session is established. A valid user lacking UPDATE permission authenticates but is denied the attempted update. These are different security outcomes.

## Exercises with answers

### 1. What does authentication verify?

**Answer:** The identity and credentials of a connecting user.

### 2. What does authorization determine?

**Answer:** Which database operations an authenticated identity may perform.

### 3. Does adding a password to a JDBC URL automatically enable Derby authentication?

**Answer:** No. Authentication must be configured in Derby.

### 4. Why choose the database owner before enabling SQL authorization?

**Answer:** The owner has important administrative rights, and an incorrect owner can make later administration difficult.

### 5. Why use a limited service account?

**Answer:** It reduces the damage possible from mistakes or compromised credentials.

### 6. Is TLS a replacement for authentication?

**Answer:** No. TLS protects the network connection; authentication verifies identity, and authorization controls permissions.

### 7. What should be tested before enabling security settings in production?

**Answer:** Valid and invalid logins, intended privilege boundaries, owner access, and administrative shutdown or recovery procedures.

## Coding challenge: Write a security rollout checklist

Create a short checklist for enabling authentication and SQL authorization on a new Derby database. Include owner setup, least privilege, protected credentials, and a negative permission test.

### Solution

1. Select the supported authentication provider and configure it in a test environment.
2. Create the database as the intended owner.
3. Create separate administrative, application, and reporting identities.
4. Enable SQL authorization after authentication is validated.
5. Grant each identity only the operations and objects it needs.
6. Store credentials outside source control and restrict access to them.
7. Test a valid login and an invalid login.
8. Test that the application can perform required work.
9. Test that the application cannot perform an ungranted operation.
10. Verify admin shutdown, backup, and restore procedures.
11. Record a recovery plan and deploy only after a successful test restore.

## Chapter recap

- Authentication confirms identity; authorization controls allowed actions.
- Derby must be configured to require authentication; a URL password alone is not protection.
- Plan the database owner before enabling SQL authorization.
- Use a supported provider and protect Network Server connections.
- Give application identities least privilege and protect credentials.
- Test denied operations and administrative recovery before production rollout.
