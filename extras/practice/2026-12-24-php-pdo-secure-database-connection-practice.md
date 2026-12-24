# Practice Exercises: PHP PDO: Secure Database Connection

This section provides hands-on tasks to help you implement secure database connections using PHP Data Objects (PDO) with error handling and best practices.

### 1. Implementing a Secure Connection String
**Task:** Create a class or function that establishes a PDO connection using an associative array of credentials. Use the `PDO::ATTR_ERRMODE` attribute to ensure the connection throws exceptions rather than revealing sensitive path info in warnings.

**Starter Code:**
```php
$dsn = 'mysql:host=localhost;dbname=test_db;charset=utf8mb4';
$user = 'db_user';
$pass = 'secret_password';
$options = []; // Add necessary attributes here
```

**Solution Snippet:**
```php
$options = [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES   => false,
];
$pdo = new PDO($dsn, $user, $pass, $options);
```

### 2. Handling Connection Failures Safely
**Task:** Wrap your PDO instantiation in a `try-catch` block. Ensure the catch block does not echo the `$e->getMessage()` to the user, as it may contain database path or credential details. Log the error instead and show a generic message.

**Scenario:** The database server is offline. 

**Expected Behavior:** The user should see "Service temporarily unavailable" and the system log should contain the actual PDOException message.

**Solution Snippet:**
```php
try {
    $pdo = new PDO($dsn, $user, $pass, $options);
} catch (PDOException $e) {
    error_log($e->getMessage()); // Log internally
    die("Service temporarily unavailable."); // Safe for user
}
```

### 3. Disabling Emulated Prepares
**Task:** Demonstrate why `PDO::ATTR_EMULATE_PREPARES => false` is important for security. Explain or write a comment describing how setting this to `true` allows the PHP driver to handle SQL injection protection rather than the MySQL server, and why the database's native handling is preferred.

**Expected Outcome:** A configuration block where `PDO::ATTR_EMULATE_PREPARES` is explicitly set to `false` to ensure true prepared statements are used.

**Solution Snippet:**
```php
$options = [
    PDO::ATTR_EMULATE_PREPARES => false, // Ensures database-level parameter binding
];
```

## Self-Check Checklist
* [ ] Did you use `ERRMODE_EXCEPTION` to prevent sensitive error disclosure?
* [ ] Is `ATTR_EMULATE_PREPARES` set to `false` to enforce native parameter binding?
* [ ] Are database credentials stored outside of the public web root (e.g., environment variables)?
* [ ] Does your error handling block mask specific database errors from the end-user?
