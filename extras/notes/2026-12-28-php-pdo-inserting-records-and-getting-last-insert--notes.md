# Notes & Interview Tips: PHP PDO: Inserting Records and Getting Last Insert ID

## Common Pitfalls & Anti-Patterns

*   **Concatenating Variables into Queries:** Directly embedding user input into an `INSERT` string invites SQL Injection. Always use prepared statements with placeholders (`:name` or `?`) and `bindValue()` or `execute()` arrays.
*   **Assuming ID 0 is Success:** Developers sometimes check `lastInsertId()` as a boolean. `lastInsertId()` returns a string representation of the ID; check for `false` or compare against `0` properly to handle potential insertion failures.
*   **Connection Lifecycle Mismanagement:** Creating a new PDO instance for every single insert instead of reusing a single connection object throughout the request lifecycle causes significant performance overhead.

## Key Interview Questions

**Q: How do you safely insert data into a database using PDO?**
*   **Answer:** Use `prepare()` to create a statement template, then execute it by passing an array of parameters to the `execute()` method. This ensures the database engine treats input as data, not executable code.

**Q: How do you retrieve the ID of a record that was just inserted?**
*   **Answer:** Call the `lastInsertId()` method on the PDO instance immediately after the `execute()` method returns true. Note that this method returns a string to accommodate 64-bit integer IDs.

**Q: Why might `lastInsertId()` return 0 or an unexpected value?**
*   **Answer:** It usually happens if the table lacks an `AUTO_INCREMENT` column, if the insert query failed, or if the method is called on a different database connection than the one used for the insertion.

## Best Practices Summary

*   **Use Prepared Statements:** Always use `prepare()` and `execute()` to prevent SQL injection.
*   **Enable Exceptions:** Configure PDO to throw exceptions (`PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION`) for easier debugging and cleaner error handling.
*   **Use Transactional Integrity:** Wrap inserts in `beginTransaction()` and `commit()` when performing multiple dependent operations to ensure data consistency.
*   **Validate Input First:** Sanitize and validate data at the application layer before passing it to the database.
*   **Fetch IDs Immediately:** Call `lastInsertId()` right after the successful execution to ensure no other queries interfere with the connection state.
