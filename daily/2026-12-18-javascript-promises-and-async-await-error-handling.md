# JavaScript: Promises and Async/Await Error Handling

JavaScript handles asynchronous errors using `.catch()` methods on Promises or `try...catch` blocks within `async` functions. Utilizing `try...catch` with `async/await` allows developers to handle asynchronous rejections and synchronous runtime exceptions uniformly, preventing unhandled promise rejections and application crashes.

```javascript
// Simulates an asynchronous API request that resolves or rejects
function fetchUserData(userId) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (userId <= 0) {
        reject(new Error("Invalid ID: User ID must be positive."));
      } else if (userId === 404) {
        reject(new Error("User not found."));
      } else {
        resolve({ id: userId, name: "Alice", role: "Engineer" });
      }
    }, 100);
  });
}

// Handles asynchronous errors using standard try...catch...finally syntax
async function getUserProfile(userId) {
  console.log(`Fetching profile for User ${userId}...`);

  try {
    // If the promise rejects, execution immediately jumps to the catch block
    const user = await fetchUserData(userId);
    console.log(`Success: Loaded ${user.name} (${user.role})`);
    return user;
  } catch (error) {
    // Handles both promise rejections and unexpected synchronous runtime errors
    console.error(`Caught Error [User ${userId}]: ${error.message}`);
    return null;
  } finally {
    // Always runs regardless of resolution or rejection (ideal for cleanup)
    console.log(`Cleanup: Finished attempt for User ${userId}.`);
  }
}

// Runnable demonstration
async function runDemo() {
  // 1. Successful execution
  await getUserProfile(1);

  // 2. Handled rejection via try...catch
  await getUserProfile(-5);

  // 3. Alternative: Catching errors at the invocation level using .catch()
  getUserProfile(404)
    .then((result) => console.log("Final result:", result))
    .catch((err) => console.error("Top-level catch:", err));
}

runDemo();
```

## Key takeaways

* `try...catch` enables synchronous-looking error handling for asynchronous code when paired with `await`.
* An `await` expression converts a Promise rejection into a throwable exception that jumps directly to the nearest `catch` block.
* The `finally` block runs unconditionally after resolution or rejection, making it ideal for tasks like resetting UI spinners or closing connections.
* Uncaught errors inside an `async` function cause that function's returned Promise to reject, which must then be handled by the caller.
