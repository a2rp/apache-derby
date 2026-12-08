# Chapter 062 - Project: Build a JDBC Inventory Application

## What you will build

Create a small inventory application that stores products and stock movements. The project practices table design, prepared statements, transactions, generated keys, aggregates, and safe updates when multiple users may change stock.

The database will keep a current quantity on each product and a separate movement history. A current quantity makes the common stock screen fast. A movement history explains how that quantity changed.

## 1. Plan the rules

Our example has these rules:

- Every product has a unique SKU, a name, a price, and a current quantity.
- Receiving goods increases quantity.
- Selling goods decreases quantity only when enough stock exists.
- Every successful receipt or sale creates one movement row.
- A sale and its history row either both succeed or both fail.
- Prices cannot be negative, and quantity cannot be negative.

Use integer quantity because this sample counts whole units. For items sold by weight, choose a suitable decimal quantity and define its scale deliberately.

## 2. Create the schema

~~~sql
CREATE TABLE product (
    product_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku VARCHAR(32) NOT NULL,
    product_name VARCHAR(120) NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    quantity_on_hand INT NOT NULL DEFAULT 0,
    CONSTRAINT product_sku_unique UNIQUE (sku),
    CONSTRAINT product_price_valid CHECK (unit_price >= 0),
    CONSTRAINT product_quantity_valid CHECK (quantity_on_hand >= 0)
);

CREATE TABLE stock_movement (
    movement_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id INT NOT NULL,
    movement_type VARCHAR(10) NOT NULL,
    quantity_change INT NOT NULL,
    moved_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    note VARCHAR(200),
    CONSTRAINT movement_product_fk FOREIGN KEY (product_id)
        REFERENCES product (product_id),
    CONSTRAINT movement_type_valid CHECK (
        movement_type IN ('RECEIPT', 'SALE', 'ADJUSTMENT')
    ),
    CONSTRAINT movement_quantity_nonzero CHECK (quantity_change <> 0)
);

CREATE INDEX stock_movement_product_time_idx
    ON stock_movement (product_id, moved_at);
~~~

A receipt uses a positive quantity change. A sale uses a negative quantity change. An adjustment can be positive or negative, but the application should require a reason. The product check remains the final protection against a negative current quantity.

## 3. Add products and inspect them

~~~sql
INSERT INTO product (sku, product_name, unit_price, quantity_on_hand)
VALUES ('MUG-BLUE', 'Blue mug', 8.50, 12);

INSERT INTO product (sku, product_name, unit_price, quantity_on_hand)
VALUES ('NOTE-A5', 'A5 notebook', 3.25, 30);

SELECT product_id, sku, product_name, unit_price, quantity_on_hand
FROM product
ORDER BY sku;
~~~

The table assigns product IDs. In a Java application, request generated keys after inserting a product rather than assuming the first ID is 1.

## 4. Receive stock

Receiving 5 mugs changes the quantity and records an audit row. Both actions belong in one transaction.

~~~java
static void receiveStock(Connection connection,
                         int productId,
                         int amount,
                         String note) throws SQLException {
    if (amount <= 0) {
        throw new IllegalArgumentException("Receipt amount must be positive");
    }

    boolean previousAutoCommit = connection.getAutoCommit();
    connection.setAutoCommit(false);
    try {
        String updateSql =
            "UPDATE product SET quantity_on_hand = quantity_on_hand + ? " +
            "WHERE product_id = ?";
        int changed;
        try (PreparedStatement update = connection.prepareStatement(updateSql)) {
            update.setInt(1, amount);
            update.setInt(2, productId);
            changed = update.executeUpdate();
        }
        if (changed != 1) {
            throw new SQLException("Product was not found");
        }

        String historySql =
            "INSERT INTO stock_movement " +
            "(product_id, movement_type, quantity_change, note) " +
            "VALUES (?, 'RECEIPT', ?, ?)";
        try (PreparedStatement history = connection.prepareStatement(historySql)) {
            history.setInt(1, productId);
            history.setInt(2, amount);
            history.setString(3, note);
            history.executeUpdate();
        }
        connection.commit();
    } catch (SQLException | RuntimeException error) {
        try {
            connection.rollback();
        } catch (SQLException rollbackError) {
            error.addSuppressed(rollbackError);
        }
        throw error;
    } finally {
        connection.setAutoCommit(previousAutoCommit);
    }
}
~~~

If the product does not exist, no movement is inserted. If the history insert fails, the quantity update is rolled back. Validate user input before starting the transaction.

## 5. Sell stock without going below zero

Do not read a quantity, decide in Java that stock is sufficient, then update later. Another transaction could sell the last item between those steps. Use one conditional update:

~~~sql
UPDATE product
SET quantity_on_hand = quantity_on_hand - 2
WHERE product_id = 1 AND quantity_on_hand >= 2;
~~~

Check the update count. One changed row means the sale was accepted. Zero means either the product does not exist or it has fewer than two units. The check constraint also prevents negative quantities if some other code path is incorrect.

A full sale operation makes the conditional update and history insert atomic:

~~~java
static boolean sellStock(Connection connection,
                         int productId,
                         int amount) throws SQLException {
    if (amount <= 0) {
        throw new IllegalArgumentException("Sale amount must be positive");
    }

    boolean previousAutoCommit = connection.getAutoCommit();
    connection.setAutoCommit(false);
    try {
        String updateSql =
            "UPDATE product SET quantity_on_hand = quantity_on_hand - ? " +
            "WHERE product_id = ? AND quantity_on_hand >= ?";
        int changed;
        try (PreparedStatement update = connection.prepareStatement(updateSql)) {
            update.setInt(1, amount);
            update.setInt(2, productId);
            update.setInt(3, amount);
            changed = update.executeUpdate();
        }

        if (changed == 0) {
            connection.rollback();
            return false;
        }

        String historySql =
            "INSERT INTO stock_movement " +
            "(product_id, movement_type, quantity_change) " +
            "VALUES (?, 'SALE', ?)";
        try (PreparedStatement history = connection.prepareStatement(historySql)) {
            history.setInt(1, productId);
            history.setInt(2, -amount);
            history.executeUpdate();
        }
        connection.commit();
        return true;
    } catch (SQLException | RuntimeException error) {
        try {
            connection.rollback();
        } catch (SQLException rollbackError) {
            error.addSuppressed(rollbackError);
        }
        throw error;
    } finally {
        connection.setAutoCommit(previousAutoCommit);
    }
}
~~~

A return value of `false` means there was not enough stock or the product ID did not exist. If the application needs a precise message, query whether the product exists after the conditional update returns zero. Do not assume the product exists.

## 6. Show the low-stock list

~~~sql
SELECT sku, product_name, quantity_on_hand
FROM product
WHERE quantity_on_hand <= 5
ORDER BY quantity_on_hand, sku;
~~~

A threshold should usually be a parameter because different product categories may have different reorder levels:

~~~java
static List<String> lowStock(Connection connection, int threshold)
        throws SQLException {
    String sql =
        "SELECT sku, product_name, quantity_on_hand " +
        "FROM product WHERE quantity_on_hand <= ? " +
        "ORDER BY quantity_on_hand, sku";
    List<String> rows = new ArrayList<>();

    try (PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setInt(1, threshold);
        try (ResultSet result = statement.executeQuery()) {
            while (result.next()) {
                rows.add(result.getString("sku") + " | "
                        + result.getString("product_name") + " | "
                        + result.getInt("quantity_on_hand"));
            }
        }
    }
    return rows;
}
~~~

## 7. Read stock movement history

~~~sql
SELECT p.sku, m.movement_type, m.quantity_change, m.moved_at, m.note
FROM stock_movement m
JOIN product p ON p.product_id = m.product_id
WHERE p.sku = 'MUG-BLUE'
ORDER BY m.moved_at, m.movement_id;
~~~

Including `movement_id` as a second sort key makes the result order stable when two movements have the same timestamp. The history explains the changes; it does not by itself guarantee that its sum matches the current quantity if data was loaded without movement rows. For a new system, define a migration and opening-balance process.

## 8. Calculate stock value

~~~sql
SELECT SUM(unit_price * quantity_on_hand) AS inventory_value
FROM product;
~~~

The result is a decimal because price is decimal. If the product table is empty, `SUM` returns `NULL`. An application can display “no inventory” or use `COALESCE` if zero is the intended presentation:

~~~sql
SELECT COALESCE(SUM(unit_price * quantity_on_hand), 0)
       AS inventory_value
FROM product;
~~~

## 9. Update a price safely

~~~java
static boolean changePrice(Connection connection,
                           String sku,
                           BigDecimal newPrice) throws SQLException {
    if (newPrice == null || newPrice.signum() < 0) {
        throw new IllegalArgumentException("Price must be zero or greater");
    }

    String sql = "UPDATE product SET unit_price = ? WHERE sku = ?";
    try (PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setBigDecimal(1, newPrice);
        statement.setString(2, sku);
        return statement.executeUpdate() == 1;
    }
}
~~~

Use `BigDecimal` for money rather than binary floating point. The database check constraint protects against a negative value even if the application validation is missing.

## 10. Verify the application

Test these behaviors against a disposable database:

- Add two products with different SKUs and list them in SKU order.
- Add a duplicate SKU. Confirm Derby rejects it.
- Receive stock. Confirm quantity and one history row both change.
- Try a receipt for an unknown product. Confirm no history row is created.
- Sell fewer units than are available. Confirm quantity decreases and one negative movement appears.
- Sell exactly the remaining quantity. Confirm quantity becomes zero.
- Sell more than available. Confirm the operation reports failure and inserts no history row.
- Pass zero or a negative sale amount. Confirm the application rejects it before SQL runs.
- Force a failure while writing movement history. Confirm the quantity update rolls back.
- Search for a low-stock threshold and confirm boundary values are included.
- Calculate inventory value when products exist and when the table is empty.

## Exercises with answers

### 1. Why store both current quantity and stock movement history?

**Answer:** Current quantity makes normal stock lookups simple and fast. Movement history provides an audit trail explaining receipts, sales, and adjustments. Both must be updated together.

### 2. Why is the sale update conditional on `quantity_on_hand >= amount`?

**Answer:** It checks and decrements in a single database statement. Two concurrent sales cannot both rely on the same stale quantity read in Java.

### 3. Why must quantity update and history insert use one transaction?

**Answer:** If only one succeeds, current stock and its audit record disagree. A transaction commits both or rolls both back.

### 4. What does a sale update count of zero tell us?

**Answer:** No product row satisfied the identifier and sufficient-stock conditions. The product may be missing or the requested amount may exceed available stock.

### 5. Why use DECIMAL and BigDecimal for a price?

**Answer:** Decimal arithmetic represents fixed decimal precision more predictably for money. Binary floating-point values can contain rounding differences.

### 6. What does SUM return when there are no product rows?

**Answer:** It returns `NULL`. Use `COALESCE(SUM(...), 0)` when the application wants an empty inventory total displayed as zero.

### 7. Why include movement ID in the history sort order?

**Answer:** Multiple movements may share a timestamp. The ID provides a deterministic tie-breaker.

## Coding challenge: Find products needing reorder

Implement a JDBC method that returns each SKU and quantity for products at or below a supplied threshold. Use a prepared statement, sort by quantity and SKU, close resources, and return an empty list if no products match.

### Solution

~~~java
static List<String> productsToReorder(Connection connection, int threshold)
        throws SQLException {
    if (threshold < 0) {
        throw new IllegalArgumentException("Threshold cannot be negative");
    }

    String sql =
        "SELECT sku, quantity_on_hand " +
        "FROM product " +
        "WHERE quantity_on_hand <= ? " +
        "ORDER BY quantity_on_hand, sku";
    List<String> products = new ArrayList<>();

    try (PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setInt(1, threshold);
        try (ResultSet rows = statement.executeQuery()) {
            while (rows.next()) {
                products.add(rows.getString("sku") + ": "
                        + rows.getInt("quantity_on_hand"));
            }
        }
    }
    return products;
}
~~~

For threshold 5, a product with quantity 5 is included because the condition is `<=`. A negative threshold is rejected by the method before preparing SQL.

## Chapter recap

- Product constraints protect SKU, price, and quantity rules.
- Stock movements provide a history for every successful quantity change.
- A conditional update prevents selling more than the current stock.
- Transactions keep the quantity and movement record consistent.
- Use prepared statements for input values, `BigDecimal` for money, and test failure paths.
