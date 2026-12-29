# PHP PDO: Updating and Deleting Records Safely

This example demonstrates how to use PDO prepared statements to securely update and delete records from a database. Using placeholders prevents SQL injection by separating the query structure from the data.

```php
<?php
// Database connection setup
$pdo = new PDO('mysql:host=localhost;dbname=test_db', 'user', 'pass');

// 1. UPDATING a record safely
$sql = "UPDATE users SET email = :email WHERE id = :id";
$stmt = $pdo->prepare($sql);

// Execute with an associative array to bind parameters
$stmt->execute([
    'email' => 'new-email@example.com',
    'id'    => 5
]);
echo "Rows updated: " . $stmt->rowCount();

// 2. DELETING a record safely
$sql = "DELETE FROM users WHERE id = :id";
$stmt = $pdo->prepare($sql);

// Binding parameters prevents SQL injection attacks
$stmt->execute(['id' => 5]);
echo "Rows deleted: " . $stmt->rowCount();
?>
```

## Key takeaways
* **Prepared Statements:** Always use `prepare()` and `execute()` instead of injecting variables directly into strings.
* **Named Placeholders:** Using tokens like `:id` makes code readable and maps cleanly to associative arrays during execution.
* **Security:** This method ensures that user input is treated strictly as data, effectively neutralizing SQL injection risks.
* **rowCount():** Use this method to verify how many database records were actually affected by your operation.
