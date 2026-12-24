# Secure PHP PDO Database Connection

This example demonstrates how to establish a secure database connection using PHP Data Objects (PDO) with error handling and proper character encoding. It uses an exception-based approach to prevent sensitive information leaks.

```php
<?php
// Database configuration
$host = '127.0.0.1';
$db   = 'my_database';
$user = 'db_user';
$pass = 'secure_password';
$charset = 'utf8mb4';

// Data Source Name (DSN)
$dsn = "mysql:host=$host;dbname=$db;charset=$charset";

// PDO options to ensure security and performance
$options = [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION, // Throw exceptions on errors
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,       // Return associative arrays
    PDO::ATTR_EMULATE_PREPARES   => false,                  // Use native prepared statements
];

try {
    // Create the PDO instance
    $pdo = new PDO($dsn, $user, $pass, $options);
    echo "Connected successfully!";
} catch (\PDOException $e) {
    // Log the error and show a generic message to the user
    error_log($e->getMessage());
    exit('A database error occurred. Please try again later.');
}
```

## Key takeaways
* **Disable Emulated Prepares:** Setting `ATTR_EMULATE_PREPARES` to `false` forces PDO to use native prepared statements, providing better protection against SQL injection.
* **Error Handling:** Use `try-catch` blocks to catch `PDOException`. Never display the raw exception message to users, as it may contain database credentials or structural details.
* **UTF-8 Support:** Always specify `utf8mb4` in the DSN to ensure full support for modern character sets, including emojis and special symbols.
* **Credential Safety:** In production, store your database credentials in environment variables or a configuration file outside the web root rather than hardcoding them.
