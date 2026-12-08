# Chapter 063 - Review with Exercises, Quiz, and Coding Challenges

## How to use this review

Try each question before reading its answer. For SQL tasks, write the query and run it against a disposable database. For Java tasks, check imports, connection ownership, and exception handling in your own project.

This chapter reviews the main ideas from the course. It is a practice checkpoint, not a replacement for studying the chapters where a topic first appeared.

## Part 1: Quick knowledge check

### 1. What is Apache Derby?

**Answer:** Apache Derby is a relational database written in Java. An application can use it as an embedded database in the same process, or connect to a Derby server using a client driver.

### 2. What is the difference between a database and a table?

**Answer:** A database contains schemas and database objects. A table stores rows organized into named columns.

### 3. What is a primary key?

**Answer:** A column or group of columns that uniquely identifies every row. It cannot be `NULL` and must not duplicate another row's key.

### 4. What is a foreign key?

**Answer:** A rule that requires a value to match a candidate key in another table. It protects relationships from pointing to missing rows.

### 5. When should a column be `NOT NULL`?

**Answer:** When every valid row must have a value for that attribute. Do not use it just because a value is usually present if a legitimate unknown or not-yet-known state exists.

### 6. How is `NULL` different from zero or an empty string?

**Answer:** `NULL` means the value is missing or unknown. Zero is a numeric value, and an empty string is a text value with no characters.

### 7. How do you find rows where a value is missing?

**Answer:** Use `IS NULL` or `IS NOT NULL`. Equality comparisons such as `column = NULL` do not test for null values.

### 8. What is the difference between `WHERE` and `HAVING`?

**Answer:** `WHERE` filters input rows before grouping. `HAVING` filters groups after aggregation.

### 9. What does an inner join return?

**Answer:** Rows where the join condition matches on both sides.

### 10. What does a left join preserve?

**Answer:** Every row from the left table. When no right-side row matches, the right-side columns are returned as `NULL`.

### 11. Why use `PreparedStatement` for user-supplied values?

**Answer:** Values are bound separately from SQL syntax. This avoids quoting errors and reduces SQL injection risk.

### 12. When is `executeQuery` used?

**Answer:** For a statement that returns a result set, commonly a `SELECT` query.

### 13. When is `executeUpdate` used?

**Answer:** For `INSERT`, `UPDATE`, `DELETE`, and many DDL commands. For data changes it returns the number of affected rows.

### 14. Why close a `ResultSet`, `Statement`, and `Connection`?

**Answer:** They hold database and application resources. Closing them releases resources and prevents leaks. Use try-with-resources for resources your method owns.

### 15. What does auto-commit mean?

**Answer:** Each statement is committed automatically when it completes. Disable it when multiple statements must succeed or fail as one unit, and explicitly commit or roll back.

### 16. What is the purpose of an index?

**Answer:** It can make searches, joins, and ordering faster for selected access patterns, at the cost of storage and extra work during writes.

### 17. Why should SQL order results explicitly?

**Answer:** Without `ORDER BY`, row order is not guaranteed. Explicit ordering makes reports and tests predictable.

### 18. What is the difference between embedded and network access?

**Answer:** Embedded mode runs Derby inside the application process and accesses local database files. Network mode connects to a separate Derby server process through a client driver.

### 19. What does a transaction provide?

**Answer:** A way to group related operations so that they commit together or can be rolled back together. Transactions also provide isolation from concurrent work according to the configured isolation behavior.

### 20. Why should a database password not be stored in source code?

**Answer:** Source files can be committed, copied, or exposed. Store credentials in an appropriate secret configuration mechanism and grant only the permissions the application needs.

## Part 2: SQL practice with answers

Use this sample schema for the exercises:

~~~sql
CREATE TABLE department (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(80) NOT NULL UNIQUE
);

CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    department_id INT,
    full_name VARCHAR(100) NOT NULL,
    salary DECIMAL(10, 2) NOT NULL,
    hired_on DATE NOT NULL,
    CONSTRAINT employee_salary_valid CHECK (salary >= 0),
    CONSTRAINT employee_department_fk FOREIGN KEY (department_id)
        REFERENCES department (department_id)
);
~~~

Example rows:

~~~sql
INSERT INTO department VALUES (10, 'Support');
INSERT INTO department VALUES (20, 'Engineering');
INSERT INTO department VALUES (30, 'Research');

INSERT INTO employee VALUES
    (1, 10, 'Maya Rao', 52000.00, DATE('2024-02-10'));
INSERT INTO employee VALUES
    (2, 20, 'Ishan Mehta', 78000.00, DATE('2023-08-15'));
INSERT INTO employee VALUES
    (3, 20, 'Nora Shah', 84000.00, DATE('2022-03-01'));
INSERT INTO employee VALUES
    (4, NULL, 'Sam Lee', 45000.00, DATE('2025-01-05'));
~~~

### Exercise 1: List employees earning at least 60,000

**Answer:**

~~~sql
SELECT employee_id, full_name, salary
FROM employee
WHERE salary >= 60000
ORDER BY salary DESC, employee_id;
~~~

### Exercise 2: Show every department and its employees, including empty departments

**Answer:**

~~~sql
SELECT d.department_name, e.full_name
FROM department d
LEFT JOIN employee e ON e.department_id = d.department_id
ORDER BY d.department_name, e.full_name;
~~~

Research appears with a `NULL` employee because no one is assigned to it. Sam appears with a `NULL` department only if the query is built from employee using a left join. This query starts from department, so Sam is not included.

### Exercise 3: Count employees in each department, including zero

**Answer:**

~~~sql
SELECT d.department_name, COUNT(e.employee_id) AS employee_count
FROM department d
LEFT JOIN employee e ON e.department_id = d.department_id
GROUP BY d.department_id, d.department_name
ORDER BY d.department_name;
~~~

`COUNT(e.employee_id)` returns zero for a department with no employee because the unmatched employee ID is `NULL`.

### Exercise 4: Find departments whose average salary is at least 70,000

**Answer:**

~~~sql
SELECT d.department_name, AVG(e.salary) AS average_salary
FROM department d
JOIN employee e ON e.department_id = d.department_id
GROUP BY d.department_id, d.department_name
HAVING AVG(e.salary) >= 70000
ORDER BY average_salary DESC;
~~~

### Exercise 5: Change one employee's salary with a parameter

**Answer:**

~~~sql
UPDATE employee
SET salary = 80000
WHERE employee_id = 2;
~~~

In Java, bind the salary and ID with a `PreparedStatement`, then verify the affected-row count. Do not build this statement by joining strings from a form.

### Exercise 6: Find employees with no department

**Answer:**

~~~sql
SELECT employee_id, full_name
FROM employee
WHERE department_id IS NULL
ORDER BY employee_id;
~~~

### Exercise 7: Find the third highest distinct salary

**Answer:**

~~~sql
SELECT DISTINCT salary
FROM employee
ORDER BY salary DESC
OFFSET 2 ROWS FETCH NEXT 1 ROW ONLY;
~~~

This uses row limiting syntax available in current Derby releases. If a learner is using an older release, check the SQL features supported by that installed version and use a compatible approach.

## Part 3: JDBC reasoning exercises

### Exercise 1: A query returns no rows. Is that a database error?

**Answer:** Not by itself. A successful query that matches nothing returns an empty result set. Check the filter values and whether the application should display an empty state.

### Exercise 2: An update returns 0. What should the program do?

**Answer:** Treat it as no matching row, not as a successful update. It could indicate an invalid ID or that the row was already changed or removed. Report the expected outcome clearly.

### Exercise 3: A method receives a `Connection`. Should it always close it?

**Answer:** No. The method should close resources it creates, such as its prepared statement and result set. If the caller supplied the connection, the caller normally owns and closes it. Define ownership explicitly.

### Exercise 4: When should generated keys be read?

**Answer:** After executing an insert created with generated-key retrieval enabled. Read the returned key result set while the statement is still open.

### Exercise 5: What can go wrong if auto-commit is disabled and the code forgets to commit or roll back?

**Answer:** Changes may remain uncommitted, locks and resources may stay active, and later work on the same connection may run in an unintended transaction. Use structured error handling and always decide commit or rollback.

### Exercise 6: Why can a pool reject a connection after a severe SQL failure?

**Answer:** The connection may be broken or in an uncertain state. A pool should validate connections and discard those that cannot be safely reused.

## Part 4: Troubleshooting scenarios

### Scenario 1: The Java class cannot be found

**Likely causes:** The Derby driver dependency is missing, the wrong driver artifact is on the classpath, or the application uses a driver for a different connection mode.

**Answer and next checks:** Inspect the runtime classpath, verify the dependency is included in the packaged application, and confirm that the chosen URL format matches embedded or network mode. Do not solve a missing dependency by copying arbitrary JAR files into unrelated folders.

### Scenario 2: The application says the database is locked or unavailable

**Likely causes:** Another process owns the database, an earlier process did not shut down cleanly, or the selected access mode does not support the attempted concurrent access pattern.

**Answer and next checks:** Identify which process has the database open, close it cleanly, and use a Derby server when multiple clients need network access. Do not delete database files to remove a lock.

### Scenario 3: A table-not-found error appears

**Likely causes:** The application connected to a different database, the object is in another schema, the table name was created with quoted case-sensitive spelling, or initialization did not run.

**Answer and next checks:** Print or inspect the effective connection URL, check the current schema and catalog metadata, and verify the schema-creation step completed successfully.

### Scenario 4: Data appears to disappear after restarting

**Likely causes:** The application used a temporary or in-memory database, wrote to a different path, or failed before committing.

**Answer and next checks:** Use a stable database location, verify the exact URL and working directory, commit intended transactions, and perform a clean shutdown where appropriate.

### Scenario 5: A query became slow after the table grew

**Likely causes:** The query scans many rows, uses an expression that prevents a useful index access path, or sorts/groups more data than needed.

**Answer and next checks:** Identify the exact slow query, inspect its filters and joins, use query plan tools supported by the chosen Derby version, then consider a measured index. Compare performance before and after with realistic data.

## Part 5: Coding challenge - Build a small employee search

Create a Java method that searches employees by a minimum salary and returns their names in descending salary order. Use a parameterized query, return an empty list when no employees match, and close JDBC resources.

### Solution

~~~java
static List<String> employeesAtOrAbove(Connection connection,
                                       BigDecimal minimumSalary)
        throws SQLException {
    if (minimumSalary == null || minimumSalary.signum() < 0) {
        throw new IllegalArgumentException(
                "Minimum salary must be zero or greater");
    }

    String sql =
        "SELECT full_name FROM employee " +
        "WHERE salary >= ? " +
        "ORDER BY salary DESC, employee_id";
    List<String> names = new ArrayList<>();

    try (PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setBigDecimal(1, minimumSalary);
        try (ResultSet rows = statement.executeQuery()) {
            while (rows.next()) {
                names.add(rows.getString("full_name"));
            }
        }
    }
    return names;
}
~~~

The method validates the input, binds it as a decimal value, orders results deterministically, and returns an empty list naturally when no rows match. It does not close the caller-owned connection.

## Part 6: Coding challenge - Transfer a department assignment

Write a method to move an employee to another department. It must reject a missing department or employee without claiming success.

### Solution

~~~java
static boolean moveEmployee(Connection connection,
                            int employeeId,
                            int departmentId) throws SQLException {
    String sql =
        "UPDATE employee SET department_id = ? " +
        "WHERE employee_id = ?";
    try (PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setInt(1, departmentId);
        statement.setInt(2, employeeId);
        return statement.executeUpdate() == 1;
    }
}
~~~

The foreign key rejects a department ID that does not exist. The boolean is false if the employee ID did not match. If the application wants to distinguish these cases, check department existence first or return a richer result type. Do not catch every SQL exception and silently return false, because that hides connection and database failures.

## Part 7: Self-assessment

For each statement, decide true or false, then check the answer.

1. A query without `ORDER BY` always returns rows in primary-key order.
   **Answer: False.** Only an explicit order guarantees result order.
2. `WHERE grade = NULL` finds rows with an unknown grade.
   **Answer: False.** Use `IS NULL`.
3. A foreign key can prevent a child row from referring to a missing parent.
   **Answer: True.**
4. A prepared statement makes every part of a SQL command parameterizable, including a table name.
   **Answer: False.** Parameters bind values. SQL identifiers and keywords must be selected from trusted, controlled options.
5. An index always makes every query faster.
   **Answer: False.** Indexes use storage and add write work, and the optimizer may not benefit from a given index.
6. A transaction is useful when two related writes must remain consistent.
   **Answer: True.**
7. An empty result set means a query failed.
   **Answer: False.** It can mean the query succeeded but found no matching rows.
8. Money should generally be handled with an exact decimal representation.
   **Answer: True.** Use a suitable SQL decimal type and `BigDecimal` in Java.

## Final review checklist

Before calling a Derby application ready for its intended use, confirm that:

- Its Java runtime and Derby release are compatible.
- It uses the intended embedded or network mode.
- Schema creation and upgrades are repeatable and checked.
- Tables have appropriate keys, null rules, checks, and foreign keys.
- SQL values are bound with prepared statements.
- Important writes use transactions with rollback handling.
- JDBC resources have clear ownership and are closed.
- Credentials and network transport are handled securely.
- Backups can be restored and the restored data is checked.
- Logs provide useful context without exposing secrets.
- Tests cover success, duplicates, missing rows, boundary values, and failures.
- The project is reviewed against the maintenance status and exact Derby release in use.

## Chapter recap

- Review schema rules before debugging application behavior.
- Use explicit joins, filters, ordering, and row-count checks.
- Bind SQL values, close owned resources, and group related writes in transactions.
- Troubleshoot the exact connection, schema, runtime, and query before changing database files.
- Test both expected success and realistic failure cases.
