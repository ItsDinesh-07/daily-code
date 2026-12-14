# Notes & Interview Tips: React (Vite): Side Effects with useEffect Hook

## Common Pitfalls & Anti-Patterns

1. **Using `useEffect` for Derived State**
   * *Mistake:* Storing data in state and syncing another state variable inside `useEffect` when props or state change (e.g., updating `fullName` when `firstName` changes). This causes redundant renders and state desynchronization.
   * *Fix:* Calculate derived values directly during render (`const fullName = firstName + ' ' + lastName;`) or wrap heavy computations in `useMemo`.

2. **Missing Cleanup Functions & Race Conditions**
   * *Mistake:* Initiating async tasks, event listeners, or timers without returning a cleanup function. In Vite (React 18 Strict Mode), components mount, unmount, and remount in development, causing memory leaks, duplicate subscriptions, and race conditions where slower requests overwrite newer ones.
   * *Fix:* Return a teardown function to clean up subscriptions or abort ongoing fetch requests using an `AbortController`.

3. **Stale Closures & Dependency Array Lying**
   * *Mistake:* Omitting state, props, or callback functions from the dependency array to prevent an effect from re-running, which causes the effect to capture outdated variables from previous renders.
   * *Fix:* Include all reactive values in the dependency array. If an effect triggers unnecessary renders due to an object or function dependency, stabilize references with `useMemo`, `useCallback`, or use functional state updates (`setCount(c => c + 1)`).

---

## Key Interview Questions

### 1. Why does `useEffect` run twice on initial render in a fresh Vite React project?
**Answer:** Vite templates configure React with `<React.StrictMode>` enabled by default in `main.jsx`. In React 18+, Strict Mode purposefully mounts, unmounts, and re-mounts components during development to stress-test effects and ensure cleanup functions are properly implemented to prevent memory leaks and broken teardowns. This double invocation only occurs in development mode, not in production.

### 2. How do you handle race conditions during data fetching inside `useEffect`?
**Answer:** A race condition occurs when dependencies change quickly and an older network request resolves *after* a newer one. You resolve this by canceling outdated requests using the `AbortController` API inside the effect's cleanup:

```jsx
useEffect(() => {
  const controller = new AbortController();

  fetch(url, { signal: controller.signal })
    .then(res => res.json())
    .then(data => setData(data))
    .catch(err => {
      if (err.name !== 'AbortError') console.error(err);
    });

  return () => controller.abort();
}, [url]);
```

Alternatively, use a local boolean flag (`let active = true; ... return () => { active = false; };`) to ignore the response if the component unmounts or re-renders before completion.

### 3. What is the execution difference between omitting dependencies, passing `[]`, and passing `[dep]`?
**Answer:**
* **No dependency array (`useEffect(fn)`):** Runs after the initial render and after **every** subsequent re-render.
* **Empty array (`useEffect(fn, [])`):** Runs **once** after the initial render (mount) and cleans up on unmount.
* **Dependency array with values (`useEffect(fn, [a, b])`):** Runs after the initial render and re-runs on updates only if at least one dependency changes based on `Object.is` equality.

---

## Best Practices Summary

* **Declare functions inside effects:** If a helper function is only used inside an effect, define it inside that effect to simplify dependency tracking.
* **Use functional state updates:** Replace `setCount(count + 1)` with `setCount(prev => prev + 1)` to remove the state variable from the dependency array and avoid stale closures.
* **Separate concerns across multiple effects:** Do not place unrelated logic in a single `useEffect`. Create multiple, focused effects that only run when their respective dependencies change.
* **Avoid effects for user-driven interactions:** Code that should run in response to a specific user action (e.g., clicking a button) belongs inside an event handler, not inside `useEffect`.
* **Rely on `eslint-plugin-react-hooks`:** Never ignore or disable the `exhaustive-deps` rule; refactor code structure, use refs, or adjust dependencies instead.
