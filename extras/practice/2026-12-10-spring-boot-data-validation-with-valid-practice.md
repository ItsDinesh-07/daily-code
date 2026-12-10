# Practice Exercises: Spring Boot: Data Validation with @Valid

Practice applying Jakarta Bean Validation constraints to request payloads, triggering validation rules with `@Valid` in REST controllers, and handling validation exceptions properly.

---

### Exercise 1: Validating DTO Fields and Enabling Controller Validation

**Problem Task:**  
Add standard Bean Validation constraints to the `CreateUserRequest` DTO so that:
- `username` is not null or whitespace, and between 3 and 20 characters long.
- `email` is not null and has a valid email format.
- `age` is a non-null integer with a minimum value of 18.

Then, update the `UserController.createUser` method to ensure Spring triggers validation on incoming requests.

**Starter Code:**
```java
public class CreateUserRequest {
    private String username;
    private String email;
    private Integer age;

    // Getters and Setters omitted
}

@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public ResponseEntity<String> createUser(CreateUserRequest request) {
        return ResponseEntity.ok("User created successfully");
    }
}
```

**Solution Snippet:**
```java
public class CreateUserRequest {
    @NotBlank(message = "Username is required")
    @Size(min = 3, max = 20, message = "Username must be between 3 and 20 characters")
    private String username;

    @NotBlank(message = "Email is required")
    @Email(message = "Email must be valid")
    private String email;

    @NotNull(message = "Age is required")
    @Min(value = 18, message = "Age must be at least 18")
    private Integer age;

    // Getters and Setters
}

@RestController
@RequestMapping("/users")
public class UserController {

    @PostMapping
    public ResponseEntity<String> createUser(@Valid @RequestBody CreateUserRequest request) {
        return ResponseEntity.ok("User created successfully");
    }
}
```

---

### Exercise 2: Cascading Validation on Nested Objects

**Problem Task:**  
By default, validating a parent object does not automatically validate its child objects. Modify `OrderRequest` and `AddressDTO` so that submitting an order validates both the parent order fields and the nested shipping address. Ensure `street` and `zipCode` are not blank, and ensure the `shippingAddress` itself is not null.

**Starter Code:**
```java
public class AddressDTO {
    private String street;
    private String zipCode;
    // Getters and Setters omitted
}

public class OrderRequest {
    @NotNull
    private Long customerId;

    private AddressDTO shippingAddress;
    // Getters and Setters omitted
}
```

**Solution Snippet:**
```java
public class AddressDTO {
    @NotBlank(message = "Street cannot be blank")
    private String street;

    @NotBlank(message = "Zip code cannot be blank")
    private String zipCode;

    // Getters and Setters
}

public class OrderRequest {
    @NotNull(message = "Customer ID is required")
    private Long customerId;

    @NotNull(message = "Shipping address is required")
    @Valid // Cascades validation to AddressDTO fields
    private AddressDTO shippingAddress;

    // Getters and Setters
}
```

---

### Exercise 3: Global Validation Exception Handling

**Problem Task:**  
When `@Valid` fails on a `@RequestBody` argument, Spring Boot throws a `MethodArgumentNotValidException` resulting in a generic 400 error. Complete the `GlobalExceptionHandler` to catch this exception and return an HTTP `400 Bad Request` with a JSON map containing each invalid field name and its corresponding validation error message.

**Starter Code:**
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationExceptions(
            MethodArgumentNotValidException ex) {
        // TODO: Extract field errors and return a Map<String, String> with HTTP 400
        return null;
    }
}
```

**Solution Snippet:**
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidationExceptions(
            MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error -> 
            errors.put(error.getField(), error.getDefaultMessage())
        );
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(errors);
    }
}
```

---

## Self-Check Checklist

- Did you remember to add `@Valid` before `@RequestBody` in controller parameters?
- Did you use `@NotBlank` instead of `@NotNull` for string fields to reject empty or whitespace-only values?
- Did you annotate nested DTO properties with `@Valid` to enforce cascading validation?
- Did you catch `MethodArgumentNotValidException` (not `ConstraintViolationException`) for `@RequestBody` validation failures in your controller advice?
