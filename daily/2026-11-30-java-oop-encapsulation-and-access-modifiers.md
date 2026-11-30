# Java OOP: Encapsulation and Access Modifiers

Encapsulation bundles an object's fields and methods together while hiding the internal state from unauthorized direct access. Access modifiers like `private` restrict field visibility, while `public` methods act as controlled gateways that enforce business logic and data validation.

```java
public class Main {
    // Encapsulated class representing a bank account
    static class BankAccount {
        // 'private' modifier hides internal state from outside direct modification
        private double balance;

        public BankAccount(double initialBalance) {
            if (initialBalance >= 0) {
                this.balance = initialBalance;
            } else {
                this.balance = 0.0;
            }
        }

        // 'public' getter provides controlled read access
        public double getBalance() {
            return balance;
        }

        // 'public' method protects state integrity with validation rules
        public void deposit(double amount) {
            if (amount > 0) {
                balance += amount;
                System.out.println("Deposited: $" + amount);
            } else {
                System.out.println("Invalid deposit amount.");
            }
        }

        public void withdraw(double amount) {
            if (amount > 0 && amount <= balance) {
                balance -= amount;
                System.out.println("Withdrew: $" + amount);
            } else {
                System.out.println("Transaction declined: Insufficient funds or invalid amount.");
            }
        }
    }

    public static void main(String[] args) {
        BankAccount account = new BankAccount(100.0);

        // Direct access is prevented: 'account.balance = 500;' would cause a compiler error
        System.out.println("Starting balance: $" + account.getBalance());

        // State is modified safely through encapsulated methods
        account.deposit(50.0);
        account.withdraw(30.0);
        account.withdraw(500.0); // Fails safely without corrupting data

        System.out.println("Final balance: $" + account.getBalance());
    }
}
```

## Key takeaways

* **Encapsulation** protects object integrity by binding data to methods and preventing direct external manipulation.
* **`private`** restricts field access strictly to the declaring class, preventing external code from corrupting values.
* **`public` methods** (getters, setters, and operations) expose a stable interface and allow the class to enforce validation rules.
* Restricting access ensures that if internal implementations change, external dependent code remains unaffected.
