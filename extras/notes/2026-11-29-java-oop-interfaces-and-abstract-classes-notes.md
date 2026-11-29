# Notes & Interview Tips: Java OOP: Interfaces and Abstract Classes

## Common Pitfalls & Anti-Patterns
*   **The "Interface Bloat" Anti-Pattern:** Creating interfaces with too many methods (violating the Interface Segregation Principle). *Avoidance:* Keep interfaces granular; split large interfaces into smaller, role-based ones.
*   **Misusing Abstract Classes for Code Sharing Only:** Using abstract classes just to share code when the sub-classes don't share a true "IS-A" (is-a-type-of) relationship. *Avoidance:* Prefer Composition over Inheritance; if the classes are unrelated, use a utility class or helper component instead.
*   **Forgetting Default Method Ambiguity:** In Java 8+, implementing two interfaces that provide the same `default` method signature causes a compilation error. *Avoidance:* Override the method explicitly in the implementing class to specify which implementation to use.

## Key Interview Questions
1.  **Q: What is the fundamental difference between an Abstract Class and an Interface?**
    *   **A:** An abstract class is meant for objects that share a common identity (IS-A relationship) and can contain state (instance variables). An interface defines a capability or behavior (CAN-DO relationship) and cannot hold state (only constants). A class can implement multiple interfaces but can extend only one abstract class.
2.  **Q: When should you prefer an Abstract Class over an Interface?**
    *   **A:** Use an abstract class when you need to share non-static, non-final fields among subclasses or when you need to provide access modifiers other than `public` for methods. It is best for defining a base template for closely related objects.
3.  **Q: Can an interface have a constructor?**
    *   **A:** No. Interfaces cannot have constructors because they cannot be instantiated and do not have instance fields that need initialization.

## Best Practices Summary
*   **Prefer Interfaces:** Design by interface to decouple implementation from definition, facilitating easier unit testing and mocking.
*   **Use Abstract Classes for Templates:** Utilize the "Template Method Pattern" in abstract classes to define the skeleton of an algorithm while leaving specific steps to subclasses.
*   **Favor Composition:** If you find yourself extending an abstract class just to reuse code, consider injecting that code via a composition object instead.
*   **Keep Interfaces Minimal:** Aim for high cohesion; an interface should represent a single, clear contract of behavior.
*   **Default Methods Sparingly:** Use `default` methods in interfaces primarily for backward compatibility when evolving existing APIs.
