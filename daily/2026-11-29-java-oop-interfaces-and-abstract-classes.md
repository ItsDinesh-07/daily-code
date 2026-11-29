# Java OOP: Interfaces and Abstract Classes

Abstract classes allow shared state and implementation for related objects, while interfaces define a strict contract of capabilities that classes must implement. This example demonstrates how a subclass can inherit behavior from an abstract class while fulfilling a functional interface.

```java
// Interface defining a capability
interface Flyable {
    void fly();
}

// Abstract class defining core identity
abstract class Bird {
    String name;
    Bird(String name) { this.name = name; }
    
    // Abstract method: subclasses MUST define how they sound
    abstract void makeSound();
    
    // Concrete method: shared logic
    void eat() { System.out.println(name + " is eating seeds."); }
}

// Concrete class extending Bird and implementing Flyable
class Eagle extends Bird implements Flyable {
    Eagle(String name) { super(name); }

    @Override
    void makeSound() { System.out.println(name + " screeches!"); }

    @Override
    public void fly() { System.out.println(name + " soars high."); }
}

public class Main {
    public static void main(String[] args) {
        Eagle e = new Eagle("Baldy");
        e.eat();       // Inherited from Bird
        e.makeSound(); // Implemented from Bird
        e.fly();       // Implemented from Flyable
    }
}
```

## Key takeaways
* **Abstract Classes** use `extends` and support state (fields) and partial implementation.
* **Interfaces** use `implements` and define a contract of methods; classes can implement multiple interfaces.
* Use abstract classes for "is-a" relationships and interfaces for "can-do" capabilities.
