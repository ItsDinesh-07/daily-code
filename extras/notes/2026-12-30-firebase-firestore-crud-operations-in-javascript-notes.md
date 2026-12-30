# Notes & Interview Tips: Firebase: Firestore CRUD Operations in JavaScript

## Common Pitfalls & Anti-Patterns

*   **Over-fetching Data:** Retrieving entire documents or large collections when only a specific field is needed. **Fix:** Use `select()` queries to fetch only necessary fields and use limiters (`limit()`) to paginate large datasets.
*   **Neglecting Asynchronous Handling:** Forgetting that all Firestore operations return Promises. This leads to race conditions or unhandled rejections. **Fix:** Always use `async/await` within a `try/catch` block to ensure errors are captured and the UI remains consistent.
*   **Ignoring Security Rules:** Relying on client-side logic to protect data. **Fix:** Never assume client-side code is secure; define granular Firestore Security Rules based on user authentication and data ownership.

## Key Interview Questions

*   **Q: What is the difference between `addDoc()` and `setDoc()`?**
    *   **A:** `addDoc()` generates a random unique ID for the document automatically within a collection. `setDoc()` requires you to specify the document ID manually, which is ideal for overwriting existing documents or using custom identifiers.
*   **Q: How do you handle real-time updates versus one-time fetches?**
    *   **A:** Use `getDoc()` or `getDocs()` for one-time data snapshots when real-time updates aren't necessary. Use `onSnapshot()` to attach a listener that pushes data updates to the client whenever the Firestore data changes.
*   **Q: What is the benefit of using Batch Writes in Firestore?**
    *   **A:** Batch writes allow you to execute multiple write operations (set, update, delete) as a single atomic unit. If any operation in the batch fails, none of them are applied, ensuring data integrity across related documents.

## Best Practices Summary

*   **Use Modular SDK:** Always prefer the Firebase v9+ modular SDK for better tree-shaking and smaller bundle sizes.
*   **Data Structure:** Model data for your queries (denormalization) rather than normalizing for relational database constraints.
*   **Error Handling:** Always implement meaningful error messaging for users and logging for developers during CRUD operations.
*   **Idempotency:** When using `setDoc` with `merge: true`, ensure your logic handles partial updates without accidentally overwriting nested fields you intended to keep.
*   **Query Indexes:** Be aware of composite index requirements; Firestore will provide a console link to generate them if a query fails due to a missing index.
