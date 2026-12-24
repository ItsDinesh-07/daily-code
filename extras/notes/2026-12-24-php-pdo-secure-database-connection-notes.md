# Notes & Interview Tips: PHP PDO: Secure Database Connection

## Common Pitfalls & Anti-Patterns
*   **Emulated Prepares:** By default, PDO may emulate prepared statements. Always set `PDO::ATTR_EMULATE_PREPARES => false` in the constructor to force the database engine to handle the binding, which prevents edge-case SQL injection vulnerabilities.
*   **Concatenating Variables into SQL:** Never inject variables directly into the query string (e.g., `"SELECT * FROM users WHERE id = " . $_GET['id']`). Always use placeholders (`?` or `:name`) and `bindValue()` or `execute()` arrays to separate logic from data.
*   **Swallowing Exceptions:** Wrapping PDO instantiation in a `try-catch` block and leaving it empty (or `die()`ing with the full exception message) exposes sensitive database credentials/paths to the user. Always log the actual error and show a generic message.

## Key Interview Questions
1. **How do you prevent SQL injection using PDO?**
   *   **Answer:** Use prepared statements with parameter binding. By using placeholders instead of raw variables, the database engine treats user input strictly as data, never as executable SQL code.
2. **Why is `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` important?**
   *   **Answer:** It forces PDO to throw exceptions when a query fails. Without this, PDO silently fails, requiring manual error checking after every single line, which leads to insecure, "silent-fail" code that is harder to debug.
3. **What is the difference between `bindValue()` and `bindParam()`?**
   *   **Answer:** `bindValue()` binds the value of the variable at the moment the method is called. `bindParam()` binds by reference; if the variable's value changes before the statement is executed, the query uses the final value.

## Best Practices Summary
*   Use `PDO::ATTR_EMULATE_PREPARES => false` for true server-side parameterization.
*   Always use `try-catch` blocks when connecting to handle `PDOException`.
*   Store database credentials in environment variables (`.env`), not hardcoded in PHP files.
*   Explicitly set the connection charset to `utf8mb4` in the DSN to prevent character encoding attacks.
*   Close connections by setting the PDO variable to `null` when finished.
