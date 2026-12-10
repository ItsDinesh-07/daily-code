# Notes & Interview Tips: Spring Boot: Data Validation with @Valid

## Common Pitfalls & Anti-Patterns

1. **Missing `@Valid` on Nested Objects (Cascaded Validation)**
   * *Mistake:* Annotating fields inside a child DTO with constraints (e.g., `@NotNull`), but omitting `@Valid` on the parent object's reference field. Spring will ignore validations on the child object entirely.
   * *Fix:* Always place `@Valid` on nested object fields and collection fields (e.g., `private List<@Valid ItemDto> items;`).

2. **Using `@Valid` Instead of `@Validated` for Query/Path Parameters**
   * *Mistake:* Annotating controller methods with `@Valid` on `@PathVariable` or `@RequestParam` without placing Spring’s `@Validated` annotation at the class level. Validation will silently fail to execute.
   * *Fix:* Add `@Validated` to the `@RestController` class to enable Spring's AOP-based method validation proxy for individual primitive/string parameters.

3. **Catching `BindingResult` in Every Controller Method**
   * *Mistake:* Explicitly injecting `BindingResult` into every controller method and writing manual error-mapping boilerplate.
   * *Fix:* Remove `BindingResult` parameters from controller signatures and let Spring throw `MethodArgumentNotValidException`. Handle it centrally using an `@ExceptionHandler` inside a `@RestControllerAdvice` class.

---

## Key Interview Questions

### 1. What is the difference between `@Valid` and `@Validated` in Spring Boot?
* **Standard vs. Framework:** `@Valid` is the standard Jakarta/JSR-380 annotation; `@Validated` is a Spring-specific variant.
* **Validation Groups:** `@Validated` supports validation groups (e.g., applying different constraints for `Create` vs. `Update`), which `@Valid` does not support.
* **Target Locations:** `@Valid` works out-of-the-box on `@RequestBody` arguments and nested DTO fields. `@Validated` is applied at the class level to enable parameter-level validation on `@RequestParam` and `@PathVariable` or on Spring Service methods via AOP.

### 2. Which exceptions are thrown when validation fails, and how do you handle them?
* **Exceptions:**
  * Validating a `@RequestBody` with `@Valid` throws **`MethodArgumentNotValidException`**.
  * Validating method parameters (e.g., `@RequestParam`, `@PathVariable` via `@Validated`) throws **`ConstraintViolationException`**.
* **Handling:**
  * Implement a `@RestControllerAdvice` class with `@ExceptionHandler` methods for each exception type.
  * Extract field names and default messages (via `ex.getBindingResult().getFieldErrors()` or `ex.getConstraintViolations()`) and map them to a standardized API error response (such as RFC 7807 Problem Details).

### 3. How do you implement a custom validation annotation with Spring Boot?
1. **Define the Annotation:** Create an annotation annotated with `@Target`, `@Retention(RUNTIME)`, and `@Constraint(validatedBy = CustomValidator.class)`. Include default attributes: `message()`, `groups()`, and `payload()`.
2. **Implement `ConstraintValidator`:** Create a class implementing `ConstraintValidator<CustomAnnotation, TargetType>` and override the `isValid(TargetType value, ConstraintValidatorContext context)` method.
3. **Dependency Injection:** The custom validator is managed by Spring, meaning dependencies (e.g., repositories for checking uniqueness) can be directly injected via `@Autowired` or constructor injection.

---

## Best Practices Summary

* **Centralize Error Handling:** Capture `MethodArgumentNotValidException` and `ConstraintViolationException` globally via `@RestControllerAdvice`.
* **Validate DTOs, Not Entities:** Apply validation constraints to incoming API Request DTOs rather than mutating or directly validating JPA entities.
* **Cascade Validation:** Remember to annotate nested complex types and generic collections with `@Valid`.
* **Use Validation Groups Sparingly:** Use validation groups (`@Validated(OnCreate.class)`) when operations share a DTO but require distinct constraints, or split them into dedicated DTOs (e.g., `CreateUserRequest` vs. `UpdateUserRequest`).
* **Externalize Messages:** Use `ValidationMessages.properties` or standard message keys instead of hardcoding validation messages in annotations to facilitate localization.
* **Fail Fast:** Place low-cost standard constraints (e.g., `@NotBlank`, `@Size`, `@Pattern`) on DTOs so requests fail before hitting database-heavy custom validations.
