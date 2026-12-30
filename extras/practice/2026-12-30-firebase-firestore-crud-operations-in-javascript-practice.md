# Practice Exercises: Firebase: Firestore CRUD Operations in JavaScript

Practice creating, reading, updating, and deleting Firestore documents using the Firebase v9+ modular JavaScript SDK to build robust data-driven applications.

---

### Exercise 1: Create and Query Documents

**Task:**  
Write two functions:
1. `addBook(title, author, year)`: Adds a new document to the `books` collection with an auto-generated ID.
2. `getRecentBooks(minYear)`: Queries and logs all books where `year` is greater than or equal to `minYear`.

**Starter Code:**
```javascript
import { db } from "./firebaseConfig";
import { collection, addDoc, getDocs, query, where } from "firebase/firestore";

async function addBook(title, author, year) {
  // TODO: Add document to the "books" collection
}

async function getRecentBooks(minYear) {
  // TODO: Query and log books where year >= minYear
}
```

**Expected Solution Snippet:**
```javascript
async function addBook(title, author, year) {
  const docRef = await addDoc(collection(db, "books"), { title, author, year });
  return docRef.id;
}

async function getRecentBooks(minYear) {
  const q = query(collection(db, "books"), where("year", ">=", minYear));
  const snapshot = await getDocs(q);
  snapshot.forEach((doc) => {
    console.log(doc.id, "=>", doc.data());
  });
}
```

---

### Exercise 2: Atomic Update with Sentinel Values

**Task:**  
Create a function `registerView(postId)` that atomically increments the numeric `views` field by `1` and updates the `lastViewed` field to the server's current timestamp for a specific post document in the `posts` collection.

**Starter Code:**
```javascript
import { db } from "./firebaseConfig";
import { doc, updateDoc, increment, serverTimestamp } from "firebase/firestore";

async function registerView(postId) {
  const postRef = doc(db, "posts", postId);
  // TODO: Update 'views' atomically and set 'lastViewed' to server timestamp
}
```

**Expected Solution Snippet:**
```javascript
async function registerView(postId) {
  const postRef = doc(db, "posts", postId);
  await updateDoc(postRef, {
    views: increment(1),
    lastViewed: serverTimestamp()
  });
}
```

---

### Exercise 3: Delete a Document in a Subcollection

**Task:**  
Write a function `deleteReview(productId, reviewId)` that deletes a target review located in a nested subcollection path: `products/{productId}/reviews/{reviewId}`.

**Starter Code:**
```javascript
import { db } from "./firebaseConfig";
import { doc, deleteDoc } from "firebase/firestore";

async function deleteReview(productId, reviewId) {
  // TODO: Reference the nested document and delete it
}
```

**Expected Solution Snippet:**
```javascript
async function deleteReview(productId, reviewId) {
  const reviewRef = doc(db, "products", productId, "reviews", reviewId);
  await deleteDoc(reviewRef);
}
```

---

## Self-Check Checklist

- [ ] Do you correctly distinguish between creating documents with auto-generated IDs (`addDoc`) versus custom IDs (`setDoc`)?
- [ ] Are query constraints (`query`, `where`) constructed properly before passing them to `getDocs`?
- [ ] Did you use Firestore field sentinels (`increment()`, `serverTimestamp()`) instead of reading and recalculating values client-side?
- [ ] Are document paths correctly constructed for both root-level collections and nested subcollections using `doc()`?
