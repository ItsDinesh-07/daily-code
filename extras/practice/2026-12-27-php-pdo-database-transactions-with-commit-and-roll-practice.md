# Practice Exercises: PHP PDO: Database Transactions with Commit and Rollback

Practice implementing atomic database operations in PHP PDO using transactions, ensuring data integrity with structured `beginTransaction()`, `commit()`, and `rollBack()` handling.

---

### Exercise 1: Atomic Account-to-Account Fund Transfer

**Problem Task:**  
Complete the bank transfer script so that debiting Account A and crediting Account B occur within a single atomic transaction. If either query fails, roll back all changes and output an error message.

**Starter Code:**
```php
<?php
// Assume $pdo is a configured PDO instance with PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION

function transferFunds(PDO $pdo, int $fromId, int $toId, float $amount): bool {
    // TODO: Begin transaction, execute both updates, commit, and handle rollback on failure.
    
    $debitStmt = $pdo->prepare("UPDATE accounts SET balance = balance - :amount WHERE id = :id");
    $creditStmt = $pdo->prepare("UPDATE accounts SET balance = balance + :amount WHERE id = :id");

    // Execute queries and handle transaction state
}
```

**Solution Snippet:**
```php
function transferFunds(PDO $pdo, int $fromId, int $toId, float $amount): bool {
    try {
        $pdo->beginTransaction();

        $debitStmt = $pdo->prepare("UPDATE accounts SET balance = balance - :amount WHERE id = :id");
        $debitStmt->execute([':amount' => $amount, ':id' => $fromId]);

        $creditStmt = $pdo->prepare("UPDATE accounts SET balance = balance + :amount WHERE id = :id");
        $creditStmt->execute([':amount' => $amount, ':id' => $toId]);

        $pdo->commit();
        return true;
    } catch (Exception $e) {
        if ($pdo->inTransaction()) {
            $pdo->rollBack();
        }
        error_log("Transfer failed: " . $e->getMessage());
        return false;
    }
}
```

---

### Exercise 2: Business Logic Validation and Intentional Rollback

**Problem Task:**  
Process an order by deducting inventory and creating an order record. If available inventory drops below zero after the deduction check, throw a `RuntimeException` to abort the transaction and roll back changes.

**Starter Code:**
```php
<?php
function processOrder(PDO $pdo, int $productId, int $quantity, int $userId): void {
    try {
        $pdo->beginTransaction();

        // 1. Check stock
        $stmt = $pdo->prepare("SELECT stock FROM products WHERE id = :id FOR UPDATE");
        $stmt->execute([':id' => $productId]);
        $currentStock = $stmt->fetchColumn();

        // TODO: Check if $currentStock < $quantity; if so, trigger rollback via Exception

        // 2. Deduct stock and insert order record
        
        $pdo->commit();
    } catch (Exception $e) {
        // TODO: Ensure rollback and rethrow or handle error
    }
}
```

**Solution Snippet:**
```php
    try {
        $pdo->beginTransaction();

        $stmt = $pdo->prepare("SELECT stock FROM products WHERE id = :id FOR UPDATE");
        $stmt->execute([':id' => $productId]);
        $currentStock = $stmt->fetchColumn();

        if ($currentStock === false || $currentStock < $quantity) {
            throw new RuntimeException("Insufficient stock for product ID: {$productId}");
        }

        $updateStock = $pdo->prepare("UPDATE products SET stock = stock - :qty WHERE id = :id");
        $updateStock->execute([':qty' => $quantity, ':id' => $productId]);

        $insertOrder = $pdo->prepare("INSERT INTO orders (user_id, product_id, quantity) VALUES (:user_id, :product_id, :qty)");
        $insertOrder->execute([':user_id' => $userId, ':product_id' => $productId, ':qty' => $quantity]);

        $pdo->commit();
    } catch (Exception $e) {
        if ($pdo->inTransaction()) {
            $pdo->rollBack();
        }
        throw $e;
    }
```

---

### Exercise 3: Multi-Row Insert with Defensive Transaction Checks

**Problem Task:**  
Insert an invoice header and multiple line items. If any line item contains an invalid price (`<= 0`), abort the whole batch. Ensure the script checks `$pdo->inTransaction()` prior to invoking `rollBack()` to prevent `PDOException: There is no active transaction`.

**Starter Code:**
```php
<?php
function createInvoice(PDO $pdo, int $customerId, array $items): int {
    // Each item is ['description' => string, 'price' => float]
    // Return generated invoice ID or throw exception on failure
}
```

**Solution Snippet:**
```php
function createInvoice(PDO $pdo, int $customerId, array $items): int {
    try {
        $pdo->beginTransaction();

        $invStmt = $pdo->prepare("INSERT INTO invoices (customer_id, created_at) VALUES (:cid, NOW())");
        $invStmt->execute([':cid' => $customerId]);
        $invoiceId = (int)$pdo->lastInsertId();

        $itemStmt = $pdo->prepare("INSERT INTO invoice_items (invoice_id, description, price) VALUES (:inv_id, :desc, :price)");

        foreach ($items as $item) {
            if ($item['price'] <= 0) {
                throw new InvalidArgumentException("Item price must be greater than zero.");
            }
            $itemStmt->execute([
                ':inv_id' => $invoiceId,
                ':desc'   => $item['description'],
                ':price'  => $item['price']
            ]);
        }

        $pdo->commit();
        return $invoiceId;
    } catch (Throwable $t) {
        if ($pdo->inTransaction()) {
            $pdo->rollBack();
        }
        throw $t;
    }
}
```

---

## Self-Check Checklist

- [ ] Is `PDO::ATTR_ERRMODE` explicitly set to `PDO::ERRMODE_EXCEPTION` so failed queries throw catchable exceptions?
- [ ] Are database operations wrapped in a `try...catch` block with `beginTransaction()` before the queries and `commit()` at the end?
- [ ] Is `$pdo->inTransaction()` evaluated before calling `$pdo->rollBack()` inside the catch block to avoid secondary exceptions?
- [ ] Are business-rule violations (e.g., negative balance, out of stock) explicitly throwing exceptions to trigger the rollback flow?
