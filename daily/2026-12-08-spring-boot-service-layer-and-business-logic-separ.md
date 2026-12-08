# Spring Boot Service Layer Pattern

The Service Layer separates business logic from the Controller, ensuring that endpoints only handle HTTP concerns while services manage data processing and validation. This promotes maintainability, reusability, and easier unit testing.

```java
import org.springframework.stereotype.Service;
import org.springframework.web.bind.annotation.*;

// 1. Service Layer: Contains business logic and state validation
@Service
class UserService {
    public String processUserRegistration(String username) {
        if (username == null || username.length() < 3) {
            throw new IllegalArgumentException("Username too short");
        }
        return "User " + username + " registered successfully!";
    }
}

// 2. Controller Layer: Handles HTTP requests and delegates to Service
@RestController
@RequestMapping("/users")
class UserController {
    private final UserService userService;

    // Constructor injection is preferred for testability
    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping("/{name}")
    public String register(@PathVariable String name) {
        // Controller only orchestrates the request; Service does the work
        return userService.processUserRegistration(name);
    }
}
```

## Key takeaways
* **Single Responsibility:** Controllers handle web input/output, while Services handle logic.
* **Loose Coupling:** Controllers do not need to know *how* business rules are implemented, only that the service can process them.
* **Testability:** You can easily unit test the `UserService` logic in isolation without mocking HTTP servlet contexts.
* **Maintainability:** Business rules can be updated in the service layer without modifying the API contract in the controller.
