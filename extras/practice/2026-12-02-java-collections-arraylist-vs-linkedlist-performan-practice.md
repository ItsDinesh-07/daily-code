# Practice Exercises: Java Collections: ArrayList vs LinkedList Performance

This section provides hands-on exercises to help you analyze and compare the performance characteristics of `ArrayList` and `LinkedList` under different operational workloads.

### Exercise 1: Sequential Access Comparison
**Task:** Measure and compare the time taken to iterate through 100,000 elements using a standard `for` loop (by index) for both `ArrayList` and `LinkedList`.
**Starter Code:**
```java
List<Integer> list = new ArrayList<>(); // Swap with LinkedList
// Fill list with 100,000 integers
long start = System.nanoTime();
for (int i = 0; i < list.size(); i++) { list.get(i); }
long end = System.nanoTime();
```
**Expected Outcome:** You will observe that `ArrayList` performs in $O(n)$ time while `LinkedList` performs in $O(n^2)$ time due to node traversal for each index lookup.

### Exercise 2: Arbitrary Insertion Performance
**Task:** Insert 10,000 elements at the beginning (index 0) of both lists. Compare the execution time to demonstrate the cost of shifting elements vs. node relinking.
**Starter Code:**
```java
List<Integer> list = new ArrayList<>(); // Compare with LinkedList
for (int i = 0; i < 10000; i++) {
    list.add(0, i);
}
```
**Expected Outcome:** `LinkedList` will be significantly faster because it only requires pointer updates, whereas `ArrayList` must shift every existing element in the array for every insertion.

### Exercise 3: Memory Overhead Analysis
**Task:** Create an `ArrayList` and a `LinkedList` each containing 1,000,000 `Integer` objects. Calculate the memory consumption using `Runtime.getRuntime().totalMemory() - Runtime.getRuntime().freeMemory()`.
**Starter Code:**
```java
// Hint: Run these separately to avoid interference
List<Integer> list = new LinkedList<>(); 
for(int i=0; i<1000000; i++) list.add(i);
// Calculate memory usage after System.gc()
```
**Expected Outcome:** `LinkedList` will show higher memory usage due to the storage of `Node` objects containing references for `prev`, `next`, and the element itself.

## Self-Check Checklist
*   [ ] Can I explain why `ArrayList.get(i)` is $O(1)$ and `LinkedList.get(i)` is $O(n)$?
*   [ ] Do I understand why `ArrayList` is generally preferred for cache locality and random access?
*   [ ] Can I identify when to use `LinkedList` (e.g., frequent additions/removals at both ends)?
*   [ ] Have I verified that `ArrayList` performance drops when the internal array needs to be resized?
