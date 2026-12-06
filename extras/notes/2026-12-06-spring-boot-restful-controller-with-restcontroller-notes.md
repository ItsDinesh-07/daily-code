# Notes & Interview Tips: Spring Boot: RESTful Controller with @RestController

## Common Pitfalls & Anti-Patterns

1. **Exposing Persistence Entities Directly**: Returning JPA/Hibernate `@Entity` classes directly from controller methods causes circular reference issues (e.g., Jackson `JsonMappingException` on bidirectional relationships), triggers unexpected lazy-loading database queries during serialization, and leaks internal schema details.
   * *Solution*: Map entities to dedicated Data Transfer Objects (DTOs) or records using tools like MapStruct before writing to the response.

2. **Generic HTTP 200 Returns & Ignoring REST Semantics**: Returning `200 OK` for every request—even when creating resources or returning application errors wrapped inside a `status: "FAILED"` payload—breaks standard HTTP contract expectations.
   * *Solution*: Return `ResponseEntity<T>` with accurate status codes: `201 Created` with a `Location` header for resource creation, `204 No Content` for deletions or empty updates, and proper `4xx`/`5xx` codes for errors.

3. **Fat Controllers (Embedding Business Logic)**: Writing data manipulation, transaction handling, or direct repository calls inside `@RestController` methods reduces testability, violates single responsibility, and hampers reusability.
   * *Solution*: Keep controllers purely as transport-layer adaptors: extract payload/params, validate input using `@Valid`, delegate execution to `@Service` components, and return DTOs.

## Key Interview Questions

### 1. What is the fundamental difference between `@Controller` and `@RestController`?
`@RestController` is a convenience composed annotation that combines `@Controller` and `@ResponseBody`. 
* A standard `@Controller` returns a view name (string) resolved by a `ViewResolver` for server-side template rendering (e.g., Thymeleaf, JSP), unless `@ResponseBody` is manually placed on the method.
* `@RestController` assumes every method writes directly to the HTTP response body via `HttpMessageConverter` implementations (serializing objects into JSON/XML by default) rather than rendering a web view.

### 2. How does Spring negotiate content type and serialize data returned from a `@RestController`?
Spring MVC uses `HttpMessageConverter` instances (such as `MappingJackson2HttpMessageConverter`). During a request, Spring evaluates:
1. The `Accept` header sent by the client.
2. The `produces` attribute defined in `@RequestMapping` (if specified).
3. The available converters configured on the classpath.

Spring matches these factors to select the compatible converter, sets the `Content-Type` header (e.g., `application/json`), and serializes the Java object directly to the response body output stream.

### 3. How do `@PathVariable` and `@RequestParam` differ, and how are optional values handled?
* **`@PathVariable`**: Extracts values from the URI path itself (e.g., `/api/v1/orders/{id}`). It is used to identify a specific, hierarchical resource.
* **`@RequestParam`**: Extracts query parameters from the URL query string (e.g., `/api/v1/orders?status=PENDING&page=0`) or form-encoded data. It is typically used for filtering, pagination, and sorting.
* **Handling Optionals**: Both support the `required = false` flag (default is `true`). `@RequestParam` additionally supports `defaultValue = "value"`, which prevents `null` and assigns a fallback when the parameter is omitted. In modern Java, parameters can also be wrapped in `Optional<T>`.

## Best Practices Summary

* **Use Dedicated DTOs/Records**: Decouple API contracts from the database schema using Java records or DTO classes.
* **Centralize Error Handling**: Use `@RestControllerAdvice` combined with `@ExceptionHandler` methods to catch domain/validation exceptions and map them to standard RFC 7807 `ProblemDetail` payloads.
* **Apply Declarative Validation**: Annotate request bodies with `@Valid` and use `jakarta.validation` constraints (`@NotNull`, `@Size`, `@Pattern`) on DTO fields to reject bad input automatically with `400 Bad Request`.
* **Explicit Request Mapping**: Use method-specific mapping annotations (`@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`) instead of generic `@RequestMapping(method = ...)`.
* **Wrap Dynamic Responses with `ResponseEntity`**: Use `ResponseEntity<T>` when you need fine-grained control over HTTP headers, cookies, and non-default status codes.
