# Chapter 041 - Create and Call Stored Procedures

## What you will learn

- Understand what a stored procedure is.
- Create a Java stored procedure in Derby.
- Declare SQL parameters and the Java method signature.
- Call a procedure from SQL and JDBC.
- Apply privileges and keep procedure logic safe.

## 1. What is a stored procedure?

A stored procedure is a named routine stored in the database catalog and invoked with CALL. Derby procedures are implemented as Java methods. They are useful for reusable database operations and some administrative tasks.

A procedure is different from a function: a procedure is invoked with CALL and can perform actions or return output parameters and result sets. A function is used as an expression and returns a value.

## 2. Write a Java method

A Java stored procedure method must be public and static. The SQL argument types must match the Java method argument types expected by Derby.

This simple method counts products and returns the count through an OUT parameter:

~~~java
package example;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public final class ProductProcedures {
    private ProductProcedures() {}

    public static void countProducts(int[] total) throws SQLException {
        try (Connection connection =
                     DriverManager.getConnection("jdbc:default:connection");
             Statement statement = connection.createStatement();
             ResultSet rows = statement.executeQuery(
                     "SELECT COUNT(*) FROM product")) {
            rows.next();
            total[0] = rows.getInt(1);
        }
    }
}
~~~

The special default connection refers to the connection already executing the procedure. The one-element array is used for an OUT parameter in the Java parameter convention.

## 3. Declare the procedure in SQL

~~~sql
CREATE PROCEDURE count_products (OUT total INT)
LANGUAGE JAVA
PARAMETER STYLE JAVA
READS SQL DATA
EXTERNAL NAME 'example.ProductProcedures.countProducts';
~~~

EXTERNAL NAME contains the Java class and method. The class must be available to the Derby engine using the class-loading mechanism for the installed release and deployment mode.

The procedure declares READS SQL DATA because the example only reads. Use MODIFIES SQL DATA when the routine changes tables. The declared data access level should match what the method actually does.

## 4. Call the procedure from ij

~~~sql
CALL count_products(?);
~~~

In an interactive SQL tool, use its supported syntax to register and read an OUT parameter, or call the procedure from JDBC where output binding is explicit.

## 5. Call a procedure from JDBC

~~~java
try (CallableStatement call =
         connection.prepareCall("CALL count_products(?)")) {
    call.registerOutParameter(1, Types.INTEGER);
    call.execute();
    int total = call.getInt(1);
    System.out.println("Products: " + total);
}
~~~

OUT parameters must be registered before execution. Use a setter for IN parameters and a registerOutParameter call for OUT parameters.

## 6. A procedure that modifies data

~~~java
public static void updatePrice(int productId, BigDecimal price)
        throws SQLException {
    try (Connection connection =
                 DriverManager.getConnection("jdbc:default:connection");
         PreparedStatement statement = connection.prepareStatement(
                 "UPDATE product SET price = ? WHERE product_id = ?")) {
        statement.setBigDecimal(1, price);
        statement.setInt(2, productId);
        statement.executeUpdate();
    }
}
~~~

Declare it with matching input parameters and MODIFIES SQL DATA:

~~~sql
CREATE PROCEDURE update_product_price (IN product_id INT, IN new_price DECIMAL(9, 2))
LANGUAGE JAVA
PARAMETER STYLE JAVA
MODIFIES SQL DATA
EXTERNAL NAME 'example.ProductProcedures.updatePrice';
~~~

The called Java method participates in the context of the invoking connection. Do not commit or close the default connection inside the procedure. The caller controls the surrounding transaction.

## 7. Return result sets

A procedure can return dynamic result sets. Its declaration specifies the maximum number, and the Java method accepts one-element ResultSet arrays after its declared parameters.

~~~sql
CREATE PROCEDURE list_products ()
DYNAMIC RESULT SETS 1
LANGUAGE JAVA
PARAMETER STYLE JAVA
READS SQL DATA
EXTERNAL NAME 'example.ProductProcedures.listProducts';
~~~

The Java method opens a query ResultSet and leaves it open for Derby to return to the caller. Result-set ownership and closing behavior must follow Derby's stored procedure rules. Use the caller's CallableStatement and read returned results with getResultSet and getMoreResults.

Dynamic result sets require careful resource handling and should be tested in the exact embedded or server deployment configuration.

## 8. Install and load routine classes

The Java class must be visible to the Derby engine. In embedded mode, the engine and application may share a classpath, but deployment and security policies matter. In Network Server mode, the class must be available to the server process, not merely to the remote client.

Package routine classes with the server or install them using the supported Derby classpath/JAR deployment mechanism for that release. Restart or reload as required by the chosen mechanism. Test procedure creation and invocation after deployment.

## 9. Security and privileges

A user needs EXECUTE permission to call a procedure. Grant only the required privileges. Procedures that run with elevated rights or access external resources need a careful security review.

Validate parameters, use prepared statements within Java code, and do not expose arbitrary SQL execution through a procedure.

## 10. Common errors

- External method not found: class name, method name, signature, or classpath is incorrect.
- Argument mismatch: SQL parameter types and Java method parameters do not align.
- Procedure not found: schema or current schema is wrong.
- Data access declaration mismatch: routine reads or writes more data than declared.
- Permission error: user lacks EXECUTE or table privileges.
- Default connection error: method was run outside Derby's procedure context.

## Worked examples

### Example A: Count rows

Call count_products and read its OUT integer. The query executes inside the procedure's database context.

### Example B: Update one product

Call update_product_price with a product ID and DECIMAL value. The caller can wrap the CALL in a transaction and roll back if another related operation fails.

### Example C: Return a product list

Declare a dynamic result set, execute a SELECT in Java, and return the open ResultSet through the procedure's result-set array parameter. The JDBC caller reads it as a normal query result.

## Exercises with answers

### 1. How are Derby Java stored procedures implemented?

**Answer:** As public static Java methods declared through CREATE PROCEDURE.

### 2. Which SQL command invokes a stored procedure?

**Answer:** CALL.

### 3. How does JDBC bind an OUT parameter?

**Answer:** Call registerOutParameter before executing the CallableStatement, then read it with a getter.

### 4. What does jdbc:default:connection refer to inside a procedure?

**Answer:** The database connection that invoked the procedure.

### 5. Should the procedure commit the default connection?

**Answer:** No. The caller controls the transaction.

### 6. Where must procedure classes be available in Network Server mode?

**Answer:** To the server process that runs the Derby engine, not only to the remote client.

### 7. What does DYNAMIC RESULT SETS declare?

**Answer:** An upper bound on the number of result sets the procedure can return.

## Coding challenge: Create a product count procedure

Write the Java method, SQL declaration, and JDBC caller for a procedure that returns the number of rows in PRODUCT.

### Solution

Java method:

~~~java
public static void countProducts(int[] total) throws SQLException {
    try (Connection connection =
                 DriverManager.getConnection("jdbc:default:connection");
         Statement statement = connection.createStatement();
         ResultSet rows = statement.executeQuery(
                 "SELECT COUNT(*) FROM product")) {
        rows.next();
        total[0] = rows.getInt(1);
    }
}
~~~

SQL declaration:

~~~sql
CREATE PROCEDURE count_products (OUT total INT)
LANGUAGE JAVA
PARAMETER STYLE JAVA
READS SQL DATA
EXTERNAL NAME 'example.ProductProcedures.countProducts';
~~~

JDBC caller:

~~~java
try (CallableStatement call =
         connection.prepareCall("CALL count_products(?)")) {
    call.registerOutParameter(1, Types.INTEGER);
    call.execute();
    System.out.println(call.getInt(1));
}
~~~

Compile and deploy the Java class where the Derby engine can load it. The procedure, declaration, and OUT binding must agree on the parameter type and position.

## Chapter recap

- Derby stored procedures are Java methods declared with CREATE PROCEDURE.
- CALL invokes them; CallableStatement handles JDBC input and output parameters.
- Use the default connection from inside the procedure.
- Declare whether the procedure reads or modifies SQL data accurately.
- Dynamic result sets need an explicit declaration and careful resource handling.
- Deploy procedure classes to the Derby engine and grant EXECUTE only where needed.
