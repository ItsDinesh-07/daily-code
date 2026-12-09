# Spring Boot Exception Handling with @ControllerAdvice

`@ControllerAdvice` (and `@RestControllerAdvice`) provides a centralized, global mechanism to intercept and handle exceptions thrown by controllers across an entire Spring Boot application. It decouples error-handling logic from business logic, ensuring consistent HTTP error responses and status codes API-wide.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDateTime;
import java.util.Map;

@SpringBootApplication
@RestController
public class ExceptionHandlingDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(ExceptionHandlingDemoApplication.class, args);
    }

    // Test endpoint: GET /items/invalid triggers the exception
    @GetMapping("/items/{id}")
    public Map<String, String> getItem(@PathVariable String id) {
        if ("invalid".equalsIgnoreCase(id)) {
            throw new ResourceNotFoundException("Item with ID '" + id + "' does not exist.");
        }
        return Map.of("id", id, "status", "active");
    }
}

// Custom runtime exception
class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}

// Centralized exception handler for all @RestController components
@RestControllerAdvice
class GlobalExceptionHandler {

    // Handles the specific domain exception
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleNotFound(ResourceNotFoundException ex) {
        Map<String, Object> response = Map.of(
            "timestamp", LocalDateTime.now(),
            "status", HttpStatus.NOT_FOUND.value(),
            "error", "Not Found",
            "message", ex.getMessage()
        );
        return new ResponseEntity<>(response, HttpStatus.NOT_FOUND);
    }

    // Fallback handler for any uncaught exceptions
    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> handleGeneralError(Exception ex) {
        Map<String, Object> response = Map.of(
            "timestamp", LocalDateTime.now(),
            "status", HttpStatus.INTERNAL_SERVER_ERROR.value(),
            "error", "Internal Server Error",
            "message", "An unexpected error occurred"
        );
        return new ResponseEntity<>(response, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

## Key takeaways

* **`@RestControllerAdvice` vs. `@ControllerAdvice`**: `@RestControllerAdvice` combines `@ControllerAdvice` and `@ResponseBody`, automatically serializing handler return values directly into JSON/XML response bodies.
* **Granular Handling with `@ExceptionHandler`**: Methods declare which exception types they manage; Spring selects the most specific handler matching the thrown exception hierarchy.
* **Separation of Concerns**: Controllers focus solely on standard execution flows, while the advice layer manages status codes, logging, and error payloads globally.
