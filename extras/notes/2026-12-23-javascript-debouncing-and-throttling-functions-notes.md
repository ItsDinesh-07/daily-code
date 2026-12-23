# Notes & Interview Tips: JavaScript: Debouncing and Throttling Functions

## Common Pitfalls & Anti-Patterns

1. **Recreating the Wrapper on Every Render (React/Component Lifecycle)**
   * **Pitfall:** Initializing `debounce` or `throttle` directly inside a React functional component body (e.g., `const handleSearch = debounce(fetchResults, 300)`). Every re-render creates a new instance with a fresh timer, bypassing the rate-limiting entirely.
   * **Solution:** Retain the wrapped instance across renders using `useCallback` with an empty/correct dependency array or `useRef`.

2. **Losing Context (`this`) and Event Arguments**
   * **Pitfall:** Failing to preserve the invoking context (`this`) or the latest arguments when invoking the inner callback, or relying on pooled React synthetic events that get cleared before the delayed function runs.
   * **Solution:** Use `fn.apply(this, args)` inside the wrapper rather than bare invocations. When handling DOM/React events, extract required primitive values (e.g., `e.target.value`) immediately before passing them to the wrapper, or ensure synthetic events are not accessed asynchronously.

3. **Missing Cancellation on Unmount (Memory Leaks)**
   * **Pitfall:** Leaving scheduled timers active when a view or component unmounts. When the timer resolves, it attempts to update state on an unmounted component or perform redundant network requests.
   * **Solution:** Return a `.cancel()` method from the debounce/throttle utility that calls `clearTimeout(timerId)` and attach it to component cleanup hooks (e.g., `useEffect` cleanup return).

---

## Key Interview Questions

### 1. What is the core difference between debouncing and throttling, and what are their typical use cases?
* **Model Answer:**
  * **Debounce:** Groups a burst of events into a single execution. It delays running the function until a specified idle duration has passed since the *last* invocation. 
    * *Use cases:* Search input autocomplete/typeaheads, auto-saving form drafts, window resize recalculations.
  * **Throttle:** Enforces a maximum execution rate over time. It guarantees the function executes at most once per specified time interval, regardless of invocation frequency.
    * *Use cases:* Infinite scroll/scroll position listeners, drag-and-drop coordinates, game-loop updates, canvas drawing.

### 2. How do you implement a basic `debounce` function with cancellation support?
* **Model Answer:**
```javascript
function debounce(fn, delay) {
  let timerId = null;

  function debounced(...args) {
    if (timerId) clearTimeout(timerId);
    timerId = setTimeout(() => {
      fn.apply(this, args);
      timerId = null;
    }, delay);
  }

  debounced.cancel = () => {
    if (timerId) {
      clearTimeout(timerId);
      timerId = null;
    }
  };

  return debounced;
}
```

### 3. How do you implement a `throttle` function, and how do "leading" and "trailing" edges work?
* **Model Answer:**
  * **Leading edge:** Executes immediately on the first call, then locks out subsequent calls until the interval elapses.
  * **Trailing edge:** Collects the last call made during the lockout window and executes it once the interval expires.
  * *Basic timestamp implementation (leading edge):*
```javascript
function throttle(fn, limit) {
  let lastRan = 0;

  return function (...args) {
    const now = Date.now();
    if (now - lastRan >= limit) {
      fn.apply(this, args);
      lastRan = now;
    }
  };
}
```
  * *Hybrid approach (supporting trailing edge):* Uses a `setTimeout` to record the last arguments passed during the lockout and schedules a deferred run when the cooldown ends.

---

## Best Practices Summary

* **Preserve Context & Arguments:** Always propagate `this` and arguments via `.apply(this, args)` or spread syntax inside closures.
* **Provide `cancel` and `flush` APIs:** Allow consumers to abort pending timers (on component unmount) or force immediate execution (on form submission or page navigation).
* **Extract Primitive Values Early:** Never pass transient event objects (like React Synthetic Events) directly into debounced functions without extracting values first.
* **Match Technique to UX Need:** Use debounce when you only care about the *final* settled state; use throttle when you need *intermediate updates* at a controlled rate.
* **Prefer Proven Libraries for Edge Cases:** For production use with configurable leading/trailing edges and max-wait options, rely on established implementations like `lodash-es/debounce` or `lodash-es/throttle`.
