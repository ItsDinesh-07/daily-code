# Practice Exercises: React (Vite): Performance Optimization with useMemo and useCallback

Apply `useMemo` to cache computationally expensive calculations and `useCallback` with `React.memo` to preserve reference identity and eliminate unnecessary child component re-renders.

---

### Exercise 1: Cache Expensive Data Filtering with `useMemo`

**Task:**  
You have a component that filters a large array of products based on a query. Currently, any unrelated state update (such as the `theme` toggle) forces the expensive filter function to run again. Optimize the component using `useMemo` so the filter logic only re-runs when `items` or `query` changes.

**Starter Code:**
```jsx
import React, { useState } from 'react';

function ProductList({ items }) {
  const [query, setQuery] = useState('');
  const [darkMode, setDarkMode] = useState(false);

  // Expensive filtering: runs on EVERY render, even when darkMode changes
  const filteredProducts = items.filter((item) => {
    console.log('Filtering items...');
    return item.name.toLowerCase().includes(query.toLowerCase());
  });

  return (
    <div style={{ background: darkMode ? '#333' : '#fff', color: darkMode ? '#fff' : '#000' }}>
      <button onClick={() => setDarkMode((prev) => !prev)}>Toggle Theme</button>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search items"
      />
      <ul>
        {filteredProducts.map((p) => (
          <li key={p.id}>{p.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

**Solution Snippet:**
```jsx
import React, { useState, useMemo } from 'react';

// Replace the inline filter declaration with useMemo:
const filteredProducts = useMemo(() => {
  console.log('Filtering items...');
  return items.filter((item) =>
    item.name.toLowerCase().includes(query.toLowerCase())
  );
}, [items, query]);
```

---

### Exercise 2: Stabilize Function References with `useCallback` and `React.memo`

**Task:**  
The `ItemRow` component is wrapped with `React.memo` to avoid re-rendering unless its props change. However, clicking the `counter` button in `ParentList` still causes all `ItemRow` components to re-render because `handleDelete` is re-created on each render. Fix the reference instability using `useCallback`.

**Starter Code:**
```jsx
import React, { useState } from 'react';

const ItemRow = React.memo(({ id, name, onDelete }) => {
  console.log(`Rendered Item: ${name}`);
  return (
    <li>
      {name} <button onClick={() => onDelete(id)}>Delete</button>
    </li>
  );
});

export function ParentList() {
  const [count, setCount] = useState(0);
  const [list, setList] = useState([
    { id: 1, name: 'Vite' },
    { id: 2, name: 'React' },
  ]);

  // Bug: New reference generated every render
  const handleDelete = (id) => {
    setList((prev) => prev.filter((item) => item.id !== id));
  };

  return (
    <div>
      <button onClick={() => setCount((c) => c + 1)}>Counter: {count}</button>
      <ul>
        {list.map((item) => (
          <ItemRow key={item.id} id={item.id} name={item.name} onDelete={handleDelete} />
        ))}
      </ul>
    </div>
  );
}
```

**Solution Snippet:**
```jsx
import React, { useState, useCallback } from 'react';

// Stabilize the callback reference; state updater form eliminates list dependency
const handleDelete = useCallback((id) => {
  setList((prev) => prev.filter((item) => item.id !== id));
}, []);
```

---

### Exercise 3: Prevent Infinite Loops in `useEffect` Dependencies

**Task:**  
A component configures an API request payload using an object and a function. Because non-primitive references change on every render, passing them to a `useEffect` triggers an infinite fetch loop. Use `useMemo` and `useCallback` to stabilize the options and callback.

**Starter Code:**
```jsx
import React, { useState, useEffect } from 'react';

export function DataFetcher({ endpoint, userId }) {
  const [data, setData] = useState(null);

  // Non-primitive references recreated on every render:
  const queryOptions = { timeout: 5000, user: userId };

  const handleSuccess = (result) => {
    setData(result);
  };

  useEffect(() => {
    let isMounted = true;
    fetch(`${endpoint}?user=${queryOptions.user}`)
      .then((res) => res.json())
      .then((json) => {
        if (isMounted) handleSuccess(json);
      });

    return () => { isMounted = false; };
  }, [endpoint, queryOptions, handleSuccess]); // Infinite loop trigger

  return <div>Data: {JSON.stringify(data)}</div>;
}
```

**Solution Snippet:**
```jsx
import React, { useState, useEffect, useMemo, useCallback } from 'react';

const queryOptions = useMemo(
  () => ({ timeout: 5000, user: userId }),
  [userId]
);

const handleSuccess = useCallback((result) => {
  setData(result);
}, []);
```

---

## Self-Check Checklist

* [ ] Did you pair `useCallback` on handler props with `React.memo` on the receiving child component?
* [ ] Did you use updater functions (e.g., `setCount((prev) => prev + 1)`) inside `useCallback` to keep dependency arrays minimal?
* [ ] Are all variables from the component scope used inside `useMemo` and `useCallback` accurately declared in their dependency arrays?
* [ ] Have you verified via console logs or React DevTools Profiler that operations only run when relevant dependencies change?
