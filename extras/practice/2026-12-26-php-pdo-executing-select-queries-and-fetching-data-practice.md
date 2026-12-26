# Practice Exercises: PHP PDO: Executing SELECT Queries and Fetching Data

This section focuses on mastering the retrieval of database records using PDO prepared statements and various fetch modes to handle data efficiently.

### Exercise 1: Fetching a Single Record
**Task:** Retrieve a user's details by their ID using a prepared statement and `fetch(PDO::FETCH_ASSOC)`.

**Starter Code:**
```php
$id = 1;
$stmt = $pdo->prepare("SELECT username, email FROM users WHERE id = ?");
// Write your execute and fetch logic here
```

**Solution:**
```php
$stmt->execute([$id]);
$user = $stmt->fetch(PDO::FETCH_ASSOC);
print_r($user); // Expected: Array ( [username] => 'john_doe', [email] => 'john@example.com' )
```

### Exercise 2: Fetching Multiple Rows
**Task:** Retrieve all products from the `products` table and display them in an HTML list using `fetchAll(PDO::FETCH_OBJ)`.

**Starter Code:**
```php
$stmt = $pdo->query("SELECT name, price FROM products");
$products = // Fetch all records here
```

**Expected Output:**
```php
foreach ($products as $product) {
    echo "<li>{$product->name}: \${$product->price}</li>";
}
```

### Exercise 3: Using a Specific Fetch Column
**Task:** Fetch only the email addresses of all users into a simple one-dimensional array using `FETCH_COLUMN`.

**Starter Code:**
```php
$stmt = $pdo->query("SELECT email FROM users");
// Use fetchAll with the appropriate fetch mode
```

**Solution:**
```php
$emails = $stmt->fetchAll(PDO::FETCH_COLUMN);
// Expected: Array ( [0] => 'user1@test.com', [1] => 'user2@test.com', ... )
```

## Self-Check Checklist
*   Did I use prepared statements (`prepare` + `execute`) for queries containing user-provided variables?
*   Did I choose the correct fetch mode (`FETCH_ASSOC` vs `FETCH_OBJ`) based on how I intend to access the data?
*   Did I handle the case where a query returns no results (e.g., checking if the fetch result is `false`)?
*   Did I call `fetchAll` only when I need to store the entire result set in memory, rather than iterating via `fetch` to save resources?
