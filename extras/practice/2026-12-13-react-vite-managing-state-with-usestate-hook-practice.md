# Practice Exercises: React (Vite): Managing State with useState Hook

Practice declaring, updating, and preserving state in React using the `useState` hook, focusing on primitive values, functional state updates, and immutable object patterns.

---

### Exercise 1: Asynchronous Counter with Functional Updates

**Problem Task:**  
Create a counter component featuring "Increment", "Decrement", and "Double Increment" buttons. Ensure that the "Double Increment" button calls the updater function twice in sequence and accurately increments the count by 2, avoiding stale state issues.

**Starter Code:**
```jsx
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);

  const handleDoubleIncrement = () => {
    // TODO: Increment the count by 2 using functional updates
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount(count - 1)}>-1</button>
      <button onClick={handleDoubleIncrement}>+2 (Async Safe)</button>
    </div>
  );
}
```

**Solution Snippet:**
```jsx
const handleDoubleIncrement = () => {
  setCount((prev) => prev + 1);
  setCount((prev) => prev + 1);
};
```
*Expected Output:* Clicking "+2 (Async Safe)" increments the rendered count value from `0` to `2` immediately in a single render cycle.

---

### Exercise 2: Boolean Toggle for Conditional Content

**Problem Task:**  
Build a toggleable card that expands or collapses to show/hide secret content. Maintain an `isOpen` boolean state, toggling its value on button clicks, and conditionally render the secret paragraph.

**Starter Code:**
```jsx
import { useState } from 'react';

export default function Collapsible() {
  // TODO: Initialize boolean state 'isOpen' to false

  return (
    <div className="card">
      <button>
        {/* TODO: Show "Hide Details" if open, "Show Details" if closed */}
      </button>
      {/* TODO: Conditionally render <p>Secret content revealed!</p> when open */}
    </div>
  );
}
```

**Solution Snippet:**
```jsx
import { useState } from 'react';

export default function Collapsible() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div className="card">
      <button onClick={() => setIsOpen((prev) => !prev)}>
        {isOpen ? 'Hide Details' : 'Show Details'}
      </button>
      {isOpen && <p>Secret content revealed!</p>}
    </div>
  );
}
```
*Expected Output:* Clicking the button alternates the label between "Show Details" and "Hide Details", mounting and unmounting the paragraph text accordingly.

---

### Exercise 3: Managing Form State with an Object (Immutability)

**Problem Task:**  
Manage a multi-input form (`name` and `email`) using a single object in `useState`. Write a single `handleChange` function that dynamically updates the corresponding property without mutating the existing state object.

**Starter Code:**
```jsx
import { useState } from 'react';

export default function UserForm() {
  const [formData, setFormData] = useState({ name: '', email: '' });

  const handleChange = (e) => {
    // TODO: Update formData state immutably using input 'name' and 'value'
  };

  return (
    <form>
      <input name="name" value={formData.name} onChange={handleChange} placeholder="Name" />
      <input name="email" value={formData.email} onChange={handleChange} placeholder="Email" />
      <p>Preview: {formData.name} ({formData.email})</p>
    </form>
  );
}
```

**Solution Snippet:**
```jsx
const handleChange = (e) => {
  const { name, value } = e.target;
  setFormData((prevData) => ({
    ...prevData,
    [name]: value,
  }));
};
```
*Expected Output:* Typing into either input updates the corresponding field in the live preview without overwriting or erasing the other field.

---

## Self-Check Checklist

- [ ] Did you import `useState` directly from `'react'`?
- [ ] Did you use the functional updater form (`prev => ...`) whenever the new state relies directly on the previous state?
- [ ] Did you update object state immutably using the spread operator (`...`) instead of modifying `state` directly?
- [ ] Are form elements configured as controlled components with matching `value` and `onChange` attributes?
