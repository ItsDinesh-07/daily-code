# Notes & Interview Tips: PHP PDO: Updating and Deleting Records Safely

## Common Pitfalls & Anti-Patterns

*   **Concatenating Variables Directly into Queries:** Developers often insert user input directly into SQL strings. This creates SQL injection vulnerabilities. **Avoid:** `$pdo->exec("DELETE FROM users WHERE id = $id")`. **Fix:** Always use prepared statements with placeholders (`:id` or `?`).
*   **Neglecting the `WHERE` Clause:** Omitting a `WHERE` clause during an `UPDATE` or `DELETE` operation will affect every single row in the table. **Avoid:** Running a query without validating the existence of the specific primary key. **Fix:** Always use an `id` or unique constraint in the `WHERE` clause and verify `rowCount()` before proceeding.
*   **Assuming Success Without Validation:** Developers often assume a query ran successfully without checking if any rows were actually affected. **Fix:** Use `$stmt->rowCount()` to confirm that the specific record identified actually existed and was modified/removed.

## Key Interview Questions

1.  **Why should you use prepared statements for UPDATE/DELETE operations instead of raw SQL strings?**
    *   **Answer:** Prepared statements separate the SQL command from the data. This prevents SQL injection because the database treats the input as literal data, not executable code. It also allows the database to pre-compile the query plan for better performance.

2.  **How do you determine if an UPDATE query actually changed any data?**
    *   **Answer:** Use the `rowCount()` method on the PDOStatement object. If `rowCount()` returns 0, it means no rows matched the criteria (e.g., the ID didn't exist) or the new data was identical to the existing data.

3.  **What is the difference between `query()` and `prepare()` in PDO?**
    *   **Answer:** `query()` executes an SQL statement directly and is suitable only for static queries. `prepare()` returns a statement object that can be executed multiple times with different parameters, making it the required method for dynamic queries involving user input to ensure security.

## Best Practices Summary

*   **Always use Prepared Statements:** Use `prepare()` and `execute()` for all dynamic queries.
*   **Use Named Placeholders:** Use descriptive placeholders (e.g., `:user_id`) to improve code readability and maintainability.
*   **Use Transactions:** Wrap multiple dependent updates or deletes in a transaction (`beginTransaction`, `commit`, `rollBack`) to maintain data integrity.
*   **Restrict Permissions:** Ensure the database user connected via PHP has the minimum necessary privileges (e.g., avoid using the `root` user for application logic).
*   **Verify Affected Rows:** Always check the result of `rowCount()` to ensure the application state matches the expected database outcome.
