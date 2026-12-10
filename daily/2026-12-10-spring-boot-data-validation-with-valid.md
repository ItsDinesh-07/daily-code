# Spring Boot Data Validation with @Valid

Spring Boot integrates Jakarta Bean Validation to automatically validate incoming request payloads before they reach business logic. By annotating request DTOs with constraint rules and marking controller parameters with `@Valid`, invalid data is rejected early with an HTTP 400 Bad Request status.

```java
package com.example.demo;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
@RequestMapping("/api/users")
public class ValidationDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(ValidationDemoApplication.class, args);
    }

    // DTO encapsulating input validation constraints
    public record UserRequest(
        @NotBlank(message = "Name cannot be empty")
        String name,

        @NotBlank(message = "Email is mandatory")
        @Email(message = "Invalid email format")
        String email,

        @Min(value = 18, message = "Age must be at least 18")
        int age
    ) {}

    // @Valid triggers validation of UserRequest before the method body executes
    @PostMapping
    public ResponseEntity<String> createUser(@Valid @RequestBody UserRequest request) {
        // If validation fails, Spring Boot throws MethodArgumentNotValidException (HTTP 400)
        return ResponseEntity.ok("User registered: " + request.name());
    }
}
```

## Key takeaways

* **Automatic Interception:** Placing `@Valid` on a `@RequestBody` triggers validation during JSON deserialization; controller logic runs only if all constraints pass.
* **Declarative Constraints:** Annotations like `@NotBlank`, `@Email`, and `@Min` define rules and custom error messages directly on record or class fields.
* **Default Error Handling:** Failed validations raise `MethodArgumentNotValidException`, resulting in an automatic `400 Bad Request` response, which can be further customized using a `@RestControllerAdvice`.
* **Dependency Requirement:** Ensure `spring-boot-starter-validation` is included in your `pom.xml` or `build.gradle` to enable Hibernate Validator support.
