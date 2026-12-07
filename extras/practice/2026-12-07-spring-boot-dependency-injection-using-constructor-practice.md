# Practice Exercises: Spring Boot: Dependency Injection using Constructor Injection
Master the art of decoupling Spring components by implementing mandatory, immutable dependencies via constructor injection.

### Exercise 1: Basic Constructor Injection
**Problem Task:** Create a `NotificationService` that depends on an `EmailSender` service. Use modern Spring Boot constructor injection (omitting the `@Autowired` annotation) to wire the dependency and ensure the `EmailSender` field is `final`.

**Starter Code:**
```java
public interface EmailSender {
    void send(String message);
}

// TODO: Implement EmailSenderImpl as a Spring Component

// TODO: Implement NotificationService using constructor injection
public class NotificationService {
    private final EmailSender emailSender;
}
```

**Solution Snippet:**
```java
@Component
public class EmailSenderImpl implements EmailSender {
    public void send(String message) { System.out.println("Sending: " + message); }
}

@Service
public class NotificationService {
    private final EmailSender emailSender;

    public NotificationService(EmailSender emailSender) {
        this.emailSender = emailSender;
    }
}
```

---

### Exercise 2: Resolving Multiple Implementations (Qualifier)
**Problem Task:** You have a `PaymentProcessor` interface with two implementations: `CreditCardProcessor` and `PayPalProcessor`. Create an `OrderService` that uses constructor injection to specifically target and inject the `PayPalProcessor`.

**Starter Code:**
```java
public interface PaymentProcessor {
    void processPayment(double amount);
}

@Component
public class CreditCardProcessor implements PaymentProcessor { /* ... */ }

@Component
public class PayPalProcessor implements PaymentProcessor { /* ... */ }

// TODO: Create OrderService and inject PayPalProcessor using @Qualifier
```

**Solution Snippet:**
```java
@Service
public class OrderService {
    private final PaymentProcessor paymentProcessor;

    public OrderService(@Qualifier("payPalProcessor") PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }
}
```

---

### Exercise 3: Unit Testing a Component with Constructor Injection
**Problem Task:** Write a JUnit 5 unit test for a `UserService` that uses constructor injection, manually passing a mock or stub of its dependency (`UserRepository`) without needing to start the Spring context.

**Starter Code:**
```java
public class UserService {
    private final UserRepository userRepository;
    public UserService(UserRepository userRepository) { this.userRepository = userRepository; }
    public String getUserName(long id) { return userRepository.findById(id).getName(); }
}

// TODO: Write a plain JUnit 5 test class for UserService
```

**Solution Snippet:**
```java
class UserServiceTest {
    @Test
    void testGetUserName() {
        UserRepository mockRepo = id -> new User("Alice");
        UserService userService = new UserService(mockRepo);
        
        assertEquals("Alice", userService.getUserName(1L));
    }
}
```

## Self-Check Checklist
- [ ] Are all injected dependency fields marked as `final` to guarantee immutability?
- [ ] Did you omit the `@Autowired` annotation on single-constructor classes (supported in Spring 4.3+)?
- [ ] Can your services be easily unit-tested by manually passing mock dependencies into the constructor?
- [ ] Did you use `@Qualifier` to resolve ambiguity when multiple beans implement the same interface?
