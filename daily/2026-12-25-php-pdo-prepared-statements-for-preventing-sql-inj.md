# PHP PDO: Prepared Statements for Preventing SQL Injection

Prepared statements separate SQL syntax from untrusted data by pre-compiling the query structure before parameters are inserted. This guarantees that user input is treated strictly as data rather than executable SQL instructions, effectively neutralizing SQL injection attacks.

```php
<?php
// Use an in-memory SQLite database for a self-contained, runnable example
$pdo = new PDO('sqlite::memory:');
$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);

// Disable emulated prepares to use native engine prepared statements
$pdo->setAttribute(PDO::ATTR_EMULATE_PREPARES, false);

// Set up a mock users table
$pdo->exec("CREATE TABLE users (id INTEGER PRIMARY KEY, username TEXT, email TEXT)");
$pdo->exec("INSERT INTO users (username, email) VALUES ('alice', 'alice@example.com'), ('bob', 'bob@example.com')");

// Simulate malicious input intended to extract all rows via SQL injection
$userInput = "' OR '1'='1";

// 1. Prepare: Define query structure using named placeholders (:username)
$sql = 'SELECT id, username, email FROM users WHERE username = :username';
$stmt = $pdo->prepare($sql);

// 2. Bind and Execute: Pass parameters separately from the query logic
$stmt->execute([':username' => $userInput]);

$user = $stmt->fetch(PDO::FETCH_ASSOC);

if ($user) {
    echo "User found: " . $user['username'] . "\n";
} else {
    // Correctly matches nothing because it searches for the literal string: "' OR '1'='1"
    echo "No record found for input: " . $userInput . "\n";
    echo "Injection safely neutralized.\n";
}

// Re-executing the same prepared statement with valid input
$stmt->execute([':username' => 'alice']);
$validUser = $stmt->fetch(PDO::FETCH_ASSOC);
echo "Safely retrieved user: " . $validUser['username'] . " (" . $validUser['email'] . ")\n";
```

## Key takeaways

* **Never concatenate user input:** Avoid embedding variables directly into SQL strings using string concatenation or interpolation.
* **Separation of code and data:** Placeholders (`:name` or `?`) inform the database engine to parse the query blueprint before values are bound.
* **Disable emulation:** Setting `PDO::ATTR_EMULATE_PREPARES => false` forces PDO to use native prepared statements supported by the database engine instead of PHP-level string escaping.
* **Reusability and performance:** A prepared statement can be executed repeatedly with different parameters without needing to re-parse and re-compile the query.
