# JavaScript: Closures and Lexical Scope

Lexical scope means that an inner function has access to variables defined in its outer (enclosing) functions based on the code's physical structure. A closure is created when an inner function retains access to its outer lexical scope, even after the outer function has finished executing.

```javascript
// Outer function defining the lexical environment
function createBankAccount(initialBalance) {
  // Private variables confined to this function's scope
  let balance = initialBalance;
  const history = [];

  // Inner functions form closures over `balance` and `history`
  return {
    deposit(amount) {
      if (amount <= 0) return "Deposit must be greater than 0.";
      balance += amount;
      history.push(`Deposited: $${amount}`);
      return `Deposited $${amount}. New balance: $${balance}`;
    },
    withdraw(amount) {
      if (amount > balance) return "Insufficient funds.";
      balance -= amount;
      history.push(`Withdrew: $${amount}`);
      return `Withdrew $${amount}. New balance: $${balance}`;
    },
    getBalance() {
      return `Current balance: $${balance}`;
    },
    getStatement() {
      // Return a copy so the internal array cannot be modified outside
      return [...history];
    }
  };
}

// Instantiate account; createBankAccount finishes executing here
const account = createBankAccount(100);

// The methods still maintain access to `balance` and `history` via closures
console.log(account.deposit(50));   // "Deposited $50. New balance: $150"
console.log(account.withdraw(30));  // "Withdrew $30. New balance: $120"
console.log(account.getBalance());  // "Current balance: $120"
console.log(account.getStatement()); // ["Deposited: $50", "Withdrew: $30"]

// Direct access to internal variables fails, providing encapsulation
console.log(account.balance); // undefined
```

## Key takeaways

* **Lexical Scoping**: Functions resolve variable references based on where they are authored in the code, looking outward through parent scopes.
* **Closure Mechanism**: When a function references outer variables and is exported or passed elsewhere, it bundles those references with itself, keeping that environment alive in memory.
* **Data Encapsulation**: Closures allow developers to simulate private variables and methods in JavaScript without relying on class syntax.
