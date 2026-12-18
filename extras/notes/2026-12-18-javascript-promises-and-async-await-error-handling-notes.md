# Notes & Interview Tips: JavaScript: Promises and Async/Await Error Handling

## Common Pitfalls & Anti-Patterns

1. **Missing `await` inside `try...catch` on Return Statements**
   * *Mistake:* Writing `return promiseFunction();` inside a `try...catch` block. If the promise rejects, the error bypasses the local `catch` block because the promise was returned unsettled before the execution context exited the `try` block.
   * *Fix:* Use `return await promiseFunction();` when you need the current function's `catch` block to intercept the rejection.

2. **Async Callbacks in Synchronous Iterators (`Array.prototype.forEach`)**
   * *Mistake:* Passing an `async` function to `forEach` expecting errors to be caught by an outer `try...catch`. Since `forEach` does not await promises, errors trigger unhandled promise rejections.
   * *Fix:* Use a `for...of` loop for sequential execution with `try...catch`, or `Promise.all()` / `Promise.allSettled()` with `map()`.

3. **Swallowing Errors via Silent Catch Blocks**
   * *Mistake:* Catching an error and doing nothing or only calling `console.log()` without re-throwing or returning an explicit error state, causing downstream code to operate on undefined or invalid data.
   * *Fix:* Either handle the failure predictably (e.g., return a fallback/result object) or re-throw an augmented custom error (`throw new CustomError('Failed operation', { cause: err });`).

## Key Interview Questions

### 1. What is the difference in error handling between `.then(onSuccess, onError)` and `.then(onSuccess).catch(onError)`?
**Model Answer:** 
In `.then(onSuccess, onError)`, the `onError` callback only catches errors that occurred *prior* to that `.then()` call; it cannot catch errors thrown inside its sibling `onSuccess` callback. In contrast, `.then(onSuccess).catch(onError)` handles errors from both the upstream chain and the `onSuccess` callback itself.

### 2. How do `Promise.all()` and `Promise.allSettled()` differ when dealing with rejections?
**Model Answer:**
`Promise.all()` implements a "fail-fast" strategy: if any input promise rejects, the entire returned promise rejects immediately with that error, ignoring all other pending or resolved promises. `Promise.allSettled()` never rejects; it waits for every promise to either resolve or reject, returning an array of objects describing the outcome of each (`{status: 'fulfilled', value}` or `{status: 'rejected', reason}`).

### 3. How do you handle errors for multiple independent asynchronous operations where failure of one should not cancel the others?
**Model Answer:**
Use `Promise.allSettled()` to let all operations complete regardless of failure, then inspect the resulting array to filter out rejected items:
```javascript
const results = await Promise.allSettled(promises);
const errors = results.filter(r => r.status === 'rejected').map(r => r.reason);
const successes = results.filter(r => r.status === 'fulfilled').map(r => r.value);
```
Alternatively, attach a `.catch()` directly to each promise individually before passing them to `Promise.all()`.

## Best Practices Summary

* Always use `return await` inside a `try...catch` block if the rejection must be handled locally.
* Prefer `Promise.allSettled()` over `Promise.all()` when tasks are independent and partial success is acceptable.
* Avoid mixing `.then().catch()` syntax with `async/await` syntax in the same logical scope to maintain readability.
* Preserve stack traces by using the standard `Error` constructor options (`new Error('msg', { cause: originalError })`).
* Implement global fallback listeners (`process.on('unhandledRejection')` in Node.js, `window.addEventListener('unhandledrejection')` in browsers) for crash reporting and diagnostics.
