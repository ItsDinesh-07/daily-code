# Practice Exercises: JavaScript: Promises and Async/Await Error Handling

Build confidence in managing asynchronous failures by practicing Promise `.catch()` chains, `try...catch...finally` blocks, and batch error containment strategies.

---

### Exercise 1: Handling Rejections in a Promise Chain

**Problem Task:**  
Update the `fetchUserData` function to catch any rejection from `mockApiCall`. If an error occurs, catch it and return a fallback object: `{ id: userId, status: "offline", error: error.message }`. Ensure the returned promise resolves successfully with this fallback rather than rejecting.

**Starter Code:**
```javascript
function mockApiCall(userId) {
  return new Promise((resolve, reject) => {
    if (userId <= 0) {
      reject(new Error("Invalid user ID"));
    } else {
      resolve({ id: userId, status: "active" });
    }
  });
}

function fetchUserData(userId) {
  // TODO: Call mockApiCall and handle errors using .catch()
  return mockApiCall(userId);
}
```

**Solution Snippet:**
```javascript
function fetchUserData(userId) {
  return mockApiCall(userId)
    .catch((error) => ({
      id: userId,
      status: "offline",
      error: error.message,
    }));
}

// Test call:
fetchUserData(-1).then(console.log);
// Expected Output: { id: -1, status: 'offline', error: 'Invalid user ID' }
```

---

### Exercise 2: Async/Await with `try...catch...finally` State Cleanup

**Problem Task:**  
Refactor `loadDashboardData` using `async/await`. Set `state.isLoading` to `true` at the start. If the network call fails, capture the error, set `state.error` to the error's message, and return `null`. Regardless of success or failure, ensure `state.isLoading` is set to `false` in a `finally` block.

**Starter Code:**
```javascript
const state = { isLoading: false, error: null };

async function fetchDashboard() {
  throw new Error("Service Unavailable");
}

async function loadDashboardData() {
  // TODO: Implement try...catch...finally logic
}
```

**Solution Snippet:**
```javascript
async function loadDashboardData() {
  state.isLoading = true;
  state.error = null;

  try {
    const data = await fetchDashboard();
    return data;
  } catch (err) {
    state.error = err.message;
    return null;
  } finally {
    state.isLoading = false;
  }
}

// Execution verification:
loadDashboardData().then((result) => {
  console.log({ result, state });
});
// Expected Output: { result: null, state: { isLoading: false, error: 'Service Unavailable' } }
```

---

### Exercise 3: Resilient Batch Requests with `Promise.allSettled`

**Problem Task:**  
Write an `async` function `fetchBatch(ids)` that accepts an array of numeric IDs and fetches each using `fetchItem(id)`. Use `Promise.allSettled` so that a single failure does not abort the entire batch. Return an object separating successes and errors: `{ successful: [...values], failed: [...reasons] }`.

**Starter Code:**
```javascript
function fetchItem(id) {
  return new Promise((resolve, reject) => {
    id % 2 === 0 ? resolve(`Item ${id}`) : reject(new Error(`Failed ${id}`));
  });
}

async function fetchBatch(ids) {
  // TODO: Use Promise.allSettled to partition results into successful and failed lists
}
```

**Solution Snippet:**
```javascript
async function fetchBatch(ids) {
  const results = await Promise.allSettled(ids.map((id) => fetchItem(id)));

  return results.reduce(
    (acc, result) => {
      if (result.status === "fulfilled") {
        acc.successful.push(result.value);
      } else {
        acc.failed.push(result.reason.message);
      }
      return acc;
    },
    { successful: [], failed: [] }
  );
}

// Test call:
fetchBatch([1, 2, 3, 4]).then(console.log);
// Expected Output: { successful: ['Item 2', 'Item 4'], failed: ['Failed 1', 'Failed 3'] }
```

---

## Self-Check Checklist

- [ ] Do your `.catch()` handlers either return a recovery value or explicitly rethrow via `throw err` if the failure should bubble up?
- [ ] Are transient flags (such as `loading` indicators or file handles) cleaned up inside `finally` blocks rather than duplicated in `try` and `catch` blocks?
- [ ] Do you know when to use `Promise.allSettled` instead of `Promise.all` to avoid "fail-fast" behavior in concurrent requests?
- [ ] Did you remember that an unhandled rejection inside an `async` function returns a rejected Promise rather than crashing immediately as a synchronous exception?
