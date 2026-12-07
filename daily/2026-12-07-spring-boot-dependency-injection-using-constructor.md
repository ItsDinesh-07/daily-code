# Spring Boot Constructor Injection Example

This example demonstrates modern Spring Boot dependency injection using constructor-based injection. Constructor injection is recommended because it enables immutability and simplifies unit testing.

```java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }

    // A simple service bean
    @Service
    public static class GreetingService {
        public String getGreeting() {
            return "Hello from Constructor Injection!";
        }
    }

    // Component using Constructor Injection
    @Service
    public static class MyBean {
        
        private final GreetingService greetingService;

        // @Autowired is optional here since Spring 4.3+ for single constructors
        public MyBean(GreetingService greetingService) {
            this.greetingService = greetingService;
        }

        public void printGreeting() {
            System.out.println(greetingService.getGreeting());
        }
    }

    // Run the logic upon application startup
    @Bean
    CommandLineRunner runner(MyBean myBean) {
        return args -> myBean.printGreeting();
    }
}
```

## Key takeaways
* **Immutability:** Fields injected via constructors can be marked `final`, ensuring thread safety and preventing reassignment.
* **Optional `@Autowired`:** Spring automatically resolves and injects parameters for single-constructor classes without needing explicit annotations.
* **Testability:** Dependencies can be easily mocked and passed manually into the constructor during unit testing without starting the Spring context.
