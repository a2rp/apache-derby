# Chapter 060 - Project: Build a Library Catalog

## What you will build

Create a small library database that stores books, members, and loans. The project practices schema design, constraints, joins, filters, transactions, and JDBC repository methods.

## 1. Define the requirements

The application should:

- Add and list books.
- Add and list members.
- Record a book loan.
- Record a return.
- List overdue, currently unreturned loans.
- Prevent invalid references and dates.

## 2. Create the schema

~~~sql
CREATE TABLE member (
    member_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(254) NOT NULL,
    CONSTRAINT member_email_unique UNIQUE (email)
);

CREATE TABLE book (
    book_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(160) NOT NULL,
    author_name VARCHAR(100) NOT NULL,
    available BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE loan (
    loan_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    member_id INT NOT NULL,
    book_id INT NOT NULL,
    checked_out_on DATE NOT NULL,
    due_on DATE NOT NULL,
    returned_on DATE,
    CONSTRAINT loan_member_fk FOREIGN KEY (member_id)
        REFERENCES member (member_id),
    CONSTRAINT loan_book_fk FOREIGN KEY (book_id)
        REFERENCES book (book_id),
    CONSTRAINT loan_due_valid CHECK (due_on >= checked_out_on),
    CONSTRAINT loan_return_valid CHECK (
        returned_on IS NULL OR returned_on >= checked_out_on
    )
);
~~~

The foreign keys prevent a loan for a member or book that does not exist. The date rules keep the loan timeline valid.

## 3. Add sample records

~~~sql
INSERT INTO member (full_name, email)
VALUES ('Mina Shah', 'mina@example.test');

INSERT INTO book (title, author_name)
VALUES ('River Atlas', 'A. North');

INSERT INTO book (title, author_name)
VALUES ('Small Systems', 'J. Chen');
~~~

Identity values are generated. Query them rather than assuming the first generated value will always be 1.

## 4. List books

~~~sql
SELECT book_id, title, author_name
FROM book
WHERE available = TRUE
ORDER BY title, book_id;
~~~

A stable order makes the result predictable. Use a prepared statement when the query has parameters.

## 5. Start a loan transaction

A checkout needs to confirm that the book is available, insert a loan, and mark the book unavailable. Those changes belong in one transaction.

~~~java
connection.setAutoCommit(false);
try {
    int changed;
    try (PreparedStatement update = connection.prepareStatement(
            "UPDATE book SET available = FALSE " +
            "WHERE book_id = ? AND available = TRUE")) {
        update.setInt(1, bookId);
        changed = update.executeUpdate();
    }

    if (changed != 1) {
        throw new SQLException("Book is missing or already on loan");
    }

    try (PreparedStatement insert = connection.prepareStatement(
            "INSERT INTO loan " +
            "(member_id, book_id, checked_out_on, due_on) " +
            "VALUES (?, ?, ?, ?)")) {
        insert.setInt(1, memberId);
        insert.setInt(2, bookId);
        insert.setDate(3, Date.valueOf(checkoutDate));
        insert.setDate(4, Date.valueOf(dueDate));
        insert.executeUpdate();
    }

    connection.commit();
} catch (SQLException error) {
    connection.rollback();
    throw error;
}
~~~

The conditional update atomically claims the book. If the insert fails, rollback restores the book's availability. A production service should own the transaction and restore the connection's previous auto-commit setting.

## 6. Record a return

Return a loan and mark the book available in one transaction:

~~~sql
UPDATE loan
SET returned_on = CURRENT_DATE
WHERE loan_id = ?
  AND returned_on IS NULL;
~~~

Check that exactly one loan row changed. Then update its book to available and commit both statements. If either step fails, roll back.

## 7. List current loans with names

~~~sql
SELECT l.loan_id, m.full_name, b.title,
       l.checked_out_on, l.due_on
FROM loan l
JOIN member m ON m.member_id = l.member_id
JOIN book b ON b.book_id = l.book_id
WHERE l.returned_on IS NULL
ORDER BY l.due_on, l.loan_id;
~~~

The joins connect the loan to its member and book. The WHERE clause filters out returned loans.

## 8. List overdue loans

~~~sql
SELECT l.loan_id, m.full_name, b.title, l.due_on
FROM loan l
JOIN member m ON m.member_id = l.member_id
JOIN book b ON b.book_id = l.book_id
WHERE l.returned_on IS NULL
  AND l.due_on < CURRENT_DATE
ORDER BY l.due_on, l.loan_id;
~~~

A loan due today is not overdue under this rule. If the library uses a different policy, adjust the date comparison and document it.

## 9. Add indexes for common lookups

~~~sql
CREATE INDEX loan_member_return_idx
ON loan (member_id, returned_on);

CREATE INDEX loan_due_return_idx
ON loan (due_on, returned_on);
~~~

Indexes can help member loan history and overdue searches. Measure on realistic data and avoid duplicate indexes.

## 10. Test the project

- Add two members and two books.
- Loan an available book.
- Try loaning the same book again.
- Return the book.
- Try returning the same loan twice.
- Query current and overdue loans.
- Restart the program and confirm records persist.
- Test a nonexistent member and book ID.

## Exercises with answers

### 1. Why does loan contain both member_id and book_id?

**Answer:** They are foreign keys connecting each loan to the member and book.

### 2. Why mark a book unavailable in the same transaction as inserting a loan?

**Answer:** Both changes represent one checkout action and must commit or roll back together.

### 3. Why use a conditional update with available = TRUE?

**Answer:** It prevents two concurrent requests from successfully claiming the same available book.

### 4. What does returned_on IS NULL mean?

**Answer:** The loan is still open and the book has not been recorded as returned.

### 5. Why check the number of rows updated on return?

**Answer:** Zero rows may mean the loan does not exist or has already been returned.

### 6. Why add an index only after identifying common queries?

**Answer:** Indexes cost storage and add work to inserts, updates, and deletes.

### 7. What should happen if loan insertion fails after the book is marked unavailable?

**Answer:** Roll back the transaction so the book becomes available again.

## Coding challenge: Write the overdue report repository method

Implement a JDBC method that returns overdue loans with member and book names, ordered by due date, and closes every resource.

### Solution

~~~java
static List<String> overdueLoans(Connection connection) throws SQLException {
    String sql =
        "SELECT l.loan_id, m.full_name, b.title, l.due_on " +
        "FROM loan l " +
        "JOIN member m ON m.member_id = l.member_id " +
        "JOIN book b ON b.book_id = l.book_id " +
        "WHERE l.returned_on IS NULL AND l.due_on < CURRENT_DATE " +
        "ORDER BY l.due_on, l.loan_id";

    List<String> result = new ArrayList<>();
    try (PreparedStatement statement = connection.prepareStatement(sql);
         ResultSet rows = statement.executeQuery()) {
        while (rows.next()) {
            result.add(rows.getInt("loan_id") + " | "
                    + rows.getString("full_name") + " | "
                    + rows.getString("title") + " | "
                    + rows.getDate("due_on"));
        }
    }
    return result;
}
~~~

The method filters open overdue loans, joins names, imposes a stable order, and returns mapped strings rather than leaking a ResultSet.

## Chapter recap

- The library schema uses primary keys, foreign keys, checks, and unique rules.
- Checkout and return operations must update related rows transactionally.
- Conditional updates help prevent concurrent duplicate checkouts.
- Joins produce useful member and book reports.
- Test duplicate actions, invalid identifiers, persistence, and overdue rules.
