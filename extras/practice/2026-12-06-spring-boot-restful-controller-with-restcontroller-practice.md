# Practice Exercises: Spring Boot: RESTful Controller with @RestController

Practice developing RESTful APIs by building controllers that handle HTTP verbs, bind path variables and request bodies, and return structured JSON responses with appropriate HTTP status codes.

---

### Exercise 1: Read Endpoint with Path Variables and Query Parameters

**Task:**  
Create a controller endpoint at `GET /api/v1/products/{id}` that accepts an integer `id` from the URL path and an optional boolean query parameter `includeReviews` (defaults to `false`). The endpoint should return a `ProductResponse` object.

**Starter Code:**
```java
package com.example.demo.controller;

import org.springframework.web.bind.annotation.*;

public record ProductResponse(Long id, String name, boolean reviewsIncluded) {}

@RestController
@RequestMapping("/api/v1/products")
public class ProductController {

    // TODO: Implement GET /{id} handling path variable and optional request parameter
}
```

**Expected Solution Snippet:**
```java
@GetMapping("/{id}")
public ProductResponse getProduct(
        @PathVariable Long id,
        @RequestParam(defaultValue = "false") boolean includeReviews) {
    return new ProductResponse(id, "Sample Product", includeReviews);
}
```
*Expected Output:* `GET /api/v1/products/42?includeReviews=true` returns `200 OK` with JSON:
```json
{
  "id": 42,
  "name": "Sample Product",
  "reviewsIncluded": true
}
```

---

### Exercise 2: Create Endpoint with `@RequestBody` and `ResponseEntity`

**Task:**  
Implement a `POST /api/v1/users` endpoint that accepts a JSON payload mapping to a `UserRequest` DTO and returns HTTP `201 Created` containing the newly created `UserResponse` with an assigned ID.

**Starter Code:**
```java
package com.example.demo.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

public record UserRequest(String email, String fullName) {}
public record UserResponse(Long id, String email, String fullName) {}

@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    // TODO: Implement POST /api/v1/users returning 201 Created status
}
```

**Expected Solution Snippet:**
```java
@PostMapping
public ResponseEntity<UserResponse> createUser(@RequestBody UserRequest request) {
    UserResponse createdUser = new UserResponse(101L, request.email(), request.fullName());
    return ResponseEntity.status(org.springframework.http.HttpStatus.CREATED).body(createdUser);
}
```
*Expected Output:* `POST /api/v1/users` with body `{"email": "alex@example.com", "fullName": "Alex Smith"}` returns status `201 Created` with JSON:
```json
{
  "id": 101,
  "email": "alex@example.com",
  "fullName": "Alex Smith"
}
```

---

### Exercise 3: Delete Endpoint with `204 No Content` Status

**Task:**  
Implement a `DELETE /api/v1/items/{itemId}` endpoint that removes an item by its ID and returns an empty body with an HTTP `204 No Content` status code using `@ResponseStatus`.

**Starter Code:**
```java
package com.example.demo.controller;

import org.springframework.web.bind.annotation.*;
import java.util.concurrent.ConcurrentHashMap;

@RestController
@RequestMapping("/api/v1/items")
public class ItemController {

    private final ConcurrentHashMap<Long, String> itemStore = new ConcurrentHashMap<>();

    // TODO: Implement DELETE /{itemId} returning 204 No Content
}
```

**Expected Solution Snippet:**
```java
@DeleteMapping("/{itemId}")
@ResponseStatus(org.springframework.http.HttpStatus.NO_CONTENT)
public void deleteItem(@PathVariable Long itemId) {
    itemStore.remove(itemId);
}
```
*Expected Output:* `DELETE /api/v1/items/5` returns HTTP `204 No Content` with an empty response body.

---

## Self-Check Checklist

- [ ] Did you use `@RestController` instead of `@Controller` to automatically bind return values to the response body?
- [ ] Did you correctly match `@PathVariable` to `{variableName}` in mapping annotations like `@GetMapping("/{id}")`?
- [ ] Did you use `@RequestBody` on method arguments when parsing inbound JSON payloads?
- [ ] Did you explicitly return proper RESTful status codes (`201 Created`, `204 No Content`) using either `ResponseEntity` or `@ResponseStatus`?
