# React Functional Components and Props

Functional components are JavaScript functions that return JSX, and props are the mechanism used to pass data from a parent component to a child component to make them reusable.

```jsx
// Greeting.jsx - A reusable functional component
function Greeting({ name, age }) {
  // Props are received as an object argument
  return (
    <div style={{ border: '1px solid #ccc', padding: '10px', margin: '5px' }}>
      <h2>Hello, {name}!</h2>
      <p>You are {age} years old.</p>
    </div>
  );
}

// App.jsx - The parent component
export default function App() {
  return (
    <main>
      <h1>User Directory</h1>
      {/* Passing data via props */}
      <Greeting name="Alice" age={25} />
      <Greeting name="Bob" age={30} />
    </main>
  );
}
```

## Key takeaways
* **Functional Components:** Defined as standard JavaScript functions that return UI elements (JSX).
* **Props:** Passed to components like HTML attributes and accessed as the first argument (usually destructured).
* **Reusability:** The same component can display different data by passing different props from the parent.
* **Read-only:** Props should be treated as immutable by the receiving component.
