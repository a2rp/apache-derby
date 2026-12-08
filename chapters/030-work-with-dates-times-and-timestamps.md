# Chapter 030 - Work with Dates, Times, and Timestamps

## What you will learn

- Choose DATE, TIME, or TIMESTAMP for temporal data.
- Insert and query temporal values without ambiguous text.
- Bind dates and timestamps through JDBC.
- Filter a calendar period with correct boundaries.
- Handle NULL values, display formatting, and time-zone decisions.

## 1. Use a temporal type

Store a calendar day as DATE, a time of day as TIME, and a date plus clock time as TIMESTAMP.

~~~sql
CREATE TABLE appointment (
    appointment_id INT PRIMARY KEY,
    appointment_day DATE NOT NULL,
    start_time TIME NOT NULL,
    created_at TIMESTAMP NOT NULL
);
~~~

A timestamp stores a date and a time value. It does not by itself preserve a named time zone such as America/New_York. Decide whether your app stores a local wall-clock time or a normalized instant and document the conversion rule.

## 2. Avoid ambiguous text dates

Text such as '04/05/2026' can mean April 5 or May 4. Typed date values have a clear meaning.

~~~sql
INSERT INTO appointment
    (appointment_id, appointment_day, start_time, created_at)
VALUES
    (1, DATE('2026-04-05'), TIME('09:30:00'),
     TIMESTAMP('2026-04-05 09:30:00'));
~~~

In JDBC code, bind a temporal value instead of concatenating formatted input into SQL.

## 3. Current date and time

Derby provides current date and time values:

~~~sql
VALUES CURRENT_DATE;
VALUES CURRENT_TIME;
VALUES CURRENT_TIMESTAMP;
~~~

A default can populate a creation timestamp:

~~~sql
CREATE TABLE log_entry (
    entry_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    message VARCHAR(300) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
~~~

A value based on current time can differ depending on when the statement runs and how the database is configured. Use the database or application clock consistently for the business rule.

## 4. JDBC binding and reading

Use JDBC temporal classes to bind a value:

~~~java
Date appointmentDate = Date.valueOf(LocalDate.of(2026, 4, 5));
Time appointmentTime = Time.valueOf(LocalTime.of(9, 30));
Timestamp createdAt = Timestamp.valueOf(
        LocalDateTime.of(2026, 4, 5, 9, 30));

try (PreparedStatement statement = connection.prepareStatement(
        "INSERT INTO appointment " +
        "(appointment_id, appointment_day, start_time, created_at) " +
        "VALUES (?, ?, ?, ?)")) {
    statement.setInt(1, 1);
    statement.setDate(2, appointmentDate);
    statement.setTime(3, appointmentTime);
    statement.setTimestamp(4, createdAt);
    statement.executeUpdate();
}
~~~

Newer JDBC APIs also provide typed object binding for Java time types, depending on driver support. Test the driver and runtime combination used by the application.

## 5. Filter a day or month

For a DATE column, equality to a typed date selects one calendar day:

~~~sql
SELECT appointment_id, start_time
FROM appointment
WHERE appointment_day = DATE('2026-04-05');
~~~

For timestamp columns, use a half-open range. Include the start and exclude the next period's start:

~~~sql
SELECT entry_id, created_at
FROM log_entry
WHERE created_at >= TIMESTAMP('2026-04-01 00:00:00')
  AND created_at <  TIMESTAMP('2026-05-01 00:00:00');
~~~

This covers every timestamp in April, regardless of fractional-second precision. It also makes it easier for an index on created_at to support the range condition than wrapping the column in an extraction function.

## 6. Date parts and formatting

Derby provides date/time functions and JDBC date extraction facilities for tasks such as obtaining a year or month. Use the function syntax supported by the exact Derby release in the application.

Formatting is often best handled in Java because it is presentation. Keep the database value typed so it remains sortable and comparable as a date or timestamp.

## 7. Duration and calendar arithmetic

A duration such as "run this process for 24 hours" differs from a calendar rule such as "same local time tomorrow." Daylight-saving changes can make a local day shorter or longer than 24 hours.

For business rules involving months, time zones, or daylight-saving transitions, perform calculations with an explicit temporal API and zone policy. Avoid treating every month as a fixed number of seconds.

## 8. NULL temporal values

A nullable date may mean not yet scheduled. Use IS NULL to find missing values:

~~~sql
SELECT appointment_id
FROM appointment
WHERE completed_at IS NULL;
~~~

Do not compare a date to NULL with equals. Use IS NULL or IS NOT NULL.

## 9. Precision and ordering

Timestamps may have fractional seconds. Comparing a timestamp to the last whole second of a day can miss values with fractions. Half-open intervals avoid this problem.

Sort with ORDER BY when a stable order is needed:

~~~sql
SELECT appointment_id, created_at
FROM log_entry
ORDER BY created_at DESC, entry_id DESC;
~~~

## Worked examples

### Example A: Appointments on one date

~~~sql
SELECT appointment_id, start_time
FROM appointment
WHERE appointment_day = DATE('2026-12-09')
ORDER BY start_time, appointment_id;
~~~

### Example B: Events in a year

~~~sql
SELECT event_id, starts_at
FROM event
WHERE starts_at >= TIMESTAMP('2026-01-01 00:00:00')
  AND starts_at <  TIMESTAMP('2027-01-01 00:00:00')
ORDER BY starts_at;
~~~

The half-open interval includes the entire year without needing to guess the maximum fractional time on December 31.

### Example C: Timestamp parameter

~~~java
String sql = "SELECT entry_id FROM log_entry WHERE created_at >= ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setTimestamp(1, Timestamp.valueOf(start));
    try (ResultSet rows = statement.executeQuery()) {
        while (rows.next()) {
            System.out.println(rows.getLong("entry_id"));
        }
    }
}
~~~

The parameter remains a timestamp instead of formatted text.

## Exercises with answers

### 1. Which type stores a calendar day without a clock time?

**Answer:** DATE.

### 2. Why is text like 04/05/2026 risky?

**Answer:** Its day and month order is ambiguous and text does not behave like a typed date.

### 3. How can a query include every timestamp in a month?

**Answer:** Use a half-open range from the first day at midnight, inclusive, to the next month's first day at midnight, exclusive.

### 4. Why can a timestamp comparison at 23:59:59 miss rows?

**Answer:** Some timestamps include fractional seconds greater than zero after that second.

### 5. Does TIMESTAMP alone record a time-zone name?

**Answer:** No. The application needs a clear time-zone or instant-handling policy.

### 6. How do you find a missing date?

**Answer:** Use IS NULL.

### 7. Why bind dates through JDBC?

**Answer:** It preserves the value as a typed date/time and avoids ambiguous formatting or SQL-string construction.

## Coding challenge: Query a daily schedule

Write JDBC code that receives a LocalDate and lists appointment IDs and start times on that day in chronological order. Bind the date as a JDBC Date.

### Solution

~~~java
static void printDailySchedule(Connection connection, LocalDate day)
        throws SQLException {
    String sql =
        "SELECT appointment_id, start_time " +
        "FROM appointment " +
        "WHERE appointment_day = ? " +
        "ORDER BY start_time, appointment_id";

    try (PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setDate(1, Date.valueOf(day));

        try (ResultSet rows = statement.executeQuery()) {
            while (rows.next()) {
                int id = rows.getInt("appointment_id");
                Time start = rows.getTime("start_time");
                System.out.println(id + " " + start);
            }
        }
    }
}
~~~

The query binds the date as a value, sorts explicitly, and closes JDBC resources. The caller should decide how a date entered by a user is parsed and validated.

## Chapter recap

- Use DATE, TIME, and TIMESTAMP for their temporal meanings.
- Bind typed values with JDBC rather than assembling date strings.
- Use half-open ranges for timestamp periods.
- Fractional seconds make end-of-day boundary guesses unsafe.
- Decide how timestamps relate to time zones and daylight-saving rules.
- Format dates for display without converting the stored value to ambiguous text.
