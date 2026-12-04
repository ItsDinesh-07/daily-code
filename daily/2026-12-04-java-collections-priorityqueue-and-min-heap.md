# Java PriorityQueue and Min-Heap

Java's `PriorityQueue` implements a priority heap data structure that functions as a min-heap by default. Elements are ordered according to their natural ordering or by a specified `Comparator`, ensuring the head of the queue is always the smallest element.

```java
import java.util.PriorityQueue;
import java.util.Queue;

public class MinHeapExample {
    public static void main(String[] args) {
        // By default, PriorityQueue orders elements naturally (min-heap for numbers)
        Queue<Integer> minHeap = new PriorityQueue<>();

        // 1. Add elements using offer() - Time Complexity: O(log n)
        System.out.println("Inserting: 40, 10, 30, 5, 20");
        minHeap.offer(40);
        minHeap.offer(10);
        minHeap.offer(30);
        minHeap.offer(5);
        minHeap.offer(20);

        // 2. Inspect the minimum element without removing it - Time Complexity: O(1)
        System.out.println("Current minimum (peek): " + minHeap.peek());

        // 3. Extract elements in sorted ascending order using poll() - Time Complexity: O(log n)
        System.out.print("Draining min-heap (poll): ");
        while (!minHeap.isEmpty()) {
            // poll() removes and returns the head (smallest element)
            System.out.print(minHeap.poll() + " ");
        }
        System.out.println();
    }
}
```

## Key takeaways

* **Default Behavior**: A standard `PriorityQueue` in Java operates as a min-heap, maintaining the smallest element at the front.
* **Performance**: `peek()` runs in $O(1)$ time, while insertion (`offer()`) and extraction (`poll()`) take $O(\log n)$ time.
* **Constraints**: `PriorityQueue` does not permit `null` elements and is not thread-safe (use `PriorityBlockingQueue` for concurrent contexts).
* **Max-Heap Conversion**: Pass `Collections.reverseOrder()` to the constructor to invert the behavior into a max-heap.
