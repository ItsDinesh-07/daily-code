# Notes & Interview Tips: Spring Boot: Configuration Properties with @ConfigurationProperties

## Common Pitfalls & Anti-Patterns

1. **Missing Getters/Setters or Constructor Binding**:
   * *Mistake*: Creating a standard POJO for `@ConfigurationProperties` without public setters (when using standard JavaBean binding) or missing the proper constructor setup, leading to `null` fields at runtime without throwing an immediate error.
   * *Fix*: Ensure standard mutable POJOs have public getters and setters. For immutable binding (preferred), use Java `record`s or a class with a single parameterized constructor (implicitly treated as `@ConstructorBinding` in Spring Boot 3+).

2. **Failing to Register the Properties Class**:
   * *Mistake*: Annotating a class only with `@ConfigurationProperties("app")` without making it a Spring-managed bean, resulting in injection failures (`NoSuchBeanDefinitionException`).
   * *Fix*: Register properties using `@ConfigurationPropertiesScan` on the main application class, or use `@EnableConfigurationProperties(AppProperties.class)` on a configuration class. Avoid putting `@Component` directly on property classes to keep configuration decoupled from component scanning.

3. **Missing `@Valid` on Nested Objects**:
   * *Mistake*: Adding `@Validated` at the class level and JSR-380 annotations (e.g., `@NotNull`) on nested object fields, but forgetting `@Valid` on the nested object declaration itself. Spring skips validating the nested properties.
   * *Fix*: Always annotate nested configuration classes or record fields with `@Valid` to trigger cascading validation.

---

## Key Interview Questions

### 1. What are the key differences between `@Value` and `@ConfigurationProperties`?
* **Type Safety & Structure**: `@ConfigurationProperties` provides strong typing, hierarchical grouping, and maps to structured POJOs/records; `@Value` handles individual, flat, and scalar values.
* **Relaxed Binding**: `@ConfigurationProperties` supports relaxed binding (e.g., kebab-case `app.my-prop`, camelCase `app.myProp`, and uppercase environment variables `APP_MYPROP` all map automatically). `@Value` requires exact string key matches.
* **SpEL & Validation**: `@Value` supports the Spring Expression Language (SpEL), which `@ConfigurationProperties` does not. However, `@ConfigurationProperties` natively supports JSR-380 validation (`@Validated`) and IDE metadata generation, which `@Value` lacks.

### 2. How do you implement immutable configuration properties in Spring Boot 3?
Use Java `record`s:
```java
@ConfigurationProperties(prefix = "app.mail")
public record MailProperties(
    String host,
    int port,
    @DefaultValue("true") boolean auth
) {}
```
Spring Boot automatically applies constructor binding when a single parameterized constructor exists (inherent to records). `@DefaultValue` can be used to set fallback values for missing properties.

### 3. How does Spring Boot validate configuration properties at startup?
Annotate the properties class with `@Validated` and apply standard Bean Validation annotations (`jakarta.validation.constraints.*`) to the target fields. If validation fails when the environment binds to the object, Spring Boot throws a `ConfigurationPropertiesBindException` / `BindValidationException` and halts application startup, preventing the app from running with an invalid configuration.

---

## Best Practices Summary

* **Prefer Immutability**: Use Java `record`s instead of mutable POJOs for thread-safe, read-only configuration.
* **Centralize Scanning**: Use `@ConfigurationPropertiesScan` on the main application class instead of scattering `@Component` across property classes.
* **Enable Metadata Generation**: Always include the `spring-boot-configuration-processor` dependency to auto-generate `spring-configuration-metadata.json` for IDE autocomplete and documentation.
* **Fail-Fast with Validation**: Combine `@Validated` with JSR-380 constraints to validate critical configurations (ports, credentials, timeouts) on startup.
* **Follow Kebab-Case in Config Files**: Always write property keys in `kebab-case` inside `application.yml` or `application.properties` to ensure maximum compatibility with relaxed binding across OS environments and CLI arguments.
