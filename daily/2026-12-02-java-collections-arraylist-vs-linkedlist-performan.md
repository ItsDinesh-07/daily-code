# Java ArrayList vs. LinkedList Performance

This example demonstrates the performance difference between `ArrayList` and `LinkedList` when inserting elements at the beginning of a large collection. `ArrayList` must shift all existing elements, while `LinkedList` only updates pointers.

```java
import java.util.*;

public class CollectionPerformance {
    public static void main(String[] args) {
        int n = 50000;
        List<Integer> arrayList = new ArrayList<>();
        List<Integer> linkedList = new LinkedList<>();

        // Test ArrayList: O(n^2) due to constant index shifting
        long start = System.currentTimeMillis();
        for (int i = 0; i < n; i++) arrayList.add(0, i);
        System.out.println("ArrayList prepend: " + (System.currentTimeMillis() - start) + "ms");

        // Test LinkedList: O(n) because it only updates node pointers
        start = System.currentTimeMillis();
        for (int i = 0; i < n; i++) linkedList.add(0, i);
        System.out.println("LinkedList prepend: " + (System.currentTimeMillis() - start) + "ms");
    }
}
```

## Key takeaways
* **ArrayList** is backed by an array; inserting at the beginning requires shifting every existing element, leading to $O(n)$ time complexity per operation.
* **LinkedList** consists of nodes with pointers; inserting at the beginning is an $O(1)$ operation because it only involves updating references.
* Use `ArrayList` for frequent random access (get/set) and `LinkedList` for frequent insertions or deletions at the beginning or middle of the list.
