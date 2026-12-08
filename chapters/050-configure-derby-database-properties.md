# Chapter 050 - Configure Derby Database Properties

## What you will learn

- Distinguish system-wide and database-wide properties.
- Set and read database properties with Derby system routines.
- Understand property precedence and restart requirements.
- Change properties safely and verify their effective behavior.
- Avoid invalid values and accidental lockout.

## 1. What is a Derby property?

A property configures behavior such as authentication, locking, network server operation, or database features. Each property has a name, accepted values, scope, and timing rules.

Do not guess a property name or value. Check the property reference for the Derby release used by the project and verify the effective behavior after changing it.

## 2. System-wide and database-wide scope

System-wide properties apply to a Derby system or server. They can be placed in derby.properties or supplied to the JVM that hosts Derby.

Database-wide properties apply to one database and are stored within that database. Use database-wide settings when the configuration should travel with the database.

In Network Server mode, system properties belong to the server process. A client cannot configure the server's system-wide settings merely by changing its own JVM.

## 3. Set a database property

The system procedure SYSCS_UTIL.SYSCS_SET_DATABASE_PROPERTY sets or removes a database property:

~~~sql
CALL SYSCS_UTIL.SYSCS_SET_DATABASE_PROPERTY(
    'derby.locks.deadlockTimeout',
    '10'
);
~~~

Both arguments are strings. Confirm the allowed value and units for the property before setting it.

Passing NULL as the value removes the database-wide property setting:

~~~sql
CALL SYSCS_UTIL.SYSCS_SET_DATABASE_PROPERTY(
    'example.property',
    NULL
);
~~~

Only a database owner or appropriately authorized user should change sensitive properties.

## 4. Read a database property

Use SYSCS_UTIL.SYSCS_GET_DATABASE_PROPERTY:

~~~sql
VALUES SYSCS_UTIL.SYSCS_GET_DATABASE_PROPERTY(
    'derby.locks.deadlockTimeout'
);
~~~

The returned value can be NULL if no database-specific value is set. The effective value may then come from another scope or the property's default.

A property getter may show a stored invalid value even though Derby falls back to its default behavior. Therefore, a displayed value alone does not prove that the setting is valid.

## 5. Property precedence

Derby may combine database-wide settings, system-wide settings, and defaults. A system-wide value can override a database setting in some configurations.

The database property derby.database.propertiesOnly can prevent system-wide properties from overriding database-wide values. Use this only when the database should be insulated from its hosting environment, and test the effect before enabling it.

## 6. Static and dynamic properties

A dynamic property takes effect without restarting the engine or database, though it may affect future connections rather than current ones.

A static property requires a restart or database reboot. Properties read from derby.properties and JVM startup options are static because Derby reads them at startup.

Always verify whether the exact property is static or dynamic. For a static server property, plan a maintenance restart and confirm the new value after restart.

## 7. Configure authentication carefully

Authentication properties affect who can connect. Before enabling authentication:

- Create the intended database owner.
- Create and test an administrative user.
- Confirm shutdown and backup operations remain possible.
- Keep a verified backup and recovery plan.
- Test the setting in a separate database first.

A typo or invalid provider configuration can prevent expected access.

## 8. Properties in security configuration

Avoid placing plaintext passwords or other secrets in broadly readable properties files. Restrict file permissions and use a protected secret source where the configuration supports it.

For Network Server, protect the server's derby.properties file and JVM startup arguments. A client-side property cannot secure the server.

## 9. Validate every change

1. Record the current property value.
2. Review accepted values and dynamic/static status.
3. Change one property at a time.
4. Restart when required.
5. Read the stored value.
6. Test the behavior, not only the setting string.
7. Keep rollback instructions.

## 10. Common mistakes

- Editing the client's derby.properties and expecting the server to change.
- Assuming every property is dynamic.
- Setting an unrecognized value and trusting the stored value as proof it worked.
- Forgetting to restart after a static property change.
- Enabling authentication without a tested administrative account.
- Using system-wide overrides unintentionally.
- Putting secrets into source control or public files.

## Worked examples

### Example A: Database-specific tuning

Set a lock-related property for one database using SYSCS_SET_DATABASE_PROPERTY, read it back with SYSCS_GET_DATABASE_PROPERTY, then test behavior under a controlled workload.

### Example B: Server TLS configuration

Set the Network Server's SSL property in the server's configuration, restart the server as required, and verify that clients must use the intended TLS mode.

### Example C: Remove a database override

Pass NULL to SYSCS_SET_DATABASE_PROPERTY for a property key to remove the database-specific value. Derby then uses the applicable other scope or default.

## Exercises with answers

### 1. Where should a server's system-wide properties be configured?

**Answer:** In the configuration or JVM that hosts the Derby server, not only on a remote client.

### 2. Which procedure sets database-wide properties?

**Answer:** SYSCS_UTIL.SYSCS_SET_DATABASE_PROPERTY.

### 3. Which function reads a database-wide property?

**Answer:** SYSCS_UTIL.SYSCS_GET_DATABASE_PROPERTY.

### 4. What does passing NULL as the property value do?

**Answer:** It removes the database-wide property setting.

### 5. Why check whether a property is static or dynamic?

**Answer:** A static property may require a restart before the new behavior takes effect.

### 6. Does reading back a property prove the value is valid?

**Answer:** Not necessarily. Derby may store an invalid value while using a default behavior.

### 7. What should happen before changing authentication properties?

**Answer:** Test the intended owner and admin accounts, shutdown access, and recovery plan on a separate database.

## Coding challenge: Set and verify a database property

Write SQL that sets derby.database.propertiesOnly to true, reads the configured value, and lists the checks required before keeping the setting.

### Solution

~~~sql
CALL SYSCS_UTIL.SYSCS_SET_DATABASE_PROPERTY(
    'derby.database.propertiesOnly',
    'true'
);

VALUES SYSCS_UTIL.SYSCS_GET_DATABASE_PROPERTY(
    'derby.database.propertiesOnly'
);
~~~

Before keeping the property, test that required database settings are stored at database scope, that no necessary server-level override is lost, and that the application still connects and performs expected operations. Keep a recovery procedure in case the setting prevents access.

## Chapter recap

- Derby properties have scope, accepted values, and activation rules.
- System-wide settings belong to the Derby host; database properties belong to one database.
- Use SYSCS_SET_DATABASE_PROPERTY and SYSCS_GET_DATABASE_PROPERTY for database values.
- Static settings may need a restart, while dynamic settings can take effect during operation.
- A stored value may still be invalid, so verify behavior.
- Test security and recovery implications before changing important settings.
