# Practice Exercises: Java Collections: HashMap Internal Mechanics and Usage

Test and reinforce your understanding of hash collisions, bucket indexing, key immutability, and the `equals`/`hashCode` contract within Java's `HashMap`.

---

### Exercise 1: Fix the Broken `equals` and `hashCode` Contract

**Problem Task:**  
The `EmployeeId` class overrides `equals()` but fails to override `hashCode()`. As a result, retrieving an entry using an identically valued key returns `null`. Implement the missing `hashCode()` method using `java.util.Objects` so that bucket distribution is consistent with equality.

**Starter Code:**
```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

public class KeyContractExercise {
    static class EmployeeId {
        private final String department;
        private final int idNumber;

        public EmployeeId(String department, int idNumber) {
            this.department = department;
            this.idNumber = idNumber;
        }

        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (!(o instanceof EmployeeId)) return false;
            EmployeeId that = (EmployeeId) o;
            return idNumber == that.idNumber && Objects.equals(department, that.department);
        }

        // TODO: Implement hashCode() according to the Java contract
    }

    public static void main(String[] args) {
        Map<EmployeeId, String> roster = new HashMap<>();
        roster.put(new EmployeeId("ENG", 101), "Alice Smith");

        // Fails and prints null without proper hashCode()
        String employee = roster.get(new EmployeeId("ENG", 101));
        System.out.println("Found: " + employee);
    }
}
```

**Solution Snippet:**
```java
@Override
public int hashCode() {
    return Objects.hash(department, idNumber);
}
```
**Expected Output:**
```text
Found: Alice Smith
```

---

### Exercise 2: Diagnose and Prevent the Mutable Key Trap

**Problem Task:**  
When mutable fields that determine a key's `hashCode` are modified after insertion into a `HashMap`, the key remains trapped in its original bucket. Subsequent lookups fail because the new hash points to a different bucket index. Refactor `AccountKey` to enforce immutability so mutations after insertion are impossible at compile-time.

**Starter Code:**
```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

public class MutableKeyExercise {
    static class AccountKey {
        private String accountCode; // Mutable field causes lookup failure when changed

        public AccountKey(String accountCode) {
            this.accountCode = accountCode;
        }

        public void setAccountCode(String accountCode) {
            this.accountCode = accountCode;
        }

        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (!(o instanceof AccountKey)) return false;
            AccountKey that = (AccountKey) o;
            return Objects.equals(accountCode, that.accountCode);
        }

        @Override
        public int hashCode() {
            return Objects.hash(accountCode);
        }
    }

    public static void main(String[] args) {
        Map<AccountKey, Double> balances = new HashMap<>();
        AccountKey key = new AccountKey("ACC-001");
        balances.put(key, 5000.0);

        // Mutating key state after insertion
        key.setAccountCode("ACC-002");

        // Fails: returns null because the bucket index changed
        System.out.println("Balance: " + balances.get(key));
    }
}
```

**Solution Snippet:**
```java
// Refactor to an immutable record or declare fields final without setters:
public record AccountKey(String accountCode) {
    public AccountKey {
        Objects.requireNonNull(accountCode, "accountCode cannot be null");
    }
}
```
**Expected Assertion:**
Compile-time prevention of mutation; keys remain immutable and guaranteed to map to their original insertion bucket throughout their lifecycle.

---

### Exercise 3: Optimize Initial Capacity to Avoid Rehashing

**Problem Task:**  
A `HashMap` rehashes all elements and doubles its internal table array when `size > capacity * loadFactor`. If you know your map will hold exactly 60,000 entries and use the default load factor (0.75), calculate and set the exact initial capacity required so that the map undergoes zero resize/rehash operations during population.

**Starter Code:**
```java
import java.util.HashMap;
import java.util.Map;

public class CapacityExercise {
    public static void main(String[] args) {
        int expectedEntries = 60_000;
        float loadFactor = 0.75f;

        // TODO: Compute the minimal initial capacity that prevents any resizing
        int initialCapacity = 0; 

        Map<Integer, String> map = new HashMap<>(initialCapacity, loadFactor);
        for (int i = 0; i < expectedEntries; i++) {
            map.put(i, "Value" + i);
        }
        System.out.println("Loaded " + map.size() + " items successfully.");
    }
}
```

**Solution Snippet:**
```java
// Calculation: capacity >= expectedEntries / loadFactor
// Java 19+: Map<Integer, String> map = HashMap.newHashMap(expectedEntries);
// Pre-Java 19 formula:
int initialCapacity = (int) Math.ceil(expectedEntries / loadFactor) + 1; // 80001 (internally rounded up to 131072 by HashMap)
Map<Integer, String> map = new HashMap<>(initialCapacity, loadFactor);
```
**Expected Output:**
```text
Loaded 60000 items successfully.
```

---

## Self-Check Checklist

- [ ] Does your custom key class ensure equal objects always return identical `hashCode()` values?
- [ ] Are all fields used inside `hashCode()` and `equals()` marked `final` or encapsulated in an immutable record?
- [ ] Do you account for the load factor threshold (`expectedEntries / loadFactor`) when sizing maps to prevent expensive table resizing?
- [ ] Can you explain why HashMap converts a bucket from a linked list to a Red-Black Tree (`TreeNode`) when the bucket length reaches 8 and the table capacity is at least 64?
