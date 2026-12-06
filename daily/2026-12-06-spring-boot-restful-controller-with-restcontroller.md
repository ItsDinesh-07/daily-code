# Spring Boot RESTful Controller with @RestController

Spring Boot's `@RestController` combines `@Controller` and `@ResponseBody` to simplify the creation of RESTful web services. It automatically serializes return values directly into HTTP response bodies (typically as JSON) and maps incoming HTTP requests to controller handler methods.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.ArrayList;
import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

// Simple data transfer model representing a product resource
record Product(Long id, String name, double price) {}

// @RestController marks this class as a request handler returning JSON directly
@RestController
@RequestMapping("/api/products")
class ProductController {

    // Thread-safe-ish in-memory store simulating a database
    private final List<Product> products = new ArrayList<>(List.of(
            new Product(1L, "Keyboard", 79.99),
            new Product(2L, "Mouse", 29.99)
    ));

    // Handles GET /api/products - serializes the list to a JSON array
    @GetMapping
    public List<Product> getAllProducts() {
        return products;
    }

    // Handles GET /api/products/{id} - binds URL path variable to parameter
    @GetMapping("/{id}")
    public ResponseEntity<Product> getProductById(@PathVariable Long id) {
        return products.stream()
                .filter(p -> p.id().equals(id))
                .findFirst()
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    // Handles POST /api/products - deserializes request JSON to Product object
    @PostMapping
    public ResponseEntity<Product> createProduct(@RequestBody Product newProduct) {
        products.add(newProduct);
        return ResponseEntity.status(HttpStatus.CREATED).body(newProduct);
    }
}
```

## Key takeaways

* `@RestController` eliminates the need to annotate every method with `@ResponseBody`.
* Jackson automatically handles serialization (Java objects to JSON) and deserialization (JSON to Java objects).
* Method mappings like `@GetMapping` and `@PostMapping` map specific HTTP verbs and URL paths to Java methods.
* `ResponseEntity` provides full control over HTTP response elements including status codes, headers, and the body.
