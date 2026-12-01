# Practice Exercises: Java OOP: Polymorphism in Action

Practice applying dynamic method dispatch, polymorphic collections, and interface-based abstractions to design flexible and decoupled Java applications.

---

### Exercise 1: Runtime Polymorphism with Dynamic Method Dispatch

**Task:**  
Create a base class `PaymentMethod` with a method `void pay(double amount)`. Implement two subclasses, `CreditCardPayment` and `PayPalPayment`, that override `pay(double amount)` with their own transaction logic. Iterate through an array of `PaymentMethod` objects and process each payment polymorphically.

**Starter Code:**
```java
class PaymentMethod {
    public void pay(double amount) {
        System.out.println("Processing generic payment of $" + amount);
    }
}

// TODO: Create CreditCardPayment subclass
// Output format: "Paid $[amount] using Credit Card."

// TODO: Create PayPalPayment subclass
// Output format: "Paid $[amount] using PayPal."

public class PaymentProcessor {
    public static void main(String[] args) {
        PaymentMethod[] methods = new PaymentMethod[] {
            new CreditCardPayment(),
            new PayPalPayment(),
            new PaymentMethod()
        };

        double amount = 50.0;
        // TODO: Iterate through array and invoke pay(amount) polymorphically
    }
}
```

**Expected Output:**
```text
Paid $50.0 using Credit Card.
Paid $50.0 using PayPal.
Processing generic payment of $50.0
```

---

### Exercise 2: Decoupling with Interface Polymorphism

**Task:**  
Define an interface `NotificationService` with a method `void send(String message)`. Implement `EmailNotification` and `SmsNotification`. Then, complete the `AlertSystem` class so its `broadcast` method accepts a `List<NotificationService>` and delivers the message across all providers without depending on concrete classes.

**Starter Code:**
```java
import java.util.List;

interface NotificationService {
    void send(String message);
}

// TODO: Implement EmailNotification -> prints "Email sent: " + message
// TODO: Implement SmsNotification   -> prints "SMS sent: " + message

class AlertSystem {
    public static void broadcast(List<NotificationService> services, String message) {
        // TODO: Send message to all services polymorphically
    }
}

public class NotificationApp {
    public static void main(String[] args) {
        List<NotificationService> channels = List.of(
            new EmailNotification(),
            new SmsNotification()
        );
        AlertSystem.broadcast(channels, "Server outage detected!");
    }
}
```

**Solution Snippet:**
```java
class EmailNotification implements NotificationService {
    public void send(String message) {
        System.out.println("Email sent: " + message);
    }
}

class SmsNotification implements NotificationService {
    public void send(String message) {
        System.out.println("SMS sent: " + message);
    }
}

class AlertSystem {
    public static void broadcast(List<NotificationService> services, String message) {
        for (NotificationService service : services) {
            service.send(message);
        }
    }
}
```

---

### Exercise 3: Polymorphic Calculations with Selective Downcasting

**Task:**  
Write a calculation utility that computes total payroll. A base class `Employee` provides `getSalary()`. A derived class `Manager` extends `Employee` and adds `getBonus()`. Iterate through a polymorphic `List<Employee>` to sum base salaries, adding bonuses only when an employee is an instance of `Manager`.

**Starter Code:**
```java
import java.util.List;

class Employee {
    private final double salary;
    public Employee(double salary) { this.salary = salary; }
    public double getSalary() { return salary; }
}

class Manager extends Employee {
    private final double bonus;
    public Manager(double salary, double bonus) {
        super(salary);
        this.bonus = bonus;
    }
    public double getBonus() { return bonus; }
}

public class PayrollSystem {
    public static double calculateTotalPayout(List<Employee> staff) {
        double total = 0.0;
        // TODO: Loop through staff, add salary for all, add bonus if Manager
        return total;
    }

    public static void main(String[] args) {
        List<Employee> staff = List.of(
            new Employee(3000),
            new Manager(5000, 1200),
            new Employee(3200)
        );
        System.out.println("Total Payout: $" + calculateTotalPayout(staff));
    }
}
```

**Expected Output:**
```text
Total Payout: $12400.0
```

---

## Self-Check Checklist

- [ ] Did you assign subclass instances to parent or interface references (`Parent p = new Child()`)?
- [ ] Are all overridden methods properly annotated with `@Override` to ensure valid method signatures?
- [ ] Does your code avoid hardcoded concrete type references inside processing/broadcast methods?
- [ ] When downcasting, did you verify the concrete type using `instanceof` (or pattern matching for `instanceof`) to prevent `ClassCastException`?
