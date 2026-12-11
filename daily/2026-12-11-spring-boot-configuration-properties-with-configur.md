# Spring Boot @ConfigurationProperties Example

`@ConfigurationProperties` enables strongly-typed, hierarchical binding of external configuration (like YAML or properties files) to Java objects. It provides validation, IDE auto-completion support, and a cleaner alternative to injecting multiple individual `@Value` annotations.

```java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.EnableConfigurationProperties;

// 1. Define the configuration structure using a record (immutable, Spring Boot 3+)
@ConfigurationProperties(prefix = "app")
record AppProperties(String name, int timeoutSeconds, Security security) {
    record Security(boolean enabled, String apiKey) {}
}

@SpringBootApplication
// 2. Register the configuration property class as a Spring-managed bean
@EnableConfigurationProperties(AppProperties.class)
public class DemoApplication implements CommandLineRunner {

    private final AppProperties appProperties;

    // 3. Inject the strongly-typed properties bean via constructor
    public DemoApplication(AppProperties appProperties) {
        this.appProperties = appProperties;
    }

    public static void main(String[] args) {
        // Set sample properties programmatically to keep this example self-contained
        System.setProperty("app.name", "PropertyBindingService");
        System.setProperty("app.timeout-seconds", "45"); // Relaxed binding (kebab to camelCase)
        System.setProperty("app.security.enabled", "true");
        System.setProperty("app.security.api-key", "secret-token-123");

        SpringApplication.run(DemoApplication.class, args);
    }

    @Override
    public void run(String... args) {
        // 4. Access the bound and typed configuration values
        System.out.println("--- Bound Properties Loaded ---");
        System.out.println("App Name    : " + appProperties.name());
        System.out.println("Timeout (s) : " + appProperties.timeoutSeconds());
        System.out.println("Auth Active : " + appProperties.security().enabled());
        System.out.println("API Key     : " + appProperties.security().apiKey());
    }
}
```

## Key takeaways

* **Prefix-Based Grouping**: The `prefix` attribute binds all nested keys (e.g., `app.security.api-key`) under that namespace into a single cohesive model.
* **Relaxed Binding**: Spring Boot automatically maps kebab-case (`timeout-seconds`), snake_case (`timeout_seconds`), and camelCase (`timeoutSeconds`) transparently.
* **Immutability with Records**: In modern Spring Boot, Java `record`s can be used directly with `@ConfigurationProperties` for read-only, thread-safe configuration without boilerplate getters/setters.
* **Activation**: Properties classes are registered using `@EnableConfigurationProperties(Class.class)` or discovered automatically across the classpath using `@ConfigurationPropertiesScan`.
