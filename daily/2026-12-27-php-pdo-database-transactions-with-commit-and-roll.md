# PHP PDO Database Transactions

Transactions ensure data integrity by grouping multiple SQL operations into a single unit of work. If any operation fails, you can roll back the changes to restore the database to its previous state.

```php
<?php
$dsn = 'mysql:host=localhost;dbname=test_db';
$pdo = new PDO($dsn, 'username', 'password');

try {
    // 1. Begin the transaction
    $pdo->beginTransaction();

    // 2. Perform multiple database operations
    $pdo->exec("UPDATE accounts SET balance = balance - 100 WHERE id = 1");
    $pdo->exec("UPDATE accounts SET balance = balance + 100 WHERE id = 2");

    // 3. Commit the transaction if all operations succeed
    $pdo->commit();
    echo "Transfer successful.";

} catch (Exception $e) {
    // 4. Roll back changes if any error occurs
    $pdo->rollBack();
    echo "Transaction failed: " . $e->getMessage();
}
```

## Key takeaways
* **Atomicity:** Ensures all statements are executed or none are, preventing partial data updates.
* **beginTransaction():** Turns off auto-commit mode to start the transaction block.
* **commit():** Persists all changes to the database permanently.
* **rollBack():** Reverts the database to its original state if an exception is caught.
