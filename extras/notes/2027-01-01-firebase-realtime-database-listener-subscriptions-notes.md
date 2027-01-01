# Notes & Interview Tips: Firebase: Realtime Database Listener Subscriptions

## Common Pitfalls & Anti-Patterns

1. **Listener Leaks on Lifecycle Teardown:**
   * *Problem:* Attaching listeners without unbinding them when components or views unmount (e.g., omitting the cleanup function in React's `useEffect` or lifecycle hooks like `onDestroy`).
   * *Fix:* Store the unsubscribe function or reference and call `unsubscribe()` or `ref.off(...)` on teardown to close connections and prevent memory leaks.

2. **Subscribing to Root or High-Level Nodes (Over-fetching):**
   * *Problem:* Attaching an `onValue` listener to a parent path containing deep sub-trees (e.g., `/users`). Firebase downloads the entire sub-tree whenever *any* child node changes.
   * *Fix:* Denormalize data, flatten the database structure, and bind listeners strictly to leaf paths or targeted records.

3. **Using `value` Instead of Child Events for Lists:**
   * *Problem:* Using `onValue` on a large collection causes the entire list to be re-downloaded and re-evaluated on every single item mutation.
   * *Fix:* Use granular child listeners (`onChildAdded`, `onChildChanged`, `onChildRemoved`, `onChildMoved`) for collections to receive only incremental mutations.

---

## Key Interview Questions

### 1. What is the difference between `onValue()` and child event listeners (`onChildAdded`, `onChildChanged`), and when should you use each?
* **Answer:** `onValue()` returns a static snapshot of the entire node and its children on every change, making it suitable for single entities or small, atomic state objects. Child listeners fire individually per affected item (`added`, `changed`, `removed`, `moved`), drastically reducing payload sizes and allowing localized client-side updates. Use child listeners for collections, message feeds, and large lists.

### 2. How do you implement a one-time read versus a persistent listener, and what are the performance implications?
* **Answer:** Use `get()` (or `once('value')` in legacy SDKs) for a one-time read, and `onValue()` or child listeners for persistent streams. `get()` fetches data and does not maintain the active observer, reducing WebSocket overhead. However, attaching an active listener and immediately detaching it manually is an anti-pattern; `get()` should be used instead, noting that `get()` verifies server-side permissions and checks the cache first if offline.

### 3. How do Realtime Database subscriptions handle latency compensation and offline persistence?
* **Answer:** The Firebase SDK writes changes to an internal queue and triggers local listeners immediately with optimistic state updates (latency compensation). If offline persistence is enabled, writes persist to disk across app restarts. Once reconnected, the client synchronizes the write queue with the server; listeners will only fire again if the canonical server response diverges from the optimistic local state.

---

## Best Practices Summary

* **Clean Up Explicitly:** Always return unsubscribe handlers in component lifecycle teardowns to prevent zombie listeners and memory leaks.
* **Flatten Data Structures:** Avoid nesting collections within collections; keep data flat so queries and subscriptions remain narrow.
* **Apply Query Limits:** Restrict subscription scope using query constraints like `limitToLast(n)`, `orderByChild()`, and `equalTo()`.
* **Use `get()` for Static Reads:** Never establish a real-time subscription for data that does not need dynamic synchronization.
* **Handle Error Callbacks:** Always provide the cancel/error callback in listener subscriptions to capture permission failures (e.g., Firebase Security Rules rejections).
