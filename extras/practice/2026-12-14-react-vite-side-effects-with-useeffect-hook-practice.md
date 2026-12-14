# Practice Exercises: React (Vite): Side Effects with useEffect Hook

Practice managing asynchronous operations, DOM side effects, and resource cleanup using React's `useEffect` hook in a Vite-powered application.

---

### Exercise 1: Document Title Synchronizer

**Task:**  
Create a component with a numeric counter. Use `useEffect` to synchronize the browser tab title (`document.title`) with the current count value whenever it changes.

**Starter Code:**
```jsx
import { useState, useEffect } from 'react';

export default function TitleCounter() {
  const [count, setCount] = useState(0);

  // TODO: Add useEffect to update document.title to: "Count: {count}"

  return (
    <button onClick={() => setCount((prev) => prev + 1)}>
      Increment: {count}
    </button>
  );
}
```

**Solution Snippet:**
```jsx
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);
```

---

### Exercise 2: Window Resize Listener with Cleanup

**Task:**  
Implement a component that tracks the window width using an event listener. Ensure the effect attaches the listener on mount and properly removes it on unmount to prevent memory leaks.

**Starter Code:**
```jsx
import { useState, useEffect } from 'react';

export default function WindowTracker() {
  const [windowWidth, setWindowWidth] = useState(window.innerWidth);

  useEffect(() => {
    const handleResize = () => setWindowWidth(window.innerWidth);
    
    // TODO: Attach event listener and return cleanup function
  }, []);

  return <p>Window width: {windowWidth}px</p>;
}
```

**Solution Snippet:**
```jsx
useEffect(() => {
  const handleResize = () => setWindowWidth(window.innerWidth);

  window.addEventListener('resize', handleResize);
  return () => {
    window.removeEventListener('resize', handleResize);
  };
}, []);
```

---

### Exercise 3: Abortable Fetch on Prop Change

**Task:**  
Create an effect that fetches post data whenever the `postId` prop changes. Use `AbortController` to cancel ongoing network requests if the `postId` changes before the previous request finishes or if the component unmounts.

**Starter Code:**
```jsx
import { useState, useEffect } from 'react';

export default function PostViewer({ postId }) {
  const [post, setPost] = useState(null);

  useEffect(() => {
    // TODO: Create AbortController
    // TODO: Fetch https://jsonplaceholder.typicode.com/posts/${postId}
    // TODO: Handle cleanup to abort request
  }, [postId]);

  return <div>{post ? <h3>{post.title}</h3> : <p>Loading...</p>}</div>;
}
```

**Solution Snippet:**
```jsx
useEffect(() => {
  const controller = new AbortController();

  fetch(`https://jsonplaceholder.typicode.com/posts/${postId}`, {
    signal: controller.signal,
  })
    .then((res) => res.json())
    .then((data) => setPost(data))
    .catch((err) => {
      if (err.name !== 'AbortError') {
        console.error('Fetch error:', err);
      }
    });

  return () => controller.abort();
}, [postId]);
```

---

## Self-Check Checklist

- [ ] Does every variable referenced inside the effect either belong in the dependency array or remain stable (like state setters or refs)?
- [ ] Are all persistent listeners, timers, or ongoing fetches paired with a corresponding cleanup return function?
- [ ] Are empty dependency arrays (`[]`) reserved strictly for effects intended to run only once on mount?
- [ ] Does the Vite terminal/browser console show zero `react-hooks/exhaustive-deps` warnings?
