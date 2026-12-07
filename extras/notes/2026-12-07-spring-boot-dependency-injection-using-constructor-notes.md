# Notes & Interview Tips: Spring Boot: Dependency Injection using Constructor Injection

## Common Pitfalls & Anti-Patterns
* **Circular Dependencies:** Occurs when two or more beans depend on each other through constructor injection (e.g., Bean A requires Bean B, and Bean B requires Bean A). Spring Boot fails to start with a `BeanCurrentlyInCreationException`. *Avoid by:* Redesigning the architecture to extract shared logic into a third bean, or using `@Lazy` as a last resort.
* **Too Many Parameters (God Components):** Injecting an excessive number of dependencies into a single constructor indicates the class violates the Single Responsibility Principle. *Avoid by:* Breaking the class down into smaller, focused components.
* **Field/Setter Mixing:** Combining constructor injection with `@Autowired` on fields or setters within the same class makes the codebase inconsistent and untestable. *Avoid by:* Sticking strictly to constructor injection for all mandatory dependencies.

## Key Interview Questions
* **Q: Why is constructor injection preferred over field injection in Spring Boot?**
  * **Model Answer:** Constructor injection makes dependencies mandatory and immutable (via `final` fields), prevents NullPointerExceptions during unit testing since objects can be instantiated with `new`, and clearly exposes high coupling if a class requires too many dependencies. Field injection relies on reflection, hides dependencies, and makes unit testing difficult without Spring containers.
* **Q: Do you need to use the `@Autowired` annotation on a constructor in Spring Boot?**
  * **Model Answer:** No. Since Spring 4.3, if a class has only a single constructor, the `@Autowired` annotation is automatically implied by the Spring framework and can be safely omitted to reduce boilerplate code.
* **Q: How does constructor injection help with unit testing?**
  * **Model Answer:** Because dependencies are passed directly into the constructor, you can instantiate the class under test manually using `new MyClass(mockDependency)` without starting the Spring context or using reflection-based mocking frameworks like Mockito's `@InjectMocks`. This results in faster and simpler unit tests.

## Best Practices Summary
* Always declare injected dependencies as `final` to ensure immutability after bean creation.
* Omit the `@Autowired` annotation when the class has a single constructor.
* Use Lombok's `@RequiredArgsConstructor` to automatically generate the constructor for `final` fields, reducing boilerplate.
* Watch out for large parameter lists; if a constructor has more than 3-4 dependencies, refactor the class.
* Avoid circular dependencies by adhering to clean architectural boundaries.
