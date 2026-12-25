# Notes & Interview Tips: PHP PDO: Prepared Statements for Preventing SQL Injection

## Common Pitfalls & Anti-Patterns

1. **String Concatenation in Queries:** Developers often manually inject variables into SQL strings (e.g., `"SELECT * FROM users WHERE id = " . $id`).
    *   **Fix:** Always use placeholders (`?` or `:name`) and pass parameters separately via `execute()`.
2. **Mixing Prepared Statements with `quote()`:** Some developers try to manually escape strings using `PDO::quote()` instead of using parameter binding.
    *   **Fix:** Avoid `quote()` entirely for data values. Let the PDO driver handle type-safe binding, which is more secure and performant.
3. **Ignoring Return Values:** Failing to check the boolean return value of `execute()` can hide SQL errors or silent failures.
    *   **Fix:** Always wrap database operations in `try-catch` blocks or check the return status of `execute()` to handle exceptions properly.

## Key Interview Questions

1. **How do Prepared Statements actually prevent SQL Injection?**
   *   **Answer:** They separate the SQL logic from the data. The SQL template is sent to the database engine first for parsing and compilation. The user data is then sent separately as a literal value, ensuring the database engine never treats the user input as executable SQL code.

2. **What is the difference between Positional and Named placeholders?**
   *   **Answer:** Positional placeholders use `?` and rely on the order in the array passed to `execute()`. Named placeholders use `:name` syntax, which makes code more readable and order-independent, reducing bugs in queries with many parameters.

3. **Does using prepared statements guarantee absolute security against all vulnerabilities?**
   *   **Answer:** No. While they neutralize SQL injection, they do not protect against logic flaws, weak authentication, or XSS. You must still validate/sanitize data for business logic and use output encoding for front-end security.

## Best Practices Summary

*   **Always use `try-catch`:** Set `PDO::ATTR_ERRMODE` to `PDO::ERRMODE_EXCEPTION` to catch and handle database errors cleanly.
*   **Bind types:** Use `PDO::bindParam()` or `bindValue()` when you need to specify explicit data types (e.g., `PDO::PARAM_INT`).
*   **Limit database privileges:** The database user utilized by PDO should only have the minimum required permissions (Principle of Least Privilege).
*   **Disable Emulated Prepares:** Use `$pdo->setAttribute(PDO::ATTR_EMULATE_PREPARES, false)` to ensure the database engine handles the preparation, providing stronger protection.
*   **Use placeholders for `LIMIT` and `OFFSET`:** Note that some drivers do not support binding these; always cast them to `(int)` manually if binding fails.
