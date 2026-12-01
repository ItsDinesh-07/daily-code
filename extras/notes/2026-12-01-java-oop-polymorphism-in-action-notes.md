# Notes & Interview Tips: Java OOP: Polymorphism in Action

## Common Pitfalls & Anti-Patterns

*   **Replacing Dynamic Dispatch with `instanceof` and Casting:**
    *   *Mistake:* Writing conditional blocks (`if (animal instanceof Dog) { ((Dog) animal).bark(); }`) to determine behavior based on concrete types.
    *   *Avoidance:* Define the target behavior as an abstract method or interface contract on the base type and implement it in each subclass, allowing Java's runtime method dispatch to execute the correct implementation.
*   **Accidental Overloading Instead of Overriding:**
    *   *Mistake:* Attempting to override a method but altering parameter types, generic signatures, or method name casing, resulting in an overloaded method that bypasses runtime dispatch.
    *   *Avoidance:* Always annotate intended overrides with `@Override`. This instructs the compiler to verify that the method actually overrides a superclass or interface declaration.
*   **Invoking Overridable Methods from Constructors:**
    *   *Mistake:* Calling a polymorphic method inside a parent class constructor before the subclass constructor has initialized its own fields.
    *   *Avoidance:* Never call non-`final`, non-`private` methods inside a constructor. Subclass implementations will execute against uninitialized subclass fields, producing subtle bugs or `NullPointerException`s.

## Key Interview Questions

### 1. What is the difference between static and dynamic polymorphism, and how does Java handle them?
*   **Static (Compile-Time) Polymorphism:** Implemented via **method overloading**. The compiler selects the method signature to call based on the reference type and arguments at compile time (`invokestatic` or `invokespecial`).
*   **Dynamic (Runtime) Polymorphism:** Implemented via **method overriding**. The specific implementation is resolved at runtime based on the actual object instance on the heap using dynamic dispatch (`invokevirtual` or `invokeinterface`).

### 2. Can `static`, `final`, or `private` methods participate in runtime polymorphism?
*   **No.**
    *   `private` methods are not inherited and cannot be seen by subclasses.
    *   `final` methods explicitly forbid overriding; the compiler binds them directly.
    *   `static` methods are bound to the class definition rather than an instance. Declaring an identical `static` method in a subclass results in **method hiding** (shadowing), not overriding; resolution is determined strictly by the reference type.

### 3. How does the JVM execute dynamic method dispatch under the hood?
*   When compiling polymorphic calls, the JVM emits the `invokevirtual` or `invokeinterface` bytecode instruction.
*   At runtime, the JVM looks up the method address using an internal table stored with the class metadata:
    *   **vtable (Virtual Method Table):** Used for class inheritance. Contains offsets pointing to the concrete method implementations of that class.
    *   **itable (Interface Method Table):** Used for interface dispatch, handling classes implementing multiple interfaces.
*   The JVM identifies the concrete object type on the heap, navigates to its `vtable`/`itable`, and executes the method reference located at that predetermined offset.

## Best Practices Summary

*   **Program to interfaces, not implementations:** Declare variable and return types as interfaces (e.g., `List<String> list = new ArrayList<>()`) to decouple callers from concrete subtypes.
*   **Adhere to Liskov Substitution Principle (LSP):** Ensure that subtypes preserve the behavior and contracts of their base types without throwing unexpected exceptions or weakening preconditions.
*   **Enforce `@Override` globally:** Make compiler verification mandatory for all overriding methods to prevent silent failures from signature drifts.
*   **Keep base constructors pure:** Restrict base constructor calls to `private` or `final` helper methods to protect the object lifecycle during instantiation.
*   **Design for inheritance or prohibit it:** Mark classes or methods as `final` unless they are explicitly designed, documented, and tested to be extended polymorphically.
