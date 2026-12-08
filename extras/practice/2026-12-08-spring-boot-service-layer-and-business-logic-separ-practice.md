# Practice Exercises: Spring Boot: Service Layer and Business Logic Separation

Reinforce your understanding of decoupling business logic from controllers by implementing a clean, testable Spring Boot service layer.

### Exercise 1: Extracting Business Logic to a Service
**Problem Task:** 
You have a `ProductController` that currently calculates a discounted price and checks inventory directly inside the HTTP endpoint. Refactor this by creating a `ProductService` to handle the business logic.

**Starter Code:**
```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    @GetMapping("/{id}/checkout")
    public ResponseEntity<String> checkout(@PathVariable Long id, @RequestParam int quantity) {
        // TODO: Move this logic to ProductService
        double price = 100.0; // dummy base price
        int stock = 10; // dummy stock
        
        if (quantity > stock) {
            return ResponseEntity.badRequest().body("Out of stock");
        }
        double total = price * quantity * 0.9; // 10% discount
        return ResponseEntity.ok("Total price: " + total);
    }
}
```

**Solution Snippet:**
```java
@Service
public class ProductService {
    public double calculateCheckoutTotal(Long productId, int quantity) {
        int stock = 10; // fetched from repository normally
        if (quantity > stock) {
            throw new IllegalArgumentException("Out of stock");
        }
        double basePrice = 100.0;
        return basePrice * quantity * 0.9;
    }
}
```

---

### Exercise 2: Implementing Constructor Injection and Transactional Boundaries
**Problem Task:** 
Create an `OrderService` that injects an `OrderRepository` using best practices (constructor injection) and ensures that saving an order and updating user points happens within a single transactional boundary.

**Starter Code:**
```java
@Service
public class OrderService {
    // TODO: Inject OrderRepository and UserService using constructor injection
    
    // TODO: Annotate this method to ensure atomicity (rollback on failure)
    public void placeOrder(Order order) {
        // repository.save(order);
        // userService.deductPoints(order.getUserId(), 50);
    }
}
```

**Solution Snippet:**
```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;
    private final UserService userService;

    public OrderService(OrderRepository orderRepository, UserService userService) {
        this.orderRepository = orderRepository;
        this.userService = userService;
    }

    @Transactional
    public void placeOrder(Order order) {
        orderRepository.save(order);
        userService.deductPoints(order.getUserId(), 50);
    }
}
```

---

### Exercise 3: Unit Testing the Service Layer in Isolation
**Problem Task:** 
Write a JUnit 5 unit test for a `UserService` method `registerUser` that validates email uniqueness using Mockito to mock the `UserRepository`.

**Starter Code:**
```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    @Test
    void testRegisterUser_ThrowsExceptionWhenEmailExists() {
        // TODO: Mock userRepository.existsByEmail() to return true and assert that an exception is thrown
    }
}
```

**Solution Snippet:**
```java
@Test
void testRegisterUser_ThrowsExceptionWhenEmailExists() {
    when(userRepository.existsByEmail("test@example.com")).thenReturn(true);

    assertThrows(IllegalArgumentException.class, () -> {
        userService.registerUser(new User("test@example.com"));
    });
    
    verify(userRepository, never()).save(any(User.class));
}
```

## Self-Check Checklist
- [ ] Are all HTTP controllers thin, delegating request handling directly to service components?
- [ ] Did you use constructor injection instead of `@Autowired` field injection for all service dependencies?
- [ ] Are data-modifying service methods properly annotated with `@Transactional` to manage database rollbacks?
- [ ] Can your service layer be unit-tested completely independently of the Spring Web layer and HTTP context?
