# Chapter 047 - Manage Users, Roles, and Privileges

## What you will learn

- Create and manage application roles.
- Grant privileges on schemas, tables, and procedures.
- Assign roles to users.
- Revoke access that is no longer needed.
- Test access with separate identities.

## 1. Users and roles

A user is an authenticated identity. A role is a named collection of privileges that can be granted to users. Roles simplify administration when several users need the same kind of access.

Authentication must be configured before user authorization is meaningful. SQL standard authorization must also be enabled for fine-grained GRANT and REVOKE behavior.

## 2. Create a role

A database owner or authorized administrator can create a role:

~~~sql
CREATE ROLE report_reader;
~~~

Choose names that describe the role's purpose, such as report_reader or inventory_editor. Avoid broad names like admin for an application account.

## 3. Grant table access to a role

~~~sql
GRANT SELECT ON APP.MEMBER TO report_reader;
~~~

This allows members of report_reader to read the table but not modify it.

Grant the minimum access required:

~~~sql
GRANT SELECT, INSERT, UPDATE ON APP.SALES_ORDER TO order_service;
~~~

If the service does not need DELETE, do not grant it.

## 4. Grant schema privileges

Schema-level privileges can control object creation and other schema operations. Grant these only to accounts that perform migrations or database administration. Ordinary runtime accounts should generally not create arbitrary tables.

Check the exact privileges supported by the Derby release and authorization mode before building a deployment script.

## 5. Grant procedure execution

A user or role may need permission to call a stored procedure:

~~~sql
GRANT EXECUTE ON PROCEDURE APP.COUNT_PRODUCTS TO report_reader;
~~~

The procedure's own data access and the user's table privileges must match the intended security model. Test the procedure as the actual user, not only as the database owner.

## 6. Assign a role to a user

~~~sql
GRANT report_reader TO analyst_user;
~~~

A user can receive the role's privileges for the database session according to Derby's role activation rules. The role must be created before it can be granted.

Use separate roles for read-only reports, application writes, and maintenance tasks.

## 7. Activate and inspect role access

A session can set an available role when the authorization model requires activation:

~~~sql
SET ROLE report_reader;
~~~

The current role and effective privileges depend on the session and grants. Test using the same connection setup that the application uses.

## 8. Revoke privileges

Remove a privilege when it is no longer needed:

~~~sql
REVOKE UPDATE ON APP.SALES_ORDER FROM order_service;
~~~

Remove a role grant when a user changes responsibilities:

~~~sql
REVOKE report_reader FROM analyst_user;
~~~

Review dependent grants and role membership before revoking. A user may lose more or less access than expected depending on other roles and direct grants.

## 9. Default access modes

Derby can also configure coarse-grained access modes, such as full, read-only, or no access, for groups of users. These settings complement fine-grained SQL privileges. Avoid granting full access broadly when a set of table-level permissions is sufficient.

## 10. Privilege review

Periodically review:

- User accounts that no longer exist in the organization.
- Roles with broad or unused privileges.
- Direct grants that bypass intended role structure.
- Application accounts with DDL or administrative permissions.
- Procedures that run with elevated privileges.
- Backup and shutdown permissions.

Record why each privileged account exists and who is responsible for it.

## Worked examples

### Example A: Reporting access

Create a report_reader role, grant SELECT on approved views, then grant the role to analyst_user. Do not grant SELECT on sensitive base tables unless necessary.

### Example B: Service writes orders

Create order_service, grant SELECT and INSERT on required order tables, and grant EXECUTE on a specific order procedure if used. Do not give it authority to manage users or create schemas.

### Example C: Remove temporary access

After a maintenance task, revoke the temporary role grant and test that the user can no longer perform the maintenance operation.

## Exercises with answers

### 1. What is the difference between a user and a role?

**Answer:** A user is an identity; a role groups privileges that can be assigned to one or more users.

### 2. Which privilege is normally needed to read a table?

**Answer:** SELECT.

### 3. Which privilege allows a user to invoke a procedure?

**Answer:** EXECUTE on that procedure.

### 4. Why use roles instead of granting every privilege directly to every user?

**Answer:** Roles make shared access easier to manage, review, and update consistently.

### 5. How do you remove an unnecessary table privilege?

**Answer:** Use REVOKE for that privilege from the user or role.

### 6. Should an ordinary runtime account usually create tables?

**Answer:** No. DDL should usually be reserved for a migration or administrative identity.

### 7. Why test access as the application user?

**Answer:** The database owner may have privileges that the application account does not, hiding authorization errors.

## Coding challenge: Set up read-only course reporting

Create a role called course_reporter, grant it read-only access to COURSE and ENROLLMENT, assign it to report_user, and include one test query that should work and one write that should be denied.

### Solution

~~~sql
CREATE ROLE course_reporter;

GRANT SELECT ON APP.COURSE TO course_reporter;
GRANT SELECT ON APP.ENROLLMENT TO course_reporter;

GRANT course_reporter TO report_user;
~~~

Run as report_user:

~~~sql
SELECT course_id, title
FROM APP.COURSE;
~~~

This read should succeed. A write such as the following should fail unless another direct or role grant allows it:

~~~sql
UPDATE APP.COURSE
SET title = 'Changed'
WHERE course_id = 1;
~~~

Test all role memberships and direct grants, because a separate privilege can change the expected denial.

## Chapter recap

- Roles group privileges and can be assigned to multiple users.
- Grant only the operations needed on specific database objects.
- EXECUTE controls use of stored procedures.
- Revoke access when the need ends.
- Keep runtime identities separate from migration and administrative identities.
- Test permissions as the real application user.
