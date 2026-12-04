# Practice Exercises: Java Collections: PriorityQueue and Min-Heap

Practice configuring, manipulating, and customizing Java's `PriorityQueue` to solve retrieval and ordering problems using min-heap and max-heap behaviors.

---

### Exercise 1: Natural Ordering Min-Heap Extraction

**Task:**
Complete the method `drainMinHeap` that takes an array of unsorted integers, adds all elements to a default `PriorityQueue`, and removes them one by one to return a list of integers sorted in ascending order.

**Starter Code:**
```java
import java.util.*;

public class MinHeapSort {
    public static List<Integer> drainMinHeap(int[] numbers) {
        // TODO: Initialize a min-heap PriorityQueue and add all elements
        // TODO: Poll elements into a result list until the queue is empty
        return null;
    }

    public static void main(String[] args) {
        int[] input = {9, 2, 7, 1, 5};
        System.out.println(drainMinHeap(input));
    }
}
```

**Expected Output:**
```text
[1, 2, 5, 7, 9]
```

---

### Exercise 2: Implementing a Max-Heap with Custom Comparator

**Task:**
By default, `PriorityQueue` functions as a min-heap. Modify the instantiation of the `PriorityQueue` to act as a max-heap and retrieve the $k$-th largest element from a stream of numbers.

**Starter Code:**
```java
import java.util.*;

public class KthLargestFinder {
    public static int findKthLargest(int[] nums, int k) {
        // TODO: Instantiate PriorityQueue as a Max-Heap
        PriorityQueue<Integer> maxHeap = null;

        for (int num : nums) {
            maxHeap.offer(num);
        }

        // TODO: Extract the first k-1 elements, then return the k-th element
        return -1;
    }

    public static void main(String[] args) {
        int[] nums = {3, 10, 4, 7, 1, 20, 15};
        int k = 3;
        System.out.println(findKthLargest(nums, k)); // Expected: 10
    }
}
```

**Solution Snippet:**
```java
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
for (int num : nums) {
    maxHeap.offer(num);
}
for (int i = 0; i < k - 1; i++) {
    maxHeap.poll();
}
return maxHeap.peek();
```

---

### Exercise 3: Custom Object Priority Scheduling

**Task:**
Create a priority processing queue for a `Job` record. Jobs with lower `priorityLevel` numbers must be processed first (min-heap). If two jobs have the same `priorityLevel`, they should be ordered alphabetically by `jobName`.

**Starter Code:**
```java
import java.util.*;

public class JobScheduler {
    record Job(String jobName, int priorityLevel) {}

    public static Queue<Job> createJobQueue() {
        // TODO: Supply a Comparator to order by priorityLevel ASC, then jobName ASC
        return null;
    }

    public static void main(String[] args) {
        Queue<Job> queue = createJobQueue();
        queue.offer(new Job("DataSync", 3));
        queue.offer(new Job("SecurityPatch", 1));
        queue.offer(new Job("Backup", 1));

        while (!queue.isEmpty()) {
            System.out.println(queue.poll());
        }
    }
}
```

**Expected Output:**
```text
Job[jobName=Backup, priorityLevel=1]
Job[jobName=SecurityPatch, priorityLevel=1]
Job[jobName=DataSync, priorityLevel=3]
```

---

## Self-Check Checklist

- [ ] Does your solution leverage default natural ordering for min-heap behavior without redundant custom comparators?
- [ ] Did you use `offer()` and `poll()` instead of `add()` and `remove()` to avoid throwing uncaught exceptions on edge cases?
- [ ] Can you implement custom sort logic using both `Comparable<T>` and lambda-based `Comparator<T>` implementations?
- [ ] Do you account for the $O(\log n)$ time complexity of insertions and deletions versus the $O(1)$ lookup for `peek()`?
