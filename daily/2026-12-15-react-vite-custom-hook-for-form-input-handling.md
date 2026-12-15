# React Custom Hook for Form Input Handling

A custom hook abstracts form state logic, handling input changes and resets cleanly across multiple fields. This example demonstrates a reusable `useForm` hook suitable for a Vite-powered React application, reducing boilerplate and centralizing input management.

```jsx
import React, { useState } from 'react';

// Custom hook to manage generic form state
function useForm(initialValues = {}) {
  const [values, setValues] = useState(initialValues);

  // Updates state dynamically based on the input's 'name' attribute
  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues((prev) => ({ ...prev, [name]: value }));
  };

  // Resets inputs to initial values
  const resetForm = () => setValues(initialValues);

  return { values, handleChange, resetForm };
}

// Runnable App component using the custom hook
export default function App() {
  const { values, handleChange, resetForm } = useForm({
    username: '',
    email: '',
  });

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(`Submitted: ${JSON.stringify(values, null, 2)}`);
    resetForm();
  };

  return (
    <div style={{ fontFamily: 'sans-serif', padding: '20px' }}>
      <h3>Vite + React: useForm Hook</h3>
      <form onSubmit={handleSubmit}>
        <div>
          <label>Username: </label>
          <input
            name="username"
            value={values.username}
            onChange={handleChange}
            required
          />
        </div>
        <div style={{ marginTop: '10px' }}>
          <label>Email: </label>
          <input
            type="email"
            name="email"
            value={values.email}
            onChange={handleChange}
            required
          />
        </div>
        <div style={{ marginTop: '15px' }}>
          <button type="submit">Submit</button>
          <button type="button" onClick={resetForm} style={{ marginLeft: '10px' }}>
            Reset
          </button>
        </div>
      </form>
    </div>
  );
}
```

## Key takeaways
* **Dynamic Property Updating:** `handleChange` extracts `name` and `value` from the event target (`e.target`), allowing a single handler to manage multiple form fields.
* **Separation of Concerns:** UI rendering stays in the component while the state management logic is isolated and easily reusable across forms.
* **Controlled Components:** Form inputs stay fully controlled via `values[name]` matching `value={...}` and `onChange={handleChange}`.
