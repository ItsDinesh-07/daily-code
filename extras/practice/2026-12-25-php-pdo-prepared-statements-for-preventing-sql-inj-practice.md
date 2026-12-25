# Practice Exercises: PHP PDO: Prepared Statements for Preventing SQL Injection

Master the implementation of parameterized queries and type-safe data binding in PHP PDO to eliminate SQL injection vulnerabilities across standard CRUD operations.

---

### Exercise 1: Refactoring a Vulnerable SELECT Query

**Task:**  
Refactor the vulnerable authentication query below to use a PDO prepared statement with named placeholders (`:email`). Ensure the user input is bound safely before execution.

**Starter Code:**
```php
// Insecure implementation
$email = $_POST['email'];
$sql = "SELECT id, password_hash FROM users WHERE email = '" . $email . "'";
$user = $pdo->query($sql)->fetch();
```

**Solution Snippet:**
```php
$email = $_POST['email'];
$stmt = $pdo->prepare('SELECT id, password_hash FROM users WHERE email = :email');
$stmt->execute(['email' => $email]);
$user = $stmt->fetch();
```

---

### Exercise 2: Parameterized INSERT Using Positional Placeholders

**Task:**  
Create a secure prepared statement that inserts a record into the `products` table (`name`, `price`, `stock`) using positional placeholders (`?`). Pass the input variables directly via an indexed array in `execute()`.

**Starter Code:**
```php
$name  = $_POST['name'];
$price = $_POST['price'];
$stock = $_POST['stock'];

// Write the PDO prepared statement and execution logic below:
```

**Solution Snippet:**
```php
$sql = 'INSERT INTO products (name, price, stock) VALUES (?, ?, ?)';
$stmt = $pdo->prepare($sql);
$stmt->execute([$name, $price, $stock]);
```

---

### Exercise 3: Explicit Integer Binding for Pagination (`LIMIT` / `OFFSET`)

**Task:**  
Certain SQL engines and PDO configurations fail or quote integers incorrectly if bound as strings in `LIMIT` and `OFFSET` clauses. Write a prepared statement for a pagination query that binds `$limit` and `$offset` using `bindValue()` with explicit `PDO::PARAM_INT` typing.

**Starter Code:**
```php
$limit = (int)($_GET['limit'] ?? 10);
$offset = (int)($_GET['offset'] ?? 0);

// Prepare: SELECT id, title FROM articles ORDER BY created_at DESC LIMIT :limit OFFSET :offset
// Bind parameters explicitly as integers and execute the statement.
```

**Solution Snippet:**
```php
$sql = 'SELECT id, title FROM articles ORDER BY created_at DESC LIMIT :limit OFFSET :offset';
$stmt = $pdo->prepare($sql);
$stmt->bindValue(':limit', $limit, PDO::PARAM_INT);
$stmt->bindValue(':offset', $offset, PDO::PARAM_INT);
$stmt->execute();
$articles = $stmt->fetchAll();
```

---

## Self-Check Checklist

- [ ] All variable concatenations and template interpolations (`$var`, `{$var}`) have been removed from the SQL strings.
- [ ] Every user-controlled value is mapped through named (`:param`) or positional (`?`) placeholders.
- [ ] Values requiring strict SQL data types (such as `LIMIT` or `OFFSET` integers) are bound explicitly using `bindValue()` or `bindParam()` with `PDO::PARAM_*` constants.
- [ ] `PDO::ATTR_EMULATE_PREPARES` is set to `false` in your PDO configuration to ensure true database-level prepared statements where supported.
