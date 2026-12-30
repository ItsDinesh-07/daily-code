# Firebase Firestore CRUD Operations

This example demonstrates the core Firestore CRUD operations using the modular Web SDK v9+. It covers adding, reading, updating, and deleting documents within a collection.

```javascript
import { initializeApp } from "firebase/app";
import { getFirestore, collection, addDoc, getDocs, doc, updateDoc, deleteDoc } from "firebase/firestore";

// Initialize Firebase
const db = getFirestore(initializeApp({ /* your firebase config */ }));
const colRef = collection(db, "users");

async function runOperations() {
  // CREATE: Add a new document
  const docRef = await addDoc(colRef, { name: "Alice", age: 30 });
  console.log("Created ID:", docRef.id);

  // READ: Get all documents
  const snapshot = await getDocs(colRef);
  snapshot.forEach(doc => console.log(doc.id, "=>", doc.data()));

  // UPDATE: Modify specific fields
  await updateDoc(doc(db, "users", docRef.id), { age: 31 });

  // DELETE: Remove a document
  await deleteDoc(doc(db, "users", docRef.id));
}
```

## Key takeaways
* **Modular SDK:** Uses the v9+ syntax for tree-shaking and smaller bundle sizes.
* **Async/Await:** All Firestore operations are asynchronous and return Promises.
* **References:** You must create a `doc()` reference using the collection path and document ID to perform targeted updates or deletions.
* **Snapshots:** Reading data returns a `QuerySnapshot` containing documents that must be iterated over.
