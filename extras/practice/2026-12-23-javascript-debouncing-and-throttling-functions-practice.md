# Practice Exercises: JavaScript: Debouncing and Throttling Functions

This section provides hands-on exercises to help you master rate-limiting techniques for optimizing event-driven JavaScript applications.

### Exercise 1: Implementing a Basic Debounce
**Task:** Create a `debounce` function that takes a callback and a delay. Ensure the callback is only executed after the specified delay has passed since the last time it was invoked.

**Starter Code:**
```javascript
function debounce(func, delay) {
  // Your code here
}

const log = debounce(() => console.log("Executed!"), 1000);
log(); log(); log(); // Only one "Executed!" should appear after 1s
```
**Expected Output:** After 1 second of inactivity, the console should log "Executed!" exactly once.

### Exercise 2: Implementing a Basic Throttle
**Task:** Create a `throttle` function that ensures a callback is executed at most once every specified interval, regardless of how many times the trigger event occurs.

**Starter Code:**
```javascript
function throttle(func, limit) {
  // Your code here
}

const fastClick = throttle(() => console.log("Clicked!"), 2000);
setInterval(fastClick, 500); // Triggered every 0.5s, but limited to 2s
```
**Expected Output:** The console should log "Clicked!" at roughly 0s, 2s, 4s, etc., ignoring the intermediate calls.

### Exercise 3: Search Input Optimization
**Task:** You have a search input field that fetches results from an API. Use your `debounce` function to limit the number of API calls made while the user is typing.

**Starter Code:**
```javascript
const searchInput = document.getElementById('search');

function performSearch(query) {
  console.log("Fetching results for:", query);
}

// Wrap performSearch with debounce (delay: 500ms) and attach to input event
const debouncedSearch = debounce(performSearch, 500);
searchInput.addEventListener('input', (e) => debouncedSearch(e.target.value));
```
**Expected Solution Snippet:** The `debounce` logic must clear the previous `setTimeout` using `clearTimeout()` every time the event fires to reset the timer.

## Self-Check Checklist
*   [ ] Did I use `clearTimeout` to reset the timer in the debounce function?
*   [ ] Does my throttle function use a boolean flag or timestamp to track execution timing?
*   [ ] Can I explain why debouncing is better for search bars while throttling is better for window resizing or scrolling?
*   [ ] Did I handle the `this` context and arguments passing correctly in my wrapper functions?
