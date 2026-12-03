# Java HashMap: Internal Mechanics and Usage

The `HashMap` stores key-value pairs using a hashing algorithm to map keys to "buckets" in an internal array. When collisions occur, it uses linked lists or red-black trees to store multiple entries at the same index.

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapExample {
    public static void main(String[] args) {
        // Initialize HashMap with initial capacity and load factor (default 0.75)
        Map<String, Integer> inventory = new HashMap<>();

        // put(): Calculates hash(key), finds index, and stores Entry object
        inventory.put("Apple", 10);
        inventory.put("Banana", 20);

        // Collision Handling: If two keys result in the same index,
        // HashMap chains them (linked list) or uses a tree if the bucket grows.
        inventory.put("Cherry", 30);

        // get(): Calculates hash(key) to jump directly to the bucket, 
        // then uses .equals() to find the correct value in that bucket.
        System.out.println("Apples count: " + inventory.get("Apple"));

        // Iteration
        for (Map.Entry<String, Integer> entry : inventory.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }
    }
}
```

## Key takeaways
* **O(1) Performance:** Provides constant-time performance for `get` and `put` operations on average.
* **Hashing:** Uses `hashCode()` to determine bucket index and `equals()` to handle collisions.
* **Dynamic Resizing:** Automatically resizes (rehashes) its internal array when the load factor threshold is exceeded.
* **Null Keys:** Allows one `null` key and multiple `null` values.
