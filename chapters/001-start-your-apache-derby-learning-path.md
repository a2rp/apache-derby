# Chapter 001: Start Your Apache Derby Learning Path

## What you will learn

By the end of this chapter, you will be able to:

- Explain what this course will teach and how the chapters fit together.
- Recognize the difference between a database, a table, a row, and a column.
- Set up a safe routine for learning SQL and Java database programming.
- Choose a small first project and decide what to practice next.

## Apache Derby in one minute

Apache Derby is a relational database system that can store information in tables and answer questions using SQL. A Java program can work with Derby through JDBC, Java's standard interface for connecting to relational databases. Depending on how an application is arranged, a database can run in the same process as the Java application or be accessed through a separate database server.

You do not need to understand every term yet. The later chapters introduce them one at a time. For now, remember the purpose: store structured information, protect its consistency, and retrieve it when an application needs it.

## A simple picture of database data

Imagine a small library. A book table might look like this:

| book_id | title | author | available |
| --- | --- | --- | --- |
| 1 | The Blue Planet | Mira Sen | true |
| 2 | Little Algorithms | Dev Rao | false |

- A **database** is the organized place that contains related tables and other database objects.
- A **table** stores one kind of thing, such as books or members.
- A **column** describes one property, such as a title or an author.
- A **row** contains the values for one particular book.
- A **primary key** is a value that uniquely identifies a row. Here, `book_id` can serve that purpose.

The same information could be written as SQL:

```sql
CREATE TABLE books (
    book_id INTEGER PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    author VARCHAR(80) NOT NULL,
    available BOOLEAN NOT NULL
);

INSERT INTO books (book_id, title, author, available)
VALUES (1, 'The Blue Planet', 'Mira Sen', TRUE);

SELECT title, author
FROM books
WHERE available = TRUE;
```

The first statement describes the table. The second adds a row. The third asks for the titles and authors of books that are available. Later chapters explain every part of these statements.

## How the learning path is organized

The course has 65 chapters arranged in a practical order:

1. **Foundations and setup:** Learn database ideas, prepare Java and Derby, and use the interactive SQL tool.
2. **SQL and database work:** Create tables, choose types, add constraints, query data, and use transactions.
3. **Java and JDBC:** Connect Java code, execute safe parameterized queries, process results, and handle errors.
4. **Administration and operations:** Explore triggers, import and export, backups, permissions, logs, and performance.
5. **Applications and projects:** Build and test database programs, plan changes, deploy applications, and complete projects.
6. **Review:** Practice with exercises, challenges, a glossary, and a study plan.

The early chapters explain concepts without expecting advanced Java knowledge. When the lessons reach JDBC, basic Java classes, variables, methods, and exception handling will be useful. The course reviews the database-specific parts as they appear.

## Example 1: Turn a real need into stored data

Suppose a school wants to track students. First ask what one row should represent. If one row represents one student, possible columns are:

```text
student_id   identifies the student
full_name    stores the student's name
email        stores a contact address
active       says whether the student is currently enrolled
```

Before writing SQL, decide what makes each student distinct. A student's name is not reliable as an identifier because two students can have the same name. A numeric `student_id` is a better primary key.

## Example 2: Separate different kinds of things

A store application might need products and orders. Keeping everything in one wide table repeats product details every time someone orders it. A clearer design starts with separate tables:

```text
products: product_id, name, price
orders:   order_id, order_date, customer_id
```

An additional order-items table can connect orders to products:

```text
order_items: order_id, product_id, quantity
```

This course gradually teaches how to connect such tables and retrieve combined information.

## Example 3: Separate the application from the database question

An application can ask a database a focused question:

```sql
SELECT title
FROM books
WHERE book_id = 2;
```

The database returns the matching title. The Java program can then display it, send it to another part of the application, or report that no matching row exists. SQL describes the data operation. Java controls the surrounding application behavior.

## A beginner-friendly study routine

For each chapter:

1. Read the explanation once without trying to memorize every keyword.
2. Copy each code example into a practice file or interactive session.
3. Predict the result before running a query.
4. Change one value and run it again. Notice what changed.
5. Complete the exercises without looking at the solutions first.
6. Compare your result with the solved answer and explain any difference.
7. Keep a small note of errors and how you corrected them.

Use a practice database for experiments. Do not try unfamiliar `UPDATE`, `DELETE`, or schema-changing commands on information you need to keep. A small test table is enough for learning.

## Example 4: Predict a result before running SQL

Given these rows:

| student_id | full_name | active |
| --- | --- | --- |
| 10 | Isha Roy | true |
| 11 | Kabir Das | false |
| 12 | Neel Shah | true |

Consider:

```sql
SELECT full_name
FROM students
WHERE active = TRUE;
```

Read the query in plain language: take the `full_name` value from each row where `active` is true. The result contains `Isha Roy` and `Neel Shah`. Predicting results is a useful habit because it forces you to understand the condition before relying on a tool to show the answer.

## Key ideas

- A relational database organizes related information into tables.
- Columns describe properties. Rows hold individual records.
- A primary key gives each row a stable identity.
- SQL describes data definitions and data operations.
- Java can connect to Derby through JDBC.
- Learn on disposable practice data and test each command in small steps.

## Exercises with solutions

### Exercise 1

A clinic wants to store patients. Suggest four columns and identify a suitable primary key.

**Solution:** `patient_id`, `full_name`, `date_of_birth`, and `phone_number` are possible columns. `patient_id` is a suitable primary key because it can be unique even when two patients share the same name or date of birth.

### Exercise 2

In the `books` table, what is the row, and what is the column, for the value `Mira Sen`?

**Solution:** The row is the record for book 1, `The Blue Planet`. The column is `author`.

### Exercise 3

Why should an application use a parameterized SQL statement for values supplied by a person?

**Solution:** A parameterized statement keeps the SQL structure separate from the supplied value. This prevents the value from accidentally being treated as SQL instructions and helps the database handle the value with the correct type. Prepared statements are covered in detail later.

### Exercise 4

A table uses `email` as its primary key. Name one possible problem.

**Solution:** An email address can change, may be entered incorrectly, or may not be available for every person. A separate generated or assigned identifier is usually more stable. The email can still have a uniqueness rule if the application requires it.

## Coding challenge with solution

### Challenge: Plan a reading list

Design a table for a personal reading list. It must store a unique item number, a title, an author, and whether the book is finished. Write SQL to create the table, add two sample books, and show unfinished titles.

### One solved answer

```sql
CREATE TABLE reading_list (
    item_id INTEGER PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    author VARCHAR(80) NOT NULL,
    finished BOOLEAN NOT NULL
);

INSERT INTO reading_list (item_id, title, author, finished)
VALUES (1, 'The Quiet Garden', 'R. Mehta', TRUE);

INSERT INTO reading_list (item_id, title, author, finished)
VALUES (2, 'Maps for Beginners', 'L. Thomas', FALSE);

SELECT title, author
FROM reading_list
WHERE finished = FALSE;
```

The final query returns `Maps for Beginners` and `L. Thomas`. The identifier is unique, required text fields cannot be missing, and the boolean column records completion status.
