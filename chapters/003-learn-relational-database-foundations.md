# Chapter 003: Learn Relational Database Foundations

## What you will learn

- Describe tables, rows, columns, and relationships in plain language.
- Choose a primary key and understand what a foreign key connects.
- Model one-to-many and many-to-many relationships.
- Recognize how repeated data can create update, insert, and delete problems.

## Think in tables

A relational database stores information in named tables. Each table focuses on one kind of thing. A `students` table stores students, while a `courses` table stores courses. A row is one instance of that kind of thing. A column records one property shared by every row in the table.

For example:

| student_id | full_name | active |
| --- | --- | --- |
| 101 | Asha Verma | true |
| 102 | Omar Khan | true |

Here, `student_id`, `full_name`, and `active` are columns. The line for Asha is one row. A row is sometimes called a record, and a column is sometimes called a field.

Each column should have a clear meaning. A `price` column should contain a price, not a product name. A `joined_on` column should represent a date, not a sentence. The database can check some of these expectations when a table is defined.

## Primary keys identify rows

A primary key is a column, or a combination of columns, whose value uniquely identifies each row. For a student table, a student number is usually more reliable than a name. Two students may have the same name, and a person's name can change.

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL
);
```

The primary key rule prevents two rows from using the same `student_id`. It also says that a row must have a value for that key. A generated identifier can be useful when the application does not already have a stable business identifier. Later chapters cover Derby identity columns.

## Foreign keys connect tables

A foreign key is a column whose value must match a key in another table. It represents a relationship and helps stop references to records that do not exist.

```sql
CREATE TABLE authors (
    author_id INTEGER PRIMARY KEY,
    author_name VARCHAR(80) NOT NULL
);

CREATE TABLE books (
    book_id INTEGER PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    author_id INTEGER NOT NULL,
    CONSTRAINT fk_books_author
        FOREIGN KEY (author_id)
        REFERENCES authors (author_id)
);
```

An `author_id` in `books` points to an existing row in `authors`. The author name is stored once in the `authors` table instead of being copied into every book row.

## Common relationship shapes

### One-to-one

One row in table A is related to at most one row in table B, and one row in B is related to at most one row in A. For example, a person might have one current library card. Depending on the design, both details may fit in one table, or a separate table can hold details that are optional or access-controlled.

### One-to-many

One row in table A can be related to many rows in table B. Each row in B points back to one row in A. One author can write many books, so `books.author_id` stores the link to an author.

```text
authors (one)  1 ---- many  books
```

The foreign key normally belongs on the many side.

### Many-to-many

Many rows in table A can be related to many rows in table B. A course can have many students, and a student can attend many courses. A third table, often called a junction or link table, stores each pair.

```sql
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

CREATE TABLE enrollments (
    student_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    CONSTRAINT pk_enrollments PRIMARY KEY (student_id, course_id),
    CONSTRAINT fk_enrollment_student
        FOREIGN KEY (student_id) REFERENCES students (student_id),
    CONSTRAINT fk_enrollment_course
        FOREIGN KEY (course_id) REFERENCES courses (course_id)
);
```

The pair `(student_id, course_id)` is a composite primary key. It prevents the same student from being enrolled in the same course twice. The link table can also hold properties of the relationship, such as an enrollment date or grade.

## Why avoid storing everything in one table?

Consider this design:

| student_name | course_name | instructor_name |
| --- | --- | --- |
| Asha Verma | SQL Basics | D. Roy |
| Omar Khan | SQL Basics | D. Roy |
| Asha Verma | Java Intro | M. Das |

The course and instructor details are repeated. Repetition creates risks:

- **Update problem:** If D. Roy's displayed name changes, several rows must be updated. Missing one row leaves conflicting values.
- **Insert problem:** You may be unable to record a new course until at least one student enrolls, even though the course exists independently.
- **Delete problem:** Removing the final student's enrollment could accidentally remove the only copy of the course information.

Separating students, courses, instructors, and enrollments gives each fact a better home. This organization is part of database normalization. Normalization is a way of structuring related tables to reduce avoidable duplication and inconsistent changes. It is a design tool, not a goal of splitting every value into its own table.

## Example 1: Design a small shop

Requirements:

- A customer can place multiple orders.
- An order belongs to one customer.
- An order can contain multiple products.
- A product can appear in multiple orders.

A useful starting design is:

```text
customers(customer_id, customer_name)
orders(order_id, customer_id, order_date)
products(product_id, product_name, unit_price)
order_items(order_id, product_id, quantity)
```

The customer-to-orders relationship is one-to-many. The orders-to-products relationship is many-to-many, represented by `order_items`. Quantity belongs to the order-product pair, not to the product itself, because the amount ordered can differ from order to order.

## Example 2: Choose a stable key

Suppose a table stores books. Which value should identify each row?

```text
Option A: title
Option B: author name
Option C: book_id
```

`book_id` is the strongest general identifier. Titles can repeat, and author names certainly repeat. A business rule might require a certain combination of ISBN and edition to be unique, but a simple stable key keeps relationships easy to express.

## Example 3: Decide where an attribute belongs

An enrollment has a `grade`. Does `grade` belong in `students`, `courses`, or `enrollments`?

It belongs in `enrollments`, because a grade describes one student's participation in one course. The same student can earn different grades in different courses.

## A practical design checklist

Before creating a table, ask:

1. What real-world thing or relationship does one row represent?
2. What columns describe that thing?
3. Which column or column pair uniquely identifies a row?
4. Which facts belong in a different table?
5. Which relationships need foreign keys?
6. Can a required value be missing?
7. Can the same fact be accidentally stored in several places?

Sketching the tables on paper before writing SQL can reveal missing relationships early.

## Key ideas

- Tables hold one kind of entity or relationship.
- Rows represent individual records; columns represent properties.
- Primary keys identify rows. Foreign keys connect rows across tables.
- A junction table represents a many-to-many relationship.
- Avoid storing the same changing fact repeatedly when it can have one authoritative home.
- Put a relationship property, such as a grade, on the relationship it describes.

## Exercises with solutions

### Exercise 1

In a `products` table, identify a possible primary key and three descriptive columns.

**Solution:** `product_id` can be the primary key. Descriptive columns might be `product_name`, `unit_price`, and `in_stock`. Names are not reliable identifiers because two products may share a name.

### Exercise 2

A publisher publishes many books, and each book has one publisher. Which side should contain the foreign key?

**Solution:** The `books` table should contain `publisher_id`, because many book rows can point to one publisher row.

### Exercise 3

A movie has many actors, and an actor can appear in many movies. Name the tables needed to model this relationship.

**Solution:** Use `movies`, `actors`, and a junction table such as `movie_cast`. The junction table can contain `movie_id`, `actor_id`, and relationship details such as the character name.

### Exercise 4

Why is `instructor_phone` usually a poor column for a course table when one instructor teaches several courses?

**Solution:** The phone number would be repeated for every course the instructor teaches. A separate `instructors` table can store the instructor's phone once, while each course refers to the instructor by key.

### Exercise 5

In an `order_items` table, should `quantity` be stored in `products` or in `order_items`?

**Solution:** Store it in `order_items`. A product does not have one universal ordered quantity. Quantity describes how many units of that product were included in a particular order.

## Coding challenge with solution

### Challenge: Model a course registration system

Create three tables: `students`, `courses`, and `registrations`. Give students and courses primary keys. Make registrations connect a student to a course and prevent duplicate registration pairs.

### One solved answer

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL
);

CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

CREATE TABLE registrations (
    student_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    registered_on DATE,
    CONSTRAINT pk_registrations
        PRIMARY KEY (student_id, course_id),
    CONSTRAINT fk_registrations_student
        FOREIGN KEY (student_id) REFERENCES students (student_id),
    CONSTRAINT fk_registrations_course
        FOREIGN KEY (course_id) REFERENCES courses (course_id)
);
```

The composite primary key prevents duplicate pairs. The foreign keys prevent a registration from pointing to a student or course that does not exist. `registered_on` belongs to the registration because it describes when that student joined that particular course.
