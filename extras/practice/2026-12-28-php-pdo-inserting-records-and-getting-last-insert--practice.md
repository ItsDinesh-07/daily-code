# Practice Exercises: PHP PDO: Inserting Records and Getting Last Insert ID

This section focuses on applying prepared statements to securely insert data into a database and retrieving the auto-incremented primary key of the new record.

### Exercise 1: Basic Insert with Prepared Statements
**Task:** Write a script that inserts a new user into a `users` table (columns: `username`, `email`) and prints the new user's ID.
**Starter Code:**
```php
$pdo = new PDO('mysql:host=localhost;dbname=test', 'user', 'pass');
$stmt = $pdo->prepare("INSERT INTO users (username, email) VALUES (?, ?)");
// Complete the insertion here
```
**Expected Output:** `New user created with ID: 5`

### Exercise 2: Handling Named Parameters
**Task:** Using named parameters (`:name`, `:price`), insert a product into a `products` table. Retrieve and display the ID, or display an error message if the query fails.
**Starter Code:**
```php
$data = ['name' => 'Laptop', 'price' => 999.99];
$sql = "INSERT INTO products (name, price) VALUES (:name, :price)";
// Bind the data and execute
```
**Assertion:** The output should show the generated ID returned by `$pdo->lastInsertId()`.

### Exercise 3: Validating the Insert Result
**Task:** Modify an insert script to check the number of affected rows. Print the ID only if the insertion was successful (affected rows > 0).
**Starter Code:**
```php
$stmt = $pdo->prepare("INSERT INTO logs (message) VALUES (:msg)");
$stmt->execute(['msg' => 'System Reboot']);
// Check rowCount() and display lastInsertId() if successful
```
**Solution Snippet:** 
```php
if ($stmt->rowCount() > 0) {
    echo "Inserted ID: " . $pdo->lastInsertId();
}
```

## Self-Check Checklist
* [ ] Did you use `prepare()` and `execute()` instead of raw SQL to prevent SQL injection?
* [ ] Are you calling `lastInsertId()` immediately after the `execute()` call for the specific PDO instance?
* [ ] Did you handle potential PDO exceptions using a `try-catch` block?
* [ ] Does your logic confirm that `rowCount()` is greater than zero before assuming the insert was successful?
