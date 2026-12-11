# Practice Exercises: Spring Boot: Configuration Properties with @ConfigurationProperties

Master type-safe configuration in Spring Boot by practicing hierarchical property mapping, Bean Validation integration, and immutable records.

---

### Exercise 1: Hierarchical Property Binding

**Problem Task:**  
Create a configuration property class that binds to the prefix `app.service`. The class must support a top-level `timeout` (in milliseconds) and a nested `Auth` object containing `apiKey` (String) and `retries` (int).

**Starter Scenario:**  
`application.yml`:
```yaml
app:
  service:
    timeout: 5000
    auth:
      api-key: "secret-token-xyz"
      retries: 3
```

Starter Class:
```java
package com.example.config;

// TODO: Add required Spring Boot annotations and nested structure
public class ServiceProperties {
    private int timeout;
    // TODO: Define nested Auth object and accessors
}
```

**Expected Solution Snippet:**
```java
package com.example.config;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

@Component
@ConfigurationProperties(prefix = "app.service")
public class ServiceProperties {
    private int timeout;
    private Auth auth = new Auth();

    public static class Auth {
        private String apiKey;
        private int retries;

        public String getApiKey() { return apiKey; }
        public void setApiKey(String apiKey) { this.apiKey = apiKey; }
        public int getRetries() { return retries; }
        public void setRetries(int retries) { this.retries = retries; }
    }

    public int getTimeout() { return timeout; }
    public void setTimeout(int timeout) { this.timeout = timeout; }
    public Auth getAuth() { return auth; }
    public void setAuth(Auth auth) { this.auth = auth; }
}
```

---

### Exercise 2: Enforcing Property Validation

**Problem Task:**  
Enable JSR-380 validation on a configuration properties class. Ensure that application startup fails if `host` is blank or `port` is outside the range of `1024` to `65535`.

**Starter Code:**
```java
package com.example.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "server.node")
public class ServerNodeProperties {
    private String host;
    private int port;

    // Getters and setters omitted
}
```

**Expected Solution Snippet:**
```java
package com.example.config;

import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties(prefix = "server.node")
public class ServerNodeProperties {

    @NotBlank(message = "Host must not be blank")
    private String host;

    @Min(value = 1024, message = "Port must be at least 1024")
    @Max(value = 65535, message = "Port cannot exceed 65535")
    private int port;

    public String getHost() { return host; }
    public void setHost(String host) { this.host = host; }
    public int getPort() { return port; }
    public void setPort(int port) { this.port = port; }
}
```

---

### Exercise 3: Immutable Configuration via Java Records

**Problem Task:**  
Convert a standard mutable properties class into an immutable Java Record using constructor binding. Register the record in a configuration class using `@EnableConfigurationProperties` instead of declaring it as a `@Component`.

**Starter Scenario:**  
`application.properties`:
```properties
database.pool.size=20
database.pool.idle-timeout=30000
```

**Expected Solution Snippet:**
```java
package com.example.config;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Configuration;

@ConfigurationProperties(prefix = "database.pool")
public record DatabasePoolProperties(int size, long idleTimeout) {}

@Configuration
@EnableConfigurationProperties(DatabasePoolProperties.class)
class DatabaseConfiguration {
    // DatabasePoolProperties is now available for dependency injection
}
```

---

## Self-Check Checklist

- [ ] Does your properties class either have `@Component` or get registered through `@EnableConfigurationProperties` / `@ConfigurationPropertiesScan`?
- [ ] Are properties written in `kebab-case` inside configuration files properly bound to `camelCase` fields in Java?
- [ ] Is `@Validated` placed on the root properties class when using Jakarta/Hibernate Bean Validation constraints?
- [ ] If using immutable records, are you relying on constructor binding rather than standard setter injection?
