# PHP PDO: Executing SELECT Queries and Fetching Data

PDO (PHP Data Objects) offers a secure, database-agnostic interface for querying relational databases in PHP. Using prepared statements prevents SQL injection, while methods like `fetch()` and `fetchAll()` provide flexible access to query results as associative arrays, objects, or scalar values.

```php
<?php
try {
    // 1. Connect to an in-memory SQLite database
    $pdo = new PDO('sqlite::memory:');
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    $pdo->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC);

    // Setup sample table and records
    $pdo->exec("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, role TEXT)");
    $pdo->exec("INSERT INTO users (name, role) VALUES ('Alice', 'admin'), ('Bob', 'editor'), ('Charlie', 'admin')");

    // 2. Prepare a SELECT query with a placeholder to prevent SQL injection
    $sql = 'SELECT id, name, role FROM users WHERE role = :role ORDER BY id ASC';
    $stmt = $pdo->prepare($sql);

    // 3. Execute with bound parameters
    $stmt->execute(['role' => 'admin']);

    // 4. Retrieve all matched rows at once into an associative array
    $admins = $stmt->fetchAll();

    echo "Admins (fetchAll):\n";
    foreach ($admins as $user) {
        echo "- ID: {$user['id']}, Name: {$user['name']}\n";
    }

    // 5. Alternatively, fetch row-by-row to save memory on large datasets
    $stmt->execute(['role' => 'editor']);

    echo "\nEditors (fetch loop):\n";
    while ($row = $stmt->fetch()) {
        echo "- ID: {$row['id']}, Name: {$row['name']}\n";
    }
} catch (PDOException $e) {
    echo "Database Error: " . $e->getMessage();
}
```

## Key takeaways

* **Always use prepared statements:** Using `prepare()` alongside parameter binding in `execute()` protects against SQL injection vulnerabilities.
* **`fetchAll()` vs. `fetch()`:** Use `fetchAll()` when retrieving small datasets that fit into memory; use a `while ($row = $stmt->fetch())` loop to process large result sets row-by-row without memory exhaustion.
* **Fetch Modes:** Setting `PDO::FETCH_ASSOC` returns columns indexed by name; other modes like `PDO::FETCH_OBJ` return anonymous objects, and `PDO::FETCH_COLUMN` fetches a single scalar value.
* **Error Handling:** Set `PDO::ATTR_ERRMODE` to `PDO::ERRMODE_EXCEPTION` so failed queries throw catchable `PDOException` instances.
