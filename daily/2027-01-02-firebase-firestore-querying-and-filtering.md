# Firebase Firestore Querying and Filtering

This example demonstrates how to filter documents in a Firestore collection based on field values using the `where` clause and retrieve the results asynchronously.

```javascript
import { initializeApp } from "firebase/app";
import { getFirestore, collection, query, where, getDocs } from "firebase/firestore";

// Initialize Firebase
const db = getFirestore();

async function queryUsersByAge() {
  // 1. Create a reference to the 'users' collection
  const usersRef = collection(db, "users");

  // 2. Create a query against the collection: Filter for users aged 25 or older
  const q = query(usersRef, where("age", ">=", 25));

  // 3. Execute the query
  const querySnapshot = await getDocs(q);

  // 4. Iterate through the results
  querySnapshot.forEach((doc) => {
    console.log(doc.id, " => ", doc.data());
  });
}

queryUsersByAge();
```

## Key takeaways
*   **`query()`**: Combines a collection reference with one or more filter conditions.
*   **`where()`**: Defines the filtering criteria (field path, operator, and value).
*   **`getDocs()`**: Executes the query and returns a `QuerySnapshot` containing the matching documents.
*   **Indexes**: Complex queries (e.g., using range filters on multiple fields) may require manual Firestore composite indexes.
