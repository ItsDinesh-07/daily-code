# Practice Exercises: Firebase: Firestore Querying and Filtering

These exercises are designed to help you master retrieving specific subsets of data from Firestore using conditional logic, ordering, and limits.

### Exercise 1: Basic Filtering
**Task:** Retrieve all documents from a collection named `products` where the `category` field is equal to `"electronics"` and the `price` is less than `500`.

**Starter Code:**
```javascript
const q = query(collection(db, "products"), /* Your code here */);
```

**Solution:**
```javascript
const q = query(collection(db, "products"), where("category", "==", "electronics"), where("price", "<", 500));
```

### Exercise 2: Ordering and Limiting
**Task:** Fetch the 5 most recently created users from the `users` collection. Assume each document has a `createdAt` timestamp field.

**Starter Code:**
```javascript
const usersRef = collection(db, "users");
const q = query(usersRef, /* Your code here */);
```

**Solution:**
```javascript
const q = query(usersRef, orderBy("createdAt", "desc"), limit(5));
```

### Exercise 3: Range Queries and Pagination
**Task:** Retrieve a paginated list of 10 tasks from the `tasks` collection where the `priority` is greater than 3, ordered by `priority` in ascending order.

**Starter Code:**
```javascript
const tasksRef = collection(db, "tasks");
const q = query(tasksRef, /* Your code here */);
```

**Solution:**
```javascript
const q = query(tasksRef, where("priority", ">", 3), orderBy("priority", "asc"), limit(10));
```

## Self-Check Checklist
* [ ] Did I remember to add the required composite index in the Firebase Console for queries involving multiple fields?
* [ ] Have I handled potential asynchronous errors using `async/await` or `.catch()` when executing `getDocs`?
* [ ] Does my query respect Firestore's limitation that range filters (>, <, >=, <=) must be on the same field as the first `orderBy` clause?
* [ ] Did I verify that the collection reference points to the correct path?
