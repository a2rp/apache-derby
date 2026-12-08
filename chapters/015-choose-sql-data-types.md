# Chapter 015 - Choose SQL Data Types

## What you will learn

- Select a SQL type based on the value a column must store.
- Distinguish exact numbers, approximate numbers, text, binary data, and temporal values.
- Choose between CHAR, VARCHAR, and large text types.
- Understand precision, scale, length, and NULL.
- Define a small table with deliberate types.

## 1. Why types matter

A column's type tells Derby what kind of value it can hold and how to compare, store, and calculate with that value. A price should not be stored as arbitrary text. A person's name should not be stored as a floating-point number.

Good types help catch mistakes early. They also make operations meaningful: dates can be ordered as dates, decimal amounts can be added exactly within their declared precision, and text can be searched as text.

## 2. Whole-number types

Use an integer type for counts, identifiers, and values that have no fractional part.

- SMALLINT stores smaller whole numbers.
- INT or INTEGER is a common choice for ordinary counts and identifiers.
- BIGINT is for larger whole-number ranges.

~~~sql
CREATE TABLE stock_item (
    item_id INT PRIMARY KEY,
    quantity SMALLINT NOT NULL,
    lifetime_views BIGINT NOT NULL
);
~~~

Choose a type whose range covers valid values with room to grow. Do not use a tiny type merely because today's sample data is small.

An identifier is often an integer, but it does not have to be. A postal code, for example, is usually text because arithmetic on it is meaningless and leading zeroes can matter.

## 3. Exact and approximate numbers

Use DECIMAL or NUMERIC for exact decimal values such as money, measurements requiring fixed decimal places, and rates stored to a known scale.

~~~sql
CREATE TABLE invoice_line (
    line_id INT PRIMARY KEY,
    unit_price DECIMAL(9, 2) NOT NULL,
    quantity INT NOT NULL
);
~~~

The first number is precision, the total number of digits. The second is scale, the number of digits to the right of the decimal point. DECIMAL(9, 2) can hold up to nine total digits, with two after the decimal point.

REAL and DOUBLE are approximate floating-point types. They are useful for scientific calculations where a wide range matters and tiny rounding differences are acceptable. Binary floating-point cannot represent every decimal fraction exactly, so do not use it for currency totals that must reconcile exactly.

## 4. Text types

- CHAR(n) stores fixed-length character values.
- VARCHAR(n) stores variable-length character values up to a declared maximum.
- Large character types such as CLOB are for long text content.

~~~sql
CREATE TABLE member (
    member_code CHAR(8) NOT NULL,
    display_name VARCHAR(80) NOT NULL,
    biography CLOB
);
~~~

Use CHAR for genuinely fixed-width values. Use VARCHAR for names, email addresses, titles, and other values with varying lengths. Pick a realistic maximum based on your application's rules.

Avoid storing unbounded or very long content in a short VARCHAR. Conversely, do not use a large-object type for every small label; ordinary string columns are easier to query and index.

## 5. Binary data

BINARY and VARBINARY store byte sequences. BLOB stores larger binary content. Examples include hashes, small encoded tokens, or file data.

~~~sql
CREATE TABLE attachment (
    attachment_id INT PRIMARY KEY,
    checksum CHAR(64) NOT NULL,
    content BLOB
);
~~~

A checksum represented as hexadecimal characters is text. A raw checksum byte sequence is binary. Store only what your application needs, and consider storing large files outside the database when that better fits backup, delivery, and size requirements.

## 6. Dates and times

Use temporal types rather than text for calendar and clock values:

- DATE represents a calendar date.
- TIME represents a time of day.
- TIMESTAMP represents a date and time together.

~~~sql
CREATE TABLE appointment (
    appointment_id INT PRIMARY KEY,
    appointment_day DATE NOT NULL,
    start_time TIME NOT NULL,
    created_at TIMESTAMP NOT NULL
);
~~~

Temporal types support comparisons and date calculations. A text value such as '12/05/26' is ambiguous: readers may interpret it as December 5 or May 12. Use typed values and JDBC parameters to avoid formatting ambiguity.

If the application must represent time zones or instants, decide on one consistent representation and document how the application converts values. A plain local timestamp does not by itself identify a time zone.

## 7. Boolean values

BOOLEAN represents a true or false value, and it can also be NULL when unknown or not supplied.

~~~sql
CREATE TABLE task (
    task_id INT PRIMARY KEY,
    completed BOOLEAN NOT NULL
);
~~~

Use a boolean for yes-or-no facts. Do not use text such as 'yes', 'no', 'true', and 'false' when a boolean column expresses the domain more clearly.

## 8. NULL is not a data type

NULL means missing, unknown, or not applicable. It is not the same as zero, an empty string, or false.

~~~sql
CREATE TABLE customer (
    customer_id INT PRIMARY KEY,
    middle_name VARCHAR(40),
    discount_rate DECIMAL(5, 2)
);
~~~

A customer without a known middle name may have NULL in middle_name. A discount rate of zero is a known value and should be stored as 0.00. Use NOT NULL when every valid row must provide the value.

## 9. Defaults and constraints work with types

A default supplies a value when an insert omits a column. It does not replace a type choice or a validation rule.

~~~sql
CREATE TABLE reading (
    reading_id INT PRIMARY KEY,
    measured_value DECIMAL(8, 3) NOT NULL,
    unit_name VARCHAR(12) NOT NULL DEFAULT 'unit'
);
~~~

The type controls representation. NOT NULL requires a value. DEFAULT supplies one if omitted. A CHECK constraint can later enforce a range such as measured_value >= 0.

## 10. Type conversions

Derby may convert compatible types in expressions, but implicit conversions can surprise you. Use explicit CAST when the intended conversion should be clear.

~~~sql
VALUES CAST(42 AS VARCHAR(10));
VALUES CAST('2026-12-09' AS DATE);
~~~

A conversion can fail if the text does not fit the target format or range. Prefer binding a correctly typed value through JDBC instead of building SQL strings from user input.

## 11. A practical type-selection checklist

For each column ask:

1. Is this value a whole number, exact decimal, approximate number, text, bytes, date, time, or yes/no?
2. What valid range or maximum length does the application require?
3. Can the value be absent? If not, declare NOT NULL.
4. Does numeric scale matter? If so, choose DECIMAL precision and scale.
5. Is the value an identifier rather than a quantity? Avoid meaningless arithmetic.
6. Will the type support the comparisons and queries the app needs?
7. Does the type keep enough information, such as leading zeroes or time-zone context?

## Worked examples

### Example A: Money and quantity

Store a unit cost as DECIMAL(8, 2) and the quantity as INT. Calculate the line total using decimal arithmetic. Do not use DOUBLE for currency just because it is convenient.

### Example B: A phone number

Store a phone number as VARCHAR, not BIGINT. It may contain a leading zero, plus sign, or separators, and the app does not add phone numbers together.

### Example C: An optional date

If a registration date may be unknown, allow NULL. If every registration must have a date, use DATE NOT NULL and reject records without one.

### Example D: Product code

Use CHAR(10) only if every valid code has exactly ten characters. If lengths vary up to twenty characters, use VARCHAR(20).

## Exercises with answers

### 1. Which type is a good fit for an invoice amount with two decimal places?

**Answer:** DECIMAL with an appropriate precision and scale, for example DECIMAL(10, 2).

### 2. Why is a phone number usually not an integer?

**Answer:** It is an identifier, not a quantity. Leading zeroes and symbols may matter, and arithmetic is not meaningful.

### 3. What does DECIMAL(8, 3) mean?

**Answer:** Up to eight digits total, with three digits after the decimal point.

### 4. When should you choose VARCHAR instead of CHAR?

**Answer:** When values have varying lengths up to a known maximum, such as names or titles.

### 5. Is NULL the same as zero?

**Answer:** No. Zero is a known numeric value. NULL means a value is missing, unknown, or not applicable.

### 6. Which type is appropriate for a calendar day?

**Answer:** DATE.

### 7. Why might DOUBLE be unsafe for exact currency totals?

**Answer:** It is approximate floating-point storage, so some decimal fractions can have rounding differences.

### 8. Which type fits true-or-false task completion?

**Answer:** BOOLEAN, commonly declared NOT NULL when the answer must always be known.

## Coding challenge: Design a course registration schema

Create a table for course registrations. It needs a generated integer key, a student's email, course code, registration date, optional final score with two decimal places, and an active flag. Choose appropriate types and constraints.

### Solution

~~~sql
CREATE TABLE registration (
    registration_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_email VARCHAR(254) NOT NULL,
    course_code VARCHAR(16) NOT NULL,
    registered_on DATE NOT NULL,
    final_score DECIMAL(5, 2),
    active BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT score_range CHECK (
        final_score IS NULL OR (final_score >= 0 AND final_score <= 100)
    ),
    CONSTRAINT one_registration_per_course
        UNIQUE (student_email, course_code)
);
~~~

The email and course code are text identifiers. The registration date is DATE. The score allows NULL until grading is complete and, when present, is constrained from 0 to 100. The identity column generates a key, and the unique constraint prevents duplicate registrations for the same email and course.

## Chapter recap

- Choose types based on the meaning and valid range of the data.
- Use integer types for whole-number quantities and identifiers.
- Use DECIMAL for exact fixed-scale values and floating-point types for approximate calculations.
- Use CHAR for fixed-width text, VARCHAR for varying text, and large-object types for large content.
- Use DATE, TIME, TIMESTAMP, and BOOLEAN for their corresponding meanings.
- NULL differs from zero, empty text, and false.
- Constraints complement the type by enforcing valid values.
