# Java OOP: Polymorphism in Action

Polymorphism allows objects of different subclasses to be treated as instances of a common superclass, with the JVM dynamically determining which overridden method to execute at runtime. This mechanism, known as dynamic method dispatch, promotes code reusability, extensibility, and loose coupling.

```java
// Base abstract class defining common behavior
abstract class Payment {
    abstract void pay(double amount);
}

// Subclass implementing credit card behavior
class CreditCardPayment extends Payment {
    private final String cardNumber;

    CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    void pay(double amount) {
        System.out.printf("Processed $%.2f using Credit Card ending in %s%n", 
                          amount, cardNumber.substring(cardNumber.length() - 4));
    }
}

// Subclass implementing PayPal behavior
class PayPalPayment extends Payment {
    private final String email;

    PayPalPayment(String email) {
        this.email = email;
    }

    @Override
    void pay(double amount) {
        System.out.printf("Processed $%.2f using PayPal account %s%n", amount, email);
    }
}

public class Main {
    // Polymorphic method: accepts any subclass of Payment without modification
    public static void processOrder(Payment paymentMethod, double amount) {
        // Dynamic dispatch resolves the exact method implementation at runtime
        paymentMethod.pay(amount);
    }

    public static void main(String[] args) {
        // Parent class references pointing to different child class instances
        Payment card = new CreditCardPayment("1234567890123456");
        Payment paypal = new PayPalPayment("user@example.com");

        // Uniform processing of distinct types through polymorphism
        Payment[] paymentQueue = { card, paypal };
        
        for (Payment payment : paymentQueue) {
            processOrder(payment, 49.99);
        }
    }
}
```

## Key takeaways

* **Dynamic Method Dispatch:** The JVM determines which overridden method to call at runtime based on the actual object type, not the reference type.
* **Unified Interface:** Heterogeneous objects sharing a common superclass can be stored in the same data structure and processed uniformly.
* **Extensibility (Open/Closed Principle):** New subclasses can be introduced without altering existing client methods like `processOrder`.
