# Chapter 040 - Use Connection Pools with Derby Applications

## What you will learn

- Understand why server applications pool database connections.
- Use DataSource as the standard connection factory.
- Borrow and return logical connections safely.
- Configure pool size and timeouts thoughtfully.
- Prevent transaction and resource leaks in pooled applications.

## 1. Why pool connections?

Opening a database connection can involve setup work. A connection pool keeps a managed set of physical connections and lends logical connections to requests.

A request borrows a connection, performs a short unit of work, and closes it. With a pool, close usually returns the logical connection to the pool instead of physically shutting down the database connection.

## 2. Use DataSource

JDBC applications commonly request connections from a DataSource:

~~~java
DataSource dataSource = configuredDataSource;

try (Connection connection = dataSource.getConnection()) {
    // Perform a short database operation.
}
~~~

The DataSource is configured by the application server or pool component with the Derby JDBC driver and connection URL. Application code should depend on DataSource rather than create a new DriverManager connection for every request.

## 3. Embedded and Network Client pools

A pool can manage connections to embedded Derby or to a Derby Network Server, depending on the DataSource and driver configuration. In a server application, Network Client mode is often used so the database engine runs in a separate server process.

Only one component should own the embedded engine lifecycle. A request should not shut down Derby after returning its connection to the pool.

## 4. Return connections with close

~~~java
try (Connection connection = dataSource.getConnection();
     PreparedStatement statement = connection.prepareStatement(
             "SELECT product_id, product_name FROM product");
     ResultSet rows = statement.executeQuery()) {
    while (rows.next()) {
        System.out.println(rows.getString("product_name"));
    }
}
~~~

The logical connection is returned when the block closes. Statements and result sets should also be closed before the connection is returned.

Never store a borrowed connection in a long-lived static field or let it escape a request indefinitely.

## 5. Restore connection state

Before returning a connection, finish its transaction and restore settings that your code changed:

- Commit or roll back.
- Restore auto-commit if changed.
- Restore isolation if changed.
- Clear warnings and temporary session settings if the pool does not reset them.
- Close statements and result sets.

A robust pool may reset common state, but application code should not depend on undocumented behavior.

## 6. Pool sizing

A bigger pool is not automatically faster. Too many concurrent database connections can increase lock contention and resource use.

Choose pool size based on:

- Application request concurrency.
- Database capacity.
- Average transaction duration.
- Server thread and memory limits.
- Observed wait time and throughput.

Set a maximum pool size and a borrow timeout. A timeout helps the app fail clearly when all connections are busy instead of waiting forever.

## 7. Validation and stale connections

A pool may validate a connection before lending it or periodically test idle connections. Configure validation according to the pool and Derby driver. Avoid excessively frequent checks that add unnecessary queries.

On connection failure, discard a broken connection rather than returning it as healthy. Follow the pool's documented behavior.

## 8. Transaction boundaries in request code

A request should borrow one connection for its business transaction, perform the required database work, commit or roll back, and return it promptly.

Do not borrow a connection before a slow external API call if the database transaction can start afterward. Holding a connection while waiting ties up limited pool capacity.

## 9. Pooling and shutdown

Application shutdown should stop accepting new work, let requests finish, close the pool, and then shut down an embedded Derby engine if the application owns it. A client connected to a shared Network Server should close its pool, not stop the shared server.

## 10. Common pool problems

- Pool exhaustion: requests hold connections too long or pool capacity is too small.
- Leaked connection: code forgets close or stores a connection globally.
- Dirty state: auto-commit, isolation, or schema settings were not restored.
- Long transactions: locks remain held while the request does unrelated work.
- Wrong driver configuration: the pool and URL use mismatched Derby libraries.
- Shutdown problems: the engine is stopped while pooled connections are still active.

## Worked examples

### Example A: Repository method using a pool

~~~java
Product findProduct(DataSource dataSource, int id) throws SQLException {
    String sql =
        "SELECT product_id, product_name FROM product WHERE product_id = ?";

    try (Connection connection = dataSource.getConnection();
         PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setInt(1, id);

        try (ResultSet rows = statement.executeQuery()) {
            if (!rows.next()) {
                return null;
            }
            return new Product(rows.getInt("product_id"),
                    rows.getString("product_name"));
        }
    }
}
~~~

Closing the connection returns it to the pool.

### Example B: Handle a transaction

Borrow one connection, disable auto-commit, perform the related writes, commit on success, roll back on failure, restore the mode, and then close the connection.

## Exercises with answers

### 1. What does closing a pooled logical connection usually do?

**Answer:** It returns the connection to the pool for reuse.

### 2. Why use DataSource instead of calling DriverManager for every request?

**Answer:** DataSource supports managed connection creation and can be backed by a connection pool.

### 3. Should every request shut down Derby after closing its connection?

**Answer:** No. A request returns its connection. The application or server lifecycle controls database shutdown.

### 4. What can happen if code holds connections too long?

**Answer:** The pool can become exhausted and new requests will wait or time out.

### 5. Why restore auto-commit and isolation?

**Answer:** A pooled connection is reused, so one request's settings must not leak into another request.

### 6. Does increasing the pool size always improve performance?

**Answer:** No. Too many connections can increase contention and resource usage.

### 7. When should the pool close during application shutdown?

**Answer:** After the application stops accepting work and outstanding requests finish.

## Coding challenge: Build a pooled lookup method

Write a method that gets a connection from a DataSource, searches for a product by ID using PreparedStatement, returns a Product object or null, and closes every JDBC resource.

### Solution

~~~java
static Product findProduct(DataSource source, int productId)
        throws SQLException {
    String sql =
        "SELECT product_id, product_name, price " +
        "FROM product WHERE product_id = ?";

    try (Connection connection = source.getConnection();
         PreparedStatement statement = connection.prepareStatement(sql)) {
        statement.setInt(1, productId);

        try (ResultSet rows = statement.executeQuery()) {
            if (!rows.next()) {
                return null;
            }
            return new Product(rows.getInt("product_id"),
                    rows.getString("product_name"),
                    rows.getBigDecimal("price"));
        }
    }
}
~~~

The method owns the borrowed connection for the duration of the query. All resources close automatically, returning the connection to the pool.

## Chapter recap

- DataSource is the standard connection factory for managed applications.
- A pool lends logical connections and reuses physical connections.
- Close each borrowed connection promptly to return it.
- Restore transaction and session state before reuse.
- Size pools based on measured workload and database capacity.
- Close the pool before shutting down an embedded engine owned by the app.
