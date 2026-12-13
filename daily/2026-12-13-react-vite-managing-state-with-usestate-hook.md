# React State Management with useState

The `useState` hook allows functional components to track data that changes over time. When the state value updates, React automatically re-renders the component to reflect the new data in the UI.

```jsx
import { useState } from 'react';

function Counter() {
  // Declare a state variable 'count' initialized to 0
  // 'setCount' is the function used to update the state
  const [count, setCount] = useState(0);

  return (
    <div style={{ textAlign: 'center', marginTop: '20px' }}>
      <h1>Count: {count}</h1>
      
      {/* Update state by calling the setter function */}
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
      
      <button onClick={() => setCount(count - 1)}>
        Decrement
      </button>
    </div>
  );
}

export default Counter;
```

## Key takeaways
*   **Initialization:** `useState(initialValue)` returns an array containing the current state and a function to update it.
*   **Re-rendering:** Calling the setter function (e.g., `setCount`) triggers a re-render of the component.
*   **Immutability:** Always use the setter function to update state; never modify the state variable directly (e.g., `count++` will not work).
