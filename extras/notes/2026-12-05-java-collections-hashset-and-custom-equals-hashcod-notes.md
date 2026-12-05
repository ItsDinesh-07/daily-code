# Notes & Interview Tips: Java Collections: HashSet and Custom Equals/HashCode

## Common Pitfalls & Anti-Patterns
*   **Inconsistency:** Implementing `equals()` without `hashCode()` (or vice-versa). This breaks the contract: `a.equals(b)` must imply `a.hashCode() == b.hashCode()`. If ignored, objects will be "lost" in a `HashSet` because they will be placed in different buckets.
*   **Mutable Fields in HashCode:** Using fields that change over time (e.g., a `score` or `status` field) to calculate the `hashCode`. If the object's hash changes while inside the `HashSet`, the internal bucket index becomes incorrect, making the object unreachable via `contains()` or `remove()`.
*   **Performance Bottleneck:** Creating a "poor" hash function that produces many collisions (e.g., returning a constant integer). This degrades `HashSet` operations from O(1) to O(n) as the set effectively becomes a linked list.

## Key Interview Questions
1.  **What happens if I don't override `hashCode()`?**
    *   *Answer:* The `HashSet` will use the default `Object.hashCode()` (usually the memory address). Two distinct objects representing the same logical data will have different hashes, allowing duplicates in the `HashSet` and breaking the intended behavior.
2.  **Why must `equals()` be reflexive, symmetric, transitive, and consistent?**
    *   *Answer:* The `HashSet` relies on the mathematical properties of equivalence relations to partition elements into buckets. Violating these ensures that `contains()` returns inconsistent results depending on the order of insertion or the current state of the internal array.
3.  **How do you handle null values in `hashCode()`?**
    *   *Answer:* Use `java.util.Objects.hash()` or `Objects.hashCode(field)`, which safely handle nulls by treating them as 0, preventing `NullPointerException` during the calculation.

## Best Practices Summary
*   **Override Both:** Always override both `equals()` and `hashCode()` together using IDE-generated methods or `Objects.hash()`/`Objects.equals()`.
*   **Immutability:** Use immutable fields (like `final` variables) to generate your `hashCode` to ensure the value remains stable for the object's lifetime.
*   **Consistent Fields:** Ensure that the same fields used in `equals()` are used in `hashCode()`.
*   **Performance:** Use prime numbers in your `hashCode` algorithm to minimize collisions and distribute objects evenly across buckets.
