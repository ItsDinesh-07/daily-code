# Performance Optimization with useMemo and useCallback

`useMemo` caches the result of expensive calculations between re-renders, while `useCallback` ensures function references remain stable, preventing unnecessary child component re-renders.

```jsx
import React, { useState, useMemo, useCallback } from 'react';

// Child component wrapped in React.memo to prevent re-renders if props don't change
const ExpensiveList = React.memo(({ items, onAction }) => {
  console.log("ExpensiveList rendered");
  return <button onClick={onAction}>Click {items.length} items</button>;
});

export default function App() {
  const [count, setCount] = useState(0);
  const [items] = useState([1, 2, 3, 4, 5]);

  // useCallback prevents the function reference from changing on every render
  const handleAction = useCallback(() => {
    console.log("Action triggered");
  }, []); // Dependencies empty: function is created only once

  // useMemo prevents re-calculating the value unless 'items' changes
  const computedValue = useMemo(() => {
    console.log("Computing expensive value...");
    return items.reduce((acc, curr) => acc + curr, 0);
  }, [items]);

  return (
    <div>
      <h1>Count: {count}</h1>
      <p>Computed Sum: {computedValue}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment Count</button>
      <ExpensiveList items={items} onAction={handleAction} />
    </div>
  );
}
```

## Key takeaways
* **`useMemo`**: Caches the *result* of a calculation so it only re-runs when dependencies change.
* **`useCallback`**: Caches the *function definition* itself, which is crucial when passing callbacks to `memo`ized child components.
* **`React.memo`**: Works in tandem with these hooks to prevent components from re-rendering if their props remain referentially equal.
* **Don't over-optimize**: Only use these hooks when you identify a genuine performance bottleneck, as they carry their own memory and dependency-tracking overhead.
