# Side Effects with the useEffect Hook in React

The `useEffect` hook allows React components to perform side effects, such as API requests, DOM mutations, and timers, outside the normal render flow. It synchronizes your component with external systems and provides a cleanup mechanism to prevent resource leaks when components unmount or re-render.

```jsx
import React, { useState, useEffect } from 'react';

export default function App() {
  const [seconds, setSeconds] = useState(0);
  const [isActive, setIsActive] = useState(true);

  // useEffect runs after render and handles external side effects (like intervals)
  useEffect(() => {
    if (!isActive) return;

    // Side effect setup: create a timer that increments state every second
    const intervalId = setInterval(() => {
      setSeconds((prev) => prev + 1);
    }, 1000);

    // Side effect: synchronize document title with React state
    document.title = `Timer: ${seconds}s`;

    // Cleanup function: clears the interval when isActive changes or component unmounts
    return () => {
      clearInterval(intervalId);
    };
  }, [isActive, seconds]); // Dependency array: re-run effect only when these change

  return (
    <main style={{ fontFamily: 'system-ui, sans-serif', padding: '2rem' }}>
      <h1>Elapsed Time: {seconds}s</h1>
      <button onClick={() => setIsActive((prev) => !prev)}>
        {isActive ? 'Pause' : 'Resume'}
      </button>
      <button onClick={() => setSeconds(0)} style={{ marginLeft: '0.5rem' }}>
        Reset
      </button>
    </main>
  );
}
```

## Key takeaways

* **Execution Timing**: `useEffect` runs asynchronously after the component renders, ensuring side effects do not block UI paint.
* **Dependency Array**: Passing variables in the array (`[isActive, seconds]`) ensures the effect only re-executes when those specific values change; an empty array (`[]`) runs the effect only once on mount.
* **Cleanup Mechanism**: Returning a function from `useEffect` handles teardown (e.g., `clearInterval`, removing event listeners), preventing memory leaks when dependencies update or the component unmounts.
