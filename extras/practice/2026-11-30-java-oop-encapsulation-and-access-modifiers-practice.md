# Practice Exercises: Java OOP: Encapsulation and Access Modifiers

This section focuses on applying access control principles to enforce data integrity and restrict direct access to class members.

### Exercise 1: Enforcing Private Fields
**Task:** Create a class `BankAccount` with a private `balance` field. Implement a public `deposit` method that prevents negative deposits and a getter method to view the balance.

**Starter Code:**
```java
public class BankAccount {
    private double balance;
    // Add constructor, deposit method, and getter here
}
```
**Expected Outcome:** `account.deposit(-50)` should print an error message, while `account.deposit(100)` should update the balance.

---

### Exercise 2: Implementing Getter and Setter Logic
**Task:** Create a `Student` class with a private `gpa` field. Use a setter to ensure the GPA is only set if it is between 0.0 and 4.0. If the value is invalid, set it to 0.0.

**Starter Code:**
```java
public class Student {
    private double gpa;
    public void setGpa(double gpa) {
        // Implement validation logic here
    }
}
```
**Assertion:** `student.setGpa(5.0)` results in a `gpa` value of `0.0`, while `student.setGpa(3.5)` results in `3.5`.

---

### Exercise 3: Understanding Access Levels
**Task:** Create a class `Config` with a `private` string `apiKey` and a `public` string `appName`. Attempt to access these fields from a separate `Main` class and explain why the code fails when trying to access `apiKey`.

**Starter Code:**
```java
public class Config {
    private String apiKey = "SECRET_123";
    public String appName = "MyApp";
}

public class Main {
    public static void main(String[] args) {
        Config c = new Config();
        System.out.println(c.appName); 
        // System.out.println(c.apiKey); // Why does this cause a compiler error?
    }
}
```
**Expected Solution:** Accessing `c.apiKey` throws a compiler error because `private` members are not visible outside the class they are defined in.

## Self-Check Checklist
* [ ] Did I use the `private` keyword for all internal class state fields?
* [ ] Do my setter methods contain validation logic to protect the object's state?
* [ ] Did I use `public` getters to provide controlled read-only access where appropriate?
* [ ] Can I identify which access modifier is needed based on whether a member should be internal or external?
