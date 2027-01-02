# Notes & Interview Tips: Firebase: Firestore Querying and Filtering

## Common Pitfalls & Anti-Patterns
*   **The "N+1" Query Problem:** Developers often fetch a parent document and then loop through its ID to perform individual queries for related sub-collections. **Avoidance:** Use Collection Group queries for cross-collection data or denormalize data by embedding critical fields directly into the document.
*   **Missing Compound Indexes:** Attempting complex filters (e.g., `where('status', '==', 'active').where('createdAt', '>', date)`) without a composite index. **Avoidance:** Always monitor the browser console; Firestore provides a direct URL to generate the required index when a query fails due to missing configuration.
*   **In-Memory Filtering:** Pulling an entire collection into the client application to filter it using `Array.filter()`. **Avoidance:** This incurs massive document read costs. Always use Firestore’s server-side filtering (`where` clauses) to ensure you only pay for and download the necessary data.

## Key Interview Questions
*   **Q: What is the difference between a Collection Query and a Collection Group Query?**
    *   **A:** A Collection Query retrieves documents from a specific collection path. A Collection Group Query retrieves all documents from all collections with a specific name, regardless of their location in the hierarchy (useful for global data like "comments" across different posts).
*   **Q: How does Firestore handle queries with inequalities on multiple fields?**
    *   **A:** Firestore requires a composite index to perform inequality filters on multiple fields. If you perform an inequality on field A and an equality on field B, you need an index that covers both. Without the index, the query will fail.
*   **Q: Explain the limitations of the `OR` and `IN` queries.**
    *   **A:** `IN` and `array-contains-any` operators are limited to a maximum of 30 items per query. `OR` queries behave similarly; exceeding these limits or combining too many complex logic operations can lead to query performance degradation or syntax errors.

## Best Practices Summary
*   **Use Field Filters Sparingly:** Only fetch the exact fields you need if the SDK supports it (though Firestore is document-based, so aim for lean documents).
*   **Denormalization:** Structure data for read-efficiency rather than strict relational normalization to avoid expensive joins.
*   **Pagination:** Always use `limit()` and `startAfter()` with query cursors to avoid fetching excessively large result sets.
*   **Index Management:** Use `firestore.indexes.json` to manage indexes via version control (Firebase CLI) rather than manual console creation.
*   **Security Rules:** Remember that queries are subject to Security Rules; ensure your `allow read` logic accounts for the filtered fields to prevent unauthorized access to sensitive documents.
