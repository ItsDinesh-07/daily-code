# Debouncing and Throttling in JavaScript

Debouncing delays execution until a set time has passed since the last call, while Throttling enforces a maximum execution frequency. Both are essential for optimizing performance on high-frequency events like scrolling or typing.

```javascript
// Debounce: Execute after the user stops calling the function for 'delay' ms
const debounce = (fn, delay) => {
  let timeoutId;
  return (...args) => {
    clearTimeout(timeoutId); // Reset the timer on every call
    timeoutId = setTimeout(() => fn(...args), delay);
  };
};

// Throttle: Execute at most once every 'limit' ms
const throttle = (fn, limit) => {
  let inThrottle = false;
  return (...args) => {
    if (!inThrottle) {
      fn(...args);
      inThrottle = true;
      setTimeout(() => (inThrottle = false), limit);
    }
  };
};

// Example usage:
const log = (msg) => console.log(msg, new Date().toLocaleTimeString());

const debouncedLog = debounce(() => log('Debounced'), 500);
const throttledLog = throttle(() => log('Throttled'), 500);

// Simulate rapid events
setInterval(debouncedLog, 200); // Will only log once, 500ms after the last call
setInterval(throttledLog, 200); // Will log once every 500ms
```

## Key takeaways

* **Debouncing** is best for search inputs or window resizing, where you only care about the final state.
* **Throttling** is best for scroll events or game loops, where you need updates at a steady, controlled rate.
* Both patterns use **closures** to maintain internal state (`timeoutId` or `inThrottle`) between function calls.
