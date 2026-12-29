# Practice Exercises: PHP PDO: Updating and Deleting Records Safely

Reinforce your ability to modify and remove database records securely using PDO prepared statements, bound parameters, and transaction handling.

---

### Exercise 1: Safe Record Update with Named Parameters

**Task:**  
Write a PHP function `updateUserEmail(PDO $pdo, int $userId, string $newEmail): bool` that safely updates a user's email address using named placeholders. Return `true` if a record was actually updated, and `false` if the user was not found or no change occurred.

**Starter Code:**
```php
function updateUserEmail(PDO $pdo, int $userId, string $newEmail): bool {
    // TODO: Prepare and execute the update statement safely
}
```

**Solution Snippet:**
```php
function updateUserEmail(PDO $pdo, int $userId, string $newEmail): bool {
    $sql = 'UPDATE users SET email = :email WHERE id = :id';
    $stmt = $pdo->prepare($sql);
    $stmt->execute([
        ':email' => $newEmail,
        ':id'    => $userId,
    ]);

    return $stmt->rowCount() > 0;
}
```

---

### Exercise 2: Safe Deletion with Verification

**Task:**  
Write a PHP script that deletes an order by its ID using positional placeholders (`?`), ensuring only orders with a status of `'cancelled'` can be deleted. Output the number of deleted records using `rowCount()`.

**Starter Code:**
```php
$orderId = 42;

// TODO: Prepare the DELETE statement, execute with $orderId, and print the affected rows count
```

**Solution Snippet:**
```php
$sql = 'DELETE FROM orders WHERE id = ? AND status = ?';
$stmt = $pdo->prepare($sql);
$stmt->execute([$orderId, 'cancelled']);

$deletedCount = $stmt->rowCount();
echo "Deleted {$deletedCount} order(s).";
```

---

### Exercise 3: Atomic Multi-Table Update Using Transactions

**Task:**  
Complete the function `deactivateUserAccount(PDO $pdo, int $userId): bool` that deactivates a user account (`status = 'inactive'`) and removes all their active session tokens (`DELETE FROM user_sessions WHERE user_id = :id`) within a transaction. Roll back and rethrow or handle the exception if either operation fails.

**Starter Code:**
```php
function deactivateUserAccount(PDO $pdo, int $userId): bool {
    // TODO: Wrap updates and deletes inside a transaction
}
```

**Solution Snippet:**
```php
function deactivateUserAccount(PDO $pdo, int $userId): bool {
    try {
        $pdo->beginTransaction();

        $updateStmt = $pdo->prepare('UPDATE users SET status = :status WHERE id = :id');
        $updateStmt->execute([':status' => 'inactive', ':id' => $userId]);

        $deleteStmt = $pdo->prepare('DELETE FROM user_sessions WHERE user_id = :id');
        $deleteStmt->execute([':id' => $userId]);

        $pdo->commit();
        return true;
    } catch (PDOException $e) {
        if ($pdo->inTransaction()) {
            $pdo->rollBack();
        }
        error_log($e->getMessage());
        return false;
    }
}
```

---

## Self-Check Checklist

- [ ] All dynamic variables are passed via `prepare()` and `execute()`, never concatenated into SQL strings.
- [ ] Every `UPDATE` and `DELETE` query contains an explicit `WHERE` clause to avoid catastrophic full-table modification.
- [ ] `PDOStatement::rowCount()` is used to verify the actual number of affected rows rather than assuming success solely from `execute()`.
- [ ] Multi-step updates and deletes are wrapped in `beginTransaction()`, `commit()`, and `rollBack()` blocks to maintain data integrity.
