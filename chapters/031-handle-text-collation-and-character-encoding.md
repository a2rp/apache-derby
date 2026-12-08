# Chapter 031 - Handle Text, Collation, and Character Encoding

## What you will learn

- Store text with CHAR, VARCHAR, and large text types.
- Understand how Derby compares and sorts text.
- Choose a database collation when creating a database.
- Preserve Unicode text through JDBC.
- Test case, accent, and locale behavior before deployment.

## 1. Choose a text type

Use CHAR for fixed-width values, VARCHAR for text with a known maximum length, and a large character type for long content.

~~~sql
CREATE TABLE profile (
    profile_id INT PRIMARY KEY,
    country_code CHAR(2) NOT NULL,
    display_name VARCHAR(100) NOT NULL,
    biography CLOB
);
~~~

A country code has a fixed expected width. A display name can vary. A biography may be much longer.

## 2. Character values and Unicode

Java strings represent Unicode text. JDBC drivers transfer character values between Java and Derby using character-aware APIs. Keep text as text rather than converting it to arbitrary byte arrays.

~~~java
try (PreparedStatement statement = connection.prepareStatement(
        "INSERT INTO profile (profile_id, display_name) VALUES (?, ?)")) {
    statement.setInt(1, 1);
    statement.setString(2, "Zoë 李");
    statement.executeUpdate();
}
~~~

The application, driver, terminal, and any import/export file must agree on character encoding. A garbled display can arise at the terminal or file boundary even when the database value is correct.

For text files, choose a well-defined encoding such as UTF-8 and use it consistently when reading and writing. Do not depend on a machine's changing default encoding.

## 3. Collation determines character comparisons

Collation is the rule used to compare and order character values. It affects ORDER BY and comparisons such as equals and LIKE.

Derby's default collation is Unicode codepoint ordering, called UCS_BASIC. This compares characters according to their Unicode codepoint values. The result may differ from the alphabetical order a person expects in a particular language.

Derby also supports territory-based collation. It can provide language-sensitive ordering and comparison behavior.

## 4. Choose collation when creating the database

Collation is selected when the database is created. It is not a routine setting to switch on an existing database.

A simplified creation URL can specify a territory and collation:

~~~text
jdbc:derby:regionalDB;create=true;territory=fr_FR;collation=TERRITORY_BASED
~~~

The exact locale value and supported collation options depend on the Derby release and Java environment. Test with the actual runtime and representative words before creating a production database.

Some Derby releases support collation strengths such as PRIMARY and SECONDARY. Strength changes whether case or accent differences matter. Choose a strength only after testing comparisons, uniqueness, ordering, and LIKE behavior for the application's language requirements.

## 5. Collation changes comparison and uniqueness behavior

With one collation, two text values may compare differently than they do with another. This affects:

- ORDER BY results.
- Equality and range comparisons.
- LIKE matching.
- Unique indexes and constraints on text columns.
- Joins on text keys.

A locale-sensitive comparison may treat strings that differ in case or accents as equivalent, depending on the configured strength. This can affect a UNIQUE rule. Test such behavior before relying on names or labels as unique keys.

## 6. Case normalization is not the same as collation

UPPER and LOWER transform a string. Collation controls how the database compares strings. Applying LOWER in a WHERE condition is not the same as choosing a case-insensitive collation, and it may affect index use.

Choose one consistent search strategy:

- Store a normalized search key alongside display text.
- Use the database's locale collation where its behavior fits.
- Apply a function for small datasets when the performance cost is acceptable.

Always test accents and language-specific characters.

## 7. Trailing spaces and fixed-width text

CHAR values are fixed width and may be padded with spaces. VARCHAR stores varying-length text. Comparisons and padding behavior can surprise learners when values contain trailing spaces.

For human-entered names and descriptions, VARCHAR is usually a better fit. Use CHAR for values that truly have fixed width.

TRIM can remove leading and trailing spaces in a query, but it does not modify stored data unless used in an UPDATE.

## 8. Database locale and application locale

The database collation and the user's display locale are separate concerns. A page can format text or dates according to a user's locale while the database applies its own comparison rules.

Do not assume the operating system locale controls an already created database. Record the database's intended territory and collation in setup documentation.

## 9. Import and export text carefully

When exchanging text with CSV or other files:

1. Decide the encoding, such as UTF-8.
2. Read and write using that encoding explicitly.
3. Preserve delimiters, quotes, and embedded newlines correctly.
4. Validate names with non-ASCII characters after import.
5. Compare row counts and sample values.
6. Test round trips from database to file and back.

A byte sequence decoded using the wrong encoding can become corrupted before Derby receives it.

## Worked examples

### Example A: Store multilingual display names

~~~sql
CREATE TABLE member_name (
    member_id INT PRIMARY KEY,
    display_name VARCHAR(100) NOT NULL
);
~~~

Bind text using PreparedStatement.setString. Test values with accents, non-Latin scripts, and punctuation in the same way users will enter them.

### Example B: Test sorting

~~~sql
SELECT display_name
FROM member_name
ORDER BY display_name;
~~~

Create a test set with uppercase, lowercase, accented, and non-Latin examples. Review the order under the database's configured collation.

### Example C: Test uniqueness behavior

Attempt to insert values that differ only by case or accent into a column with a unique constraint. Confirm whether the configured collation treats them as distinct. Do this in a disposable test database.

## Exercises with answers

### 1. What does collation control?

**Answer:** How character values are compared and sorted.

### 2. What is Derby's default collation called?

**Answer:** UCS_BASIC, which uses Unicode codepoint ordering.

### 3. Can collation be changed like a simple session preference after database creation?

**Answer:** No. Derby chooses database collation at creation, so plan it before creating the database.

### 4. Is database collation the same as a user's display locale?

**Answer:** No. Collation affects database comparisons; display formatting is an application concern.

### 5. Why use VARCHAR for most names?

**Answer:** Names vary in length, so a variable-length type is usually a better fit than a fixed-width CHAR column.

### 6. What can happen when a file is decoded with the wrong encoding?

**Answer:** Text can become garbled before it is inserted into the database.

### 7. Why test uniqueness with accents and case?

**Answer:** Collation strength can affect whether visually similar strings compare as equal and whether a unique constraint accepts both.

## Coding challenge: Build a text-collation test

Create a temporary table of sample labels containing uppercase, lowercase, and accented values. Insert at least four sample values, then write a query that sorts them. Explain what must be decided before relying on that order in production.

### Solution

~~~sql
CREATE TABLE collation_sample (
    sample_id INT PRIMARY KEY,
    label VARCHAR(40) NOT NULL
);

INSERT INTO collation_sample VALUES (1, 'apple');
INSERT INTO collation_sample VALUES (2, 'Banana');
INSERT INTO collation_sample VALUES (3, 'éclair');
INSERT INTO collation_sample VALUES (4, 'Eclair');

SELECT sample_id, label
FROM collation_sample
ORDER BY label, sample_id;
~~~

The observed order depends on the database collation. Before production, decide which languages and case/accent rules matter, create the database with the intended configuration, and test sorting, searching, joins, and unique constraints with representative data.

## Chapter recap

- Choose CHAR, VARCHAR, or a large text type based on the value.
- Use Unicode-aware string APIs and an explicit encoding for text files.
- Collation controls text comparisons and sort order.
- Derby's default collation is UCS_BASIC; territory-based alternatives are selected at database creation.
- Collation can affect search, joins, unique constraints, and ordering.
- Test real multilingual examples before relying on locale-sensitive behavior.
