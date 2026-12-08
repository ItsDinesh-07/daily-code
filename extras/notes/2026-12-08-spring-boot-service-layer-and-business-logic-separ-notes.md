# Notes & Interview Tips: Spring Boot: Service Layer and Business Logic Separation

## Common Pitfalls & Anti-Patterns
* **Anemic Domain / Fat Controllers:** Putting business logic directly inside `@RestController` methods. Controllers should only handle HTTP concerns (request mapping, input validation, serialization). *Avoid:* Delegate all business operations to the service layer and keep controllers thin.
* **Leaking Persistence Concerns:** Exposing JPA entities or database-specific exceptions directly to the presentation layer or mixing transaction boundaries into controllers. *Avoid:* Map entities to Data Transfer Objects (DTOs) at the service boundary to decouple the database schema from the API contract.
* **God Services:** Creating a single, monolithic `UserService` that handles authentication, billing, profile management, and notifications. *Avoid:* Apply the Single Responsibility Principle by breaking services down into cohesive, domain-specific components (e.g., `BillingService`, `NotificationService`).

## Key Interview Questions
* **Q: Why should you separate the service layer from the controller and data access layers in Spring Boot?**
  * *Model Answer:* It promotes separation of concerns and maintainability. The controller handles HTTP routing and validation, the service layer encapsulates core business logic and transactional boundaries, and the repository layer manages data persistence. This makes the business logic independently testable without spinning up a web server or database.
* **Q: How do you handle database transactions spanning multiple repository calls in Spring Boot, and what is the default behavior?**
  * *Model Answer:* You use the `@Transactional` annotation on the service method. By default, Spring's `@Transactional` creates a transaction if none exists, propagates existing ones, and automatically rolls back the transaction for **unchecked exceptions** (`RuntimeException` and its subclasses), but *not* for checked exceptions unless explicitly configured with `rollbackFor = Exception.class`.
* **Q: What is the best way to map data between JPA Entities and DTOs within the service layer?**
  * *Model Answer:* Mapping can be done manually via builder patterns/factory methods, or automatically using mapping libraries like MapStruct or ModelMapper. The mapping logic should reside inside the service layer (or a dedicated mapper component) to ensure controllers only consume and produce DTOs, protecting the internal domain model from external changes.

## Best Practices Summary
* Keep controllers thin; restrict them to HTTP mapping, status codes, and input validation (`@Valid`).
* Encapsulate all business rules and orchestration logic inside `@Service`-annotated classes.
* Apply `@Transactional(readOnly = true)` on read-only service methods to optimize database performance.
* Use DTOs for request/response payloads to decouple API contracts from internal database entities.
* Inject dependencies via constructor injection (using `private final` fields) rather than field injection (`@Autowired`) to ensure immutability and easier unit testing.
