# Firebase Realtime Database Listener Subscription

This example demonstrates how to attach a value event listener to a specific database path. It allows your application to receive real-time updates whenever the data at that location changes.

```javascript
import { getDatabase, ref, onValue } from "firebase/database";

// Initialize the database reference
const db = getDatabase();
const starCountRef = ref(db, 'posts/post123/starCount');

// Subscribe to real-time updates
// 'onValue' triggers immediately and whenever data changes at this path
const unsubscribe = onValue(starCountRef, (snapshot) => {
  const data = snapshot.val();
  console.log("Current star count:", data);
});

// To stop listening (e.g., when a component unmounts), call the returned function
// unsubscribe();
```

## Key takeaways
* **`onValue`**: The primary method for syncing data; it keeps a persistent connection open.
* **Reactive**: The callback triggers automatically whenever the data in the database changes.
* **Cleanup**: Always store and call the returned `unsubscribe` function to prevent memory leaks in your application.
