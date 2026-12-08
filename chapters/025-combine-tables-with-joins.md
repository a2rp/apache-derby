# Chapter 025 - Combine Tables with Joins

## What you will learn

- Combine related rows from multiple tables.
- Use INNER JOIN and LEFT OUTER JOIN.
- Write join conditions with clear aliases.
- Understand one-to-many results and duplicate rows.
- Handle rows that do not have a matching partner.

## 1. Why join tables?

Relational databases store related information in separate tables to reduce duplication. A course has its own row, while each enrollment refers to the course ID. A join combines the related values when a report needs them together.

~~~sql
SELECT e.enrollment_id, c.title
FROM enrollment e
JOIN course c ON c.course_id = e.course_id;
~~~

The alias e refers to enrollment, and c refers to course. The ON condition explains which rows match.

## 2. INNER JOIN

An inner join returns only rows where both sides satisfy the join condition.

~~~sql
SELECT s.student_id, s.full_name, e.course_id
FROM student s
INNER JOIN enrollment e
    ON e.student_id = s.student_id;
~~~

A student without an enrollment does not appear. INNER JOIN is the default when using JOIN.

## 3. LEFT OUTER JOIN

A left join keeps every row from the left table. Matching right-side values are added. If there is no match, the right-side columns are NULL.

~~~sql
SELECT s.student_id, s.full_name, e.course_id
FROM student s
LEFT OUTER JOIN enrollment e
    ON e.student_id = s.student_id;
~~~

This includes students who have not enrolled in a course. LEFT JOIN is a shorter form of LEFT OUTER JOIN.

## 4. Filter placement changes outer join behavior

A condition in WHERE is applied after the join. If it rejects NULL values from the right table, it can remove unmatched left rows and make the result behave like an inner join.

~~~sql
-- Keeps all students and only joins active enrollments when present.
SELECT s.student_id, e.course_id
FROM student s
LEFT JOIN enrollment e
    ON e.student_id = s.student_id
   AND e.active = TRUE;
~~~

If e.active = TRUE is put in WHERE instead, rows without enrollment have e.active NULL and are removed. Choose ON for conditions that define which right-side rows match, and WHERE for conditions that filter the final result.

## 5. One-to-many relationships create multiple rows

If one student has three enrollments, an inner join returns three rows for that student. This is expected: the result has one row per matching student-enrollment pair.

Do not assume a join returns one row per left-side object. Aggregate or use DISTINCT only when the question requires a different result shape.

## 6. Join more than two tables

~~~sql
SELECT s.full_name, c.title, e.enrolled_on
FROM student s
JOIN enrollment e ON e.student_id = s.student_id
JOIN course c ON c.course_id = e.course_id
ORDER BY s.full_name, c.title;
~~~

Each join connects tables through keys. Use a meaningful alias and qualify columns that could be ambiguous.

## 7. Self join

A table can join to itself. This is useful for hierarchical relationships such as employees and managers.

~~~sql
SELECT worker.full_name AS employee_name,
       manager.full_name AS manager_name
FROM employee worker
LEFT JOIN employee manager
    ON worker.manager_id = manager.employee_id;
~~~

The table appears twice under different aliases. The left join retains employees who do not have a manager.

## 8. Cross join

A CROSS JOIN returns every possible combination of the left and right rows. If the left table has 4 rows and the right has 3 rows, the result has 12 rows.

~~~sql
SELECT size.size_name, color.color_name
FROM size
CROSS JOIN color;
~~~

This is useful for intentionally generating combinations, such as all product sizes and colors. It can create a huge result if used accidentally.

## 9. Join types and unmatched rows

- INNER JOIN keeps matching pairs only.
- LEFT OUTER JOIN keeps every left row and matching right values.
- RIGHT OUTER JOIN keeps every right row and matching left values.
- FULL OUTER JOIN keeps unmatched rows from both sides when supported by the Derby version and syntax in use.
- CROSS JOIN returns all possible combinations.

For a beginner schema, INNER and LEFT joins cover many common reports. Check the exact Derby release support before using less common join forms.

## 10. Avoid accidental cartesian products

Joining tables without a join condition can create a cartesian product. Older comma-separated FROM syntax makes it easy to forget the condition:

~~~sql
-- Risky: every student paired with every course.
SELECT s.full_name, c.title
FROM student s, course c;
~~~

Use explicit JOIN syntax and a key relationship:

~~~sql
SELECT s.full_name, c.title
FROM student s
JOIN enrollment e ON e.student_id = s.student_id
JOIN course c ON c.course_id = e.course_id;
~~~

## Worked examples

### Example A: Orders with customer names

~~~sql
SELECT o.order_id, c.customer_name, o.ordered_on
FROM sales_order o
JOIN customer c ON c.customer_id = o.customer_id
ORDER BY o.ordered_on DESC, o.order_id DESC;
~~~

Each order is paired with its customer.

### Example B: Every category, including empty categories

~~~sql
SELECT c.category_id, c.category_name, p.product_name
FROM category c
LEFT JOIN product p ON p.category_id = c.category_id
ORDER BY c.category_name, p.product_name;
~~~

Categories without products remain in the result, with NULL product values.

### Example C: Count children including zero

~~~sql
SELECT c.category_id, c.category_name, COUNT(p.product_id) AS product_count
FROM category c
LEFT JOIN product p ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name;
~~~

COUNT(p.product_id) counts matching products and yields zero for an empty category. COUNT(*) would count the preserved category row and could misleadingly return one.

## Exercises with answers

### 1. What rows does INNER JOIN return?

**Answer:** Rows with matching values on both sides of its join condition.

### 2. What does LEFT JOIN do when there is no right-side match?

**Answer:** It keeps the left row and fills right-side columns with NULL.

### 3. Why can a student's name appear several times after joining enrollments?

**Answer:** One student can have multiple enrollment rows, producing one result row per matching pair.

### 4. Why can a WHERE condition on the right table remove unmatched rows from a left join?

**Answer:** The unmatched right columns are NULL, and the WHERE condition may evaluate to false or unknown.

### 5. What is a cross join?

**Answer:** Every row from one side paired with every row from the other side.

### 6. Why use aliases in a self join?

**Answer:** The same table appears twice, and aliases identify each role, such as employee and manager.

### 7. Which count is useful for zero child rows after a left join?

**Answer:** COUNT of a non-nullable child key, such as COUNT(product_id), because unmatched rows contribute zero.

## Coding challenge: Report all departments and staff

Write a query showing every department name and its staff members, including departments with no staff. Then write a summary query with one row per department and staff count.

### Solution

~~~sql
SELECT d.department_id, d.department_name,
       s.staff_id, s.full_name
FROM department d
LEFT JOIN staff s ON s.department_id = d.department_id
ORDER BY d.department_name, s.full_name, s.staff_id;
~~~

~~~sql
SELECT d.department_id, d.department_name,
       COUNT(s.staff_id) AS staff_count
FROM department d
LEFT JOIN staff s ON s.department_id = d.department_id
GROUP BY d.department_id, d.department_name
ORDER BY d.department_name;
~~~

The left join preserves departments with no staff. Counting the staff primary key returns zero for those departments.

## Chapter recap

- Joins combine related rows through a matching condition.
- INNER JOIN returns matching pairs; LEFT JOIN preserves every left-side row.
- One-to-many joins naturally repeat parent values.
- Conditions in ON define matches; WHERE filters the resulting rows.
- Aliases clarify queries, especially self joins and repeated column names.
- Use explicit join conditions to prevent accidental cartesian products.
