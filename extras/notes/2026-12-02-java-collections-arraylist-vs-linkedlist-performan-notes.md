# Notes & Interview Tips: Java Collections: ArrayList vs LinkedList Performance

## Common Pitfalls & Anti-Patterns
* **Using `LinkedList` for Random Access:** Accessing elements by index via `get(int index)` on a `LinkedList` is $O(n)$ because it traverses the list from the beginning or end. *Avoid this by defaulting to `ArrayList` unless frequent mid-list insertions/deletions are required.*
* **Ignoring Memory Overhead in `LinkedList`:** Every node in a `LinkedList` requires extra memory for two pointer references (`next` and `prev`) plus the wrapper object overhead. *Avoid memory bloat with large datasets by using `ArrayList` or primitive collections (e.g., Trove/Eclipse Collections).*
* **Failing to Pre-size `ArrayList`:** Adding millions of elements to a default-sized `ArrayList` triggers frequent array resizing and copying ($O(n)$ reallocations). *Always initialize with an expected capacity (`new ArrayList<>(capacity)`) if the final size is known.*

## Key Interview Questions
* **Question 1:** Under the hood, how do `ArrayList` and `LinkedList` store data, and how does this impact their time complexities for `get(int index)`, `add(E e)` (at the end), and `add(int index, E e)` (at an arbitrary index)?
  * **Model Answer:** `ArrayList` uses a contiguous dynamic array, making random access (`get`) $O(1)$ and appending to the end (`add`) $O(1)$ amortized (due to resizing). However, inserting at an arbitrary index requires shifting elements, taking $O(n)$. `LinkedList` uses a doubly-linked list of nodes. Random access (`get`) requires traversal, taking $O(n)$. Appending to the end is $O(1)$ (if a tail pointer is maintained), and inserting at a specific index is $O(n)$ to find the node, though the actual pointer rewiring is $O(1)$ once the position is reached.
* **Question 2:** When would you explicitly choose a `LinkedList` over an `ArrayList` in a production application?
  * **Model Answer:** You should choose `LinkedList` only when you need constant-time insertions and removals *at known iterator positions* (e.g., implementing a custom queue/deque or performing heavy stream-like mutations while iterating via `ListIterator`). In practice, `ArrayDeque` is usually preferred over `LinkedList` for queue operations due to better cache locality and lower memory overhead.
* **Question 3:** Explain how CPU caching (locality of reference) affects the performance of `ArrayList` vs `LinkedList`.
  * **Model Answer:** `ArrayList` stores elements in contiguous memory locations, which allows the CPU to load sequential elements into cache lines (spatial locality), resulting in extremely fast iteration and search times. `LinkedList` nodes are scattered randomly across the heap, causing frequent CPU cache misses and pointer-chasing overhead, which severely degrades performance despite theoretical Big-O equivalencies in certain traversal scenarios.

## Best Practices Summary
* Default to `ArrayList` for 95% of use cases due to superior CPU cache locality and $O(1)$ random access.
* Pre-allocate `ArrayList` initial capacity when the upper bound of elements is known to eliminate reallocation overhead.
* Use `LinkedList` (or better, `ArrayDeque`) strictly for Queue/Deque implementations where insertions/deletions happen at the ends.
* Avoid using `LinkedList` index-based iteration (`for (int i = 0; i < list.size(); i++)`); use enhanced for-loops or `Iterator` if `LinkedList` must be used.
