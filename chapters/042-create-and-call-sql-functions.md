# Chapter 042 - Create and Call SQL Functions

## What you will learn

- Understand the difference between a function and a procedure.
- Declare a Derby function backed by a Java method.
- Use a function inside SELECT and WHERE expressions.
- Match SQL and Java data types.
- Keep functions deterministic, safe, and simple.

## 1. What is a SQL function?

A function takes input values and returns one value. Unlike a procedure invoked with CALL, a function can appear inside an SQL expression.

~~~sql
SELECT product_id, price * 1.08 AS adjusted_price
FROM product;
~~~

Derby functions can be written in SQL or mapped to Java methods, depending on the required behavior and Derby release. This chapter focuses on a Java-backed function.

## 2. Write a Java method

A Java function method is public and static. Its Java arguments and return type must match the SQL function declaration.

~~~java
package example;

public final class PriceFunctions {
    private PriceFunctions() {}

    public static double addTax(double amount) {
        return amount * 1.08;
    }
}
~~~

This method calculates a simple demonstration value. Real tax rules should use exact decimal arithmetic and the correct business policy rather than a floating-point example.

## 3. Declare the function

~~~sql
CREATE FUNCTION add_tax (amount DOUBLE)
RETURNS DOUBLE
PARAMETER STYLE JAVA
NO SQL
LANGUAGE JAVA
EXTERNAL NAME 'example.PriceFunctions.addTax';
~~~

EXTERNAL NAME identifies the class and method. NO SQL declares that this function does not read or modify database data. Use the correct data access declaration for the routine.

For exact money calculations, use DECIMAL/NUMERIC in SQL and BigDecimal in Java, and verify Derby's Java method mapping for the chosen types.

## 4. Call a function in SQL

~~~sql
VALUES add_tax(100.0);
~~~

Use it in a query:

~~~sql
SELECT product_id, add_tax(price) AS price_with_tax
FROM product;
~~~

A function can also be used in filters:

~~~sql
SELECT product_id
FROM product
WHERE add_tax(price) > 50.0;
~~~

Calling a function for every row can affect performance. If an equivalent expression is clearer and faster, use it.

## 5. Match Java and SQL types

SQL data types map to Java types according to Derby's routine argument-matching rules. Primitive Java types cannot represent SQL NULL. Use the corresponding object type when NULL values are possible and verify how Derby maps it.

Examples include integer values mapped to int or Integer, decimal values mapped to BigDecimal, text to String, and booleans to boolean or Boolean. The exact mapping and null handling must match the Derby release and declaration.

## 6. Deterministic functions

A function is deterministic when the same inputs always produce the same output. If that property is true, declare DETERMINISTIC.

~~~sql
CREATE FUNCTION square_value (value INT)
RETURNS INT
DETERMINISTIC
PARAMETER STYLE JAVA
NO SQL
LANGUAGE JAVA
EXTERNAL NAME 'example.MathFunctions.square';
~~~

Do not declare a function deterministic if it reads the current time, random state, mutable external files, or changing database data.

## 7. Data access declarations

A function can declare NO SQL, CONTAINS SQL, READS SQL DATA, or MODIFIES SQL DATA as appropriate for supported syntax and behavior. The declaration communicates what the routine does. A routine that performs undeclared data access can fail.

Prefer NO SQL for a pure calculation. Use READS SQL DATA only when it genuinely queries tables. Avoid functions that modify data as part of a SELECT expression.

## 8. Deploy Java classes to the Derby engine

The function's Java class must be loadable by the Derby engine. In Network Server mode, deploy it to the server process. The remote client does not execute the class on behalf of the engine.

Package and deploy routine code using the supported mechanism for the Derby version and security configuration. Test class loading after deployment.

## 9. Call a function from JDBC

~~~java
String sql = "VALUES add_tax(?)";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setDouble(1, 100.0);
    try (ResultSet result = statement.executeQuery()) {
        if (result.next()) {
            System.out.println(result.getDouble(1));
        }
    }
}
~~~

For exact decimal functions, bind and retrieve BigDecimal values rather than using double.

## 10. Function errors and security

A function may throw an exception that Derby reports as an SQL error. Validate inputs and avoid exposing file access, unrestricted network access, or arbitrary code execution through a user-callable routine.

Grant only the required EXECUTE privilege. Keep functions small and predictable.

## Worked examples

### Example A: Convert a temperature

~~~sql
SELECT fahrenheit_from_celsius(20.0);
~~~

The Java function receives a numeric value and returns a result.

### Example B: Normalize text

A Java method can accept a String and return a normalized String, provided null behavior and Unicode rules are explicit. For simple case conversion or trimming, built-in SQL functions may be easier.

### Example C: Calculate a domain-specific score

Use a deterministic function only if the same inputs always yield the same score. If scoring rules change, version or migrate the function carefully.

## Exercises with answers

### 1. How is a function different from a procedure?

**Answer:** A function returns a value and can be used in an SQL expression. A procedure is invoked with CALL and may perform actions or return output parameters and result sets.

### 2. What does EXTERNAL NAME identify?

**Answer:** The Java class and static method that implement the function.

### 3. When is DETERMINISTIC appropriate?

**Answer:** When the same input arguments always produce the same result.

### 4. Where must a Java function class be available in Network Server mode?

**Answer:** To the Derby Network Server process that executes the function.

### 5. Why should a pure calculation declare NO SQL?

**Answer:** It accurately states that the function does not access database data.

### 6. Why avoid floating point for exact monetary calculations?

**Answer:** Floating-point values are approximate and may introduce rounding differences.

### 7. Can a function that reads current time safely be declared deterministic?

**Answer:** No. The same arguments may produce different results at different times.

## Coding challenge: Create a Celsius-to-Fahrenheit function

Write a Java method and Derby function declaration that convert a Celsius DOUBLE input to Fahrenheit. Then show a SELECT call for 20 degrees.

### Solution

Java method:

~~~java
package example;

public final class TemperatureFunctions {
    private TemperatureFunctions() {}

    public static double fahrenheitFromCelsius(double celsius) {
        return celsius * 9.0 / 5.0 + 32.0;
    }
}
~~~

SQL declaration and call:

~~~sql
CREATE FUNCTION fahrenheit_from_celsius (celsius DOUBLE)
RETURNS DOUBLE
DETERMINISTIC
PARAMETER STYLE JAVA
NO SQL
LANGUAGE JAVA
EXTERNAL NAME 'example.TemperatureFunctions.fahrenheitFromCelsius';

VALUES fahrenheit_from_celsius(20.0);
~~~

The expected result is 68.0. The function is deterministic because the formula always returns the same value for the same input and reads no external state.

## Chapter recap

- Functions return a value and can appear in SQL expressions.
- Derby can map a function declaration to a public static Java method.
- SQL and Java parameter types must match the routine mapping rules.
- Declare determinism and SQL data access accurately.
- Deploy the class where the Derby engine can load it.
- Keep callable functions small, safe, and predictable.
