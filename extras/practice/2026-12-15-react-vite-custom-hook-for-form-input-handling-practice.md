# Practice Exercises: React (Vite): Custom Hook for Form Input Handling

Practice building and refining reusable React custom hooks to efficiently manage form state, dynamic input updates, and validation across your Vite application.

---

### Exercise 1: Generic Input Handler Hook

**Task:**  
Create a custom hook named `useForm` that accepts an `initialValues` object and returns the current `values`, an `onChange` handler that dynamically updates keys based on `e.target.name`, and a `resetForm` function.

**Starter Code:**
```jsx
// src/hooks/useForm.js
import { useState } from 'react';

export function useForm(initialValues = {}) {
  // TODO: Implement state and handlers
}

// src/App.jsx
import { useForm } from './hooks/useForm';

export default function App() {
  // TODO: Use the hook with initial values: { username: '', email: '' }
  return (
    <form>
      <input name="username" placeholder="Username" />
      <input name="email" placeholder="Email" />
      <button type="button">Reset</button>
    </form>
  );
}
```

**Expected Solution Snippet:**
```jsx
// src/hooks/useForm.js
import { useState } from 'react';

export function useForm(initialValues = {}) {
  const [values, setValues] = useState(initialValues);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues((prev) => ({ ...prev, [name]: value }));
  };

  const resetForm = () => setValues(initialValues);

  return { values, handleChange, resetForm };
}
```

---

### Exercise 2: Add Real-Time Validation

**Task:**  
Extend a form hook into `useValidatedForm` so that it accepts `initialValues` and a `validate` callback. The hook should track an `errors` state object and run validation on every input change, mapping errors by input `name`.

**Starter Code:**
```jsx
// src/hooks/useValidatedForm.js
import { useState } from 'react';

export function useValidatedForm(initialValues, validate) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    // TODO: Update values and execute `validate(nextValues)` to set errors
  };

  return { values, errors, handleChange };
}
```

**Expected Solution Snippet:**
```jsx
export function useValidatedForm(initialValues, validate) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});

  const handleChange = (e) => {
    const { name, value } = e.target;
    const nextValues = { ...values, [name]: value };
    setValues(nextValues);

    if (typeof validate === 'function') {
      const validationErrors = validate(nextValues);
      setErrors(validationErrors);
    }
  };

  return { values, errors, handleChange };
}
```

---

### Exercise 3: Submit Handler with Async Support

**Task:**  
Create a custom hook named `useFormSubmit` that takes `initialValues` and an async `onSubmit` callback. The hook must return `values`, `handleChange`, `handleSubmit` (which calls `e.preventDefault()`, executes `onSubmit`, and resets the form on success), and a boolean `isSubmitting` flag.

**Starter Scenario:**  
A user registration form needs to disable its submit button and show a loading state while making a `fetch` request, clearing the inputs only if the request succeeds.

**Expected Solution Snippet:**
```jsx
// src/hooks/useFormSubmit.js
import { useState } from 'react';

export function useFormSubmit(initialValues, onSubmit) {
  const [values, setValues] = useState(initialValues);
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleChange = (e) => {
    const { name, value } = e.target;
    setValues((prev) => ({ ...prev, [name]: value }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsSubmitting(true);
    try {
      await onSubmit(values);
      setValues(initialValues);
    } catch (error) {
      console.error('Submission failed:', error);
    } finally {
      setIsSubmitting(false);
    }
  };

  return { values, handleChange, handleSubmit, isSubmitting };
}
```

---

## Self-Check Checklist

- [ ] Does your hook use computed property names (`[e.target.name]`) to dynamically update state for any input?
- [ ] Are input values controlled by binding both `value={values[name]}` and `onChange={handleChange}` in the consuming component?
- [ ] Does your reset functionality restore the inputs back to `initialValues` rather than an empty object `{}`?
- [ ] Are async state updates (like `isSubmitting`) safely reset using `try...finally` blocks to prevent locked UI states?
