# Practice Exercises: Java OOP: Interfaces and Abstract Classes
Apply your knowledge of abstraction, inheritance, and interface implementation by building robust, extensible Java class hierarchies.

### Exercise 1: Abstract Classes and Method Overriding
**Problem Task:** Create an abstract class `Employee` with abstract method `calculateSalary()`. Then, create a concrete subclass `FullTimeEmployee` that implements the method and returns a fixed salary of 5000.0.

**Starter Code:**
```java
abstract class Employee {
    String name;
    // TODO: Add constructor and abstract method calculateSalary
}

class FullTimeEmployee extends Employee {
    // TODO: Implement calculateSalary
}
```

**Solution Snippet:**
```java
abstract class Employee {
    String name;
    public Employee(String name) { this.name = name; }
    public abstract double calculateSalary();
}

class FullTimeEmployee extends Employee {
    public FullTimeEmployee(String name) { super(name); }
    @Override
    public double calculateSalary() { return 5000.0; }
}
```

---

### Exercise 2: Implementing Multiple Interfaces
**Problem Task:** Create two interfaces, `Flyable` (with method `fly()`) and `Swimmable` (with method `swim()`). Create a class `Duck` that implements both interfaces and prints appropriate actions for each.

**Starter Code:**
```java
interface Flyable { void fly(); }
interface Swimmable { void swim(); }

class Duck /* TODO: Implement interfaces */ {
    // TODO: Provide method implementations
}
```

**Solution Snippet:**
```java
class Duck implements Flyable, Swimmable {
    @Override
    public void fly() { System.out.println("Duck is flying"); }
    @Override
    public void swim() { System.out.println("Duck is swimming"); }
}
```

---

### Exercise 3: Default Methods and Polymorphism
**Problem Task:** Add a `default` method `logStatus()` inside an interface `Loggable` that prints `"Status: Active"`. Create a class `Server` that implements `Loggable` without overriding the default method, and test it polymorphically.

**Starter Code:**
```java
interface Loggable {
    // TODO: Add default method logStatus()
}

class Server implements Loggable {
    // Class body
}
```

**Solution Snippet:**
```java
interface Loggable {
    default void logStatus() {
        System.out.println("Status: Active");
    }
}

class Server implements Loggable {}

// Test usage:
// Loggable server = new Server();
// server.logStatus(); // Output: Status: Active
```

## Self-Check Checklist
- [ ] Can you explain the key difference between when to use an abstract class versus an interface?
- [ ] Did you remember to use the `@Override` annotation when implementing interface or abstract methods?
- [ ] Can a class implement multiple interfaces while extending only a single abstract class?
- [ ] Do you know how default interface methods help with backwards compatibility?
