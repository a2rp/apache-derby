# Chapter 043 - Automate Changes with Triggers

## What you will learn

- Understand when database triggers run.
- Create row-level triggers for INSERT, UPDATE, and DELETE.
- Read OLD and NEW transition values.
- Use triggers for small audit and consistency tasks.
- Avoid hidden side effects and recursive trigger designs.

## 1. What is a trigger?

A trigger is a database action that runs automatically when a specified table event occurs. Derby supports triggers on INSERT, UPDATE, and DELETE. A trigger belongs to the table event, not to a particular Java application.

Use triggers when a rule must run for every database client. Keep the behavior small and visible because application code may not directly show that a trigger changed another table.

## 2. AFTER and NO CASCADE BEFORE

An AFTER trigger runs after the triggering data change and its constraints have succeeded. A NO CASCADE BEFORE trigger runs before the row or statement change and has restrictions on its actions.

Choose trigger timing based on the requirement. For an audit record of a successful change, AFTER is usually easier to reason about. Test transaction rollback behavior: trigger changes participate in the triggering transaction.

## 3. Row-level and statement-level triggers

A row trigger runs once for each affected row. A statement trigger runs once for the SQL statement, even if it changes many rows.

~~~sql
CREATE TRIGGER log_member_insert
AFTER INSERT ON member
REFERENCING NEW AS inserted_row
FOR EACH ROW
INSERT INTO member_audit (member_id, action_name, changed_at)
VALUES (inserted_row.member_id, 'INSERT', CURRENT_TIMESTAMP);
~~~

This records one audit row per inserted member.

If one UPDATE affects 200 rows, a row trigger can execute 200 times. Choose statement-level behavior only when the trigger action should occur once per statement and can use the supported transition-table features.

## 4. OLD and NEW values

For UPDATE, OLD refers to the previous row values and NEW to the resulting values. INSERT has NEW values. DELETE has OLD values.

~~~sql
CREATE TRIGGER log_price_change
AFTER UPDATE OF price ON product
REFERENCING OLD AS old_row NEW AS new_row
FOR EACH ROW
INSERT INTO price_audit (product_id, old_price, new_price, changed_at)
VALUES (old_row.product_id, old_row.price,
        new_row.price, CURRENT_TIMESTAMP);
~~~

Transition names are aliases scoped to the trigger. They are not permanent tables.

## 5. Create supporting audit tables first

~~~sql
CREATE TABLE price_audit (
    audit_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id INT NOT NULL,
    old_price DECIMAL(9, 2),
    new_price DECIMAL(9, 2),
    changed_at TIMESTAMP NOT NULL
);
~~~

The audit table needs to exist before the trigger is created. Decide how long audit records are retained and who can read them.

## 6. Trigger execution and transactions

Trigger actions run as part of the statement and transaction that caused them. If the triggering transaction rolls back, the trigger's database changes roll back too.

Triggers can cause additional constraints or errors. An audit insert that violates a constraint can make the original product update fail. Design the trigger action so expected data is valid.

## 7. Trigger order and recursion

Multiple triggers for the same event can run in a defined order based on creation. Do not rely on complex chains of side effects unless the order is deliberately designed and documented.

A trigger that updates its own triggering table can invoke additional triggers and create recursion. Derby limits trigger recursion depth. Prefer explicit application logic or carefully designed separate tables for complex workflows.

## 8. Trigger restrictions

Derby restricts statements allowed inside a trigger and imposes limits on accessing the table being modified by the triggering statement. A trigger cannot freely execute arbitrary transaction control such as commit or rollback. Check the rules for the specific trigger type and Derby release.

A trigger is not a replacement for clear application services. Complex business workflows are often easier to test and understand in application code.

## 9. Permissions and security

Creating a trigger requires appropriate privileges on the table. Trigger actions run with security behavior defined by Derby's authorization rules and object ownership. Ensure the trigger owner has only the rights needed and grant users only necessary table privileges.

## 10. When to use a trigger

Good uses can include:

- Recording a compact audit entry.
- Maintaining a simple derived value where every client must apply the rule.
- Enforcing a database-wide action tied directly to a row change.

Avoid using triggers for:

- Sending email or calling external services.
- Large, hidden workflows.
- Business rules that users need to preview.
- Actions that can be performed more transparently with constraints or explicit application transactions.

External side effects cannot reliably roll back with the database transaction. Use an outbox pattern if an external action must follow a committed change.

## Worked examples

### Example A: Audit a deleted category

An AFTER DELETE row trigger can write OLD.category_id and OLD.category_name into an audit table. It runs once per deleted category row.

### Example B: Track price changes only

The UPDATE OF price clause limits the trigger to updates that target the price column. Compare OLD.price and NEW.price if the audit should ignore updates that set the same value.

### Example C: Roll back an audit and source update together

If the trigger inserts an audit row and the transaction later rolls back, both the source update and audit insert are undone. This preserves transactional consistency.

## Exercises with answers

### 1. What events can fire a Derby trigger?

**Answer:** INSERT, UPDATE, or DELETE on its target table.

### 2. What is the difference between row-level and statement-level triggers?

**Answer:** A row trigger runs once per changed row; a statement trigger runs once per SQL statement.

### 3. What do OLD and NEW represent?

**Answer:** OLD contains previous values and NEW contains resulting values for the triggering row, where each is available for that event.

### 4. Do trigger writes participate in the triggering transaction?

**Answer:** Yes. They roll back when the surrounding transaction rolls back.

### 5. Why can a trigger make an otherwise valid update fail?

**Answer:** Its action can violate a constraint or raise an error, causing the statement and transaction to fail.

### 6. Why is sending an email from a trigger risky?

**Answer:** External side effects cannot be undone if the database transaction later rolls back.

### 7. What kind of task suits a trigger?

**Answer:** A small database-side action such as recording an audit row that every client must perform.

## Coding challenge: Audit member name changes

Create a MEMBER_AUDIT table and an AFTER UPDATE row trigger that records the member ID, old name, new name, and change timestamp whenever the name changes. Use the OLD and NEW transition values.

### Solution

~~~sql
CREATE TABLE member_audit (
    audit_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    member_id INT NOT NULL,
    old_name VARCHAR(100),
    new_name VARCHAR(100),
    changed_at TIMESTAMP NOT NULL
);

CREATE TRIGGER audit_member_name
AFTER UPDATE OF full_name ON member
REFERENCING OLD AS old_row NEW AS new_row
FOR EACH ROW
INSERT INTO member_audit
    (member_id, old_name, new_name, changed_at)
VALUES
    (old_row.member_id, old_row.full_name,
     new_row.full_name, CURRENT_TIMESTAMP);
~~~

This records every update statement that targets full_name. If the application should audit only when the value actually changes, add a supported WHEN condition for the Derby version in use or handle the comparison in a design that is valid for the installed release.

## Chapter recap

- Triggers run automatically for INSERT, UPDATE, or DELETE events.
- Row triggers run once per row; statement triggers run once per statement.
- OLD and NEW expose transition values for applicable events.
- Trigger actions participate in the same transaction as the triggering statement.
- Keep triggers small, testable, and free of external side effects.
- Avoid recursion and document hidden database behavior.
