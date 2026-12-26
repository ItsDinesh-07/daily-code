# Notes & Interview Tips: PHP PDO: Executing SELECT Queries and Fetching Data

## Common Pitfalls & Anti-Patterns

* **Memory Exhaustion via `fetchAll()` on Large Datasets:** Calling `fetchAll()` on a query that returns thousands of rows loads the entire result set into PHP memory at once, often hitting `memory_limit`.
  * *Fix:* Use `while ($row = $stmt->fetch())` to stream records one at a time, or yield rows using a Generator.
* **Redundant Memory Overhead from `PDO::FETCH_BOTH`:** PDO defaults to `FETCH_BOTH`, returning an array indexed by both column name and 0-indexed column number, doubling the memory usage per row.
  * *Fix:* Explicitly configure `PDO::FETCH_ASSOC` globally on connection initialization via `PDO::ATTR_DEFAULT_FETCH_MODE`.
* **Relying on `$stmt->rowCount()` for SELECT Operations:** In several database drivers (including MySQL with buffered queries disabled or SQLite), `$stmt->rowCount()` returns `0` or undefined behavior for `SELECT` queries according to the PDO specification.
  * *Fix:* Execute a `SELECT COUNT(*)` query to count rows, or evaluate whether `fetch()` returns data.

## Key Interview Questions

### 1. What is the difference between `fetch()` and `fetchAll()`, and when should each be used?
`fetch()` moves the internal pointer and returns a single row from the result set on each call, returning `false` when no rows remain. It is ideal for large datasets to keep memory consumption constant. 

`fetchAll()` executes one fetch loop internally and returns an array containing all remaining rows. It should be used only for small-to-medium datasets where all records are needed simultaneously (e.g., rendering an API response or passing data to a view layer).

### 2. How can PDO directly instantiate and populate custom PHP classes from a query?
Use the `PDO::FETCH_CLASS` fetch mode:

```php
$stmt = $pdo->prepare('SELECT id, name, email FROM users WHERE id = :id');
$stmt->execute(['id' => $id]);
$user = $stmt->fetchObject(User::class); 
// Or: $stmt->setFetchMode(PDO::FETCH_CLASS, User::class);
```

By default, PDO assigns values to object properties *before* invoking the class `__construct()` method. To invoke the constructor first, bitwise-OR the flag with `PDO::FETCH_PROPS_LATE`.

### 3. What is the difference between buffered and unbuffered queries in PDO MySQL?
* **Buffered Queries (Default):** The MySQL client driver transfers the entire result set from the server to PHP memory immediately upon `execute()`. This frees the MySQL server connection for other queries and allows random access / accurate row counts, but increases PHP memory usage.
* **Unbuffered Queries:** The result set remains on the MySQL server; PHP fetches records over the network one-by-one as `fetch()` is called. This prevents PHP memory spikes on massive datasets, but locks the connection from executing any other queries until the full result set is fetched or the statement is closed.

Set via `$pdo->setAttribute(PDO::MYSQL_ATTR_USE_BUFFERED_QUERY, false);`.

## Best Practices Summary

* Set `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` and `PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC` during PDO instantiation.
* Use prepared statements (`$stmt = $pdo->prepare(...)`) with bound parameters to prevent SQL injection, rather than interpolating variables into `$pdo->query()`.
* Take advantage of specialized fetch modes like `PDO::FETCH_KEY_PAIR` (maps a 2-column query to a key-value array) and `PDO::FETCH_COLUMN` (fetches a flat 1D array of a single column).
* Use `fetchColumn()` when retrieving a single scalar value (e.g., `SELECT COUNT(*)`).
* Wrap large-volume processing inside PHP Generators (`yield $stmt->fetch()`) to decouple data streaming from business logic.
