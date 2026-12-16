# React Component Composition with the Children Prop

Component composition is a pattern in React where components are assembled together to build flexible, reusable UIs instead of relying on rigid prop-heavy designs or inheritance. The special `children` prop acts as a placeholder, allowing container components to accept and render arbitrary nested JSX elements passed inside their opening and closing tags.

```jsx
import React from 'react';

// Reusable container component that uses `children` to display nested content
function Card({ title, children }) {
  const cardStyle = {
    border: '1px solid #e0e0e0',
    borderRadius: '8px',
    padding: '16px',
    maxWidth: '320px',
    marginBottom: '16px',
    boxShadow: '0 2px 4px rgba(0,0,0,0.05)',
  };

  return (
    <div style={cardStyle}>
      {title && <h3 style={{ marginTop: 0 }}>{title}</h3>}
      {/* Whatever is nested between <Card> tags renders here */}
      <div className="card-body">{children}</div>
    </div>
  );
}

// A simple presentational button to compose inside the card
function ActionButton({ label, onClick }) {
  return (
    <button onClick={onClick} style={{ padding: '8px 12px', cursor: 'pointer' }}>
      {label}
    </button>
  );
}

// Parent App demonstrating composition with different types of children
export default function App() {
  return (
    <main style={{ fontFamily: 'sans-serif', padding: '24px' }}>
      <h2>Dashboard</h2>

      {/* Composing Card with text, paragraph, and a button */}
      <Card title="User Account">
        <p>Logged in as: <strong>developer@vite.dev</strong></p>
        <ActionButton label="Sign Out" onClick={() => alert('Signing out...')} />
      </Card>

      {/* Reusing the same Card with completely different child markup */}
      <Card title="System Status">
        <ul style={{ paddingLeft: '20px', margin: 0 }}>
          <li style={{ color: 'green' }}>Database: Online</li>
          <li style={{ color: 'green' }}>API: Healthy</li>
        </ul>
      </Card>
    </main>
  );
}
```

## Key takeaways

* **The `children` prop**: Automatically populated by React with any elements, strings, or components nested between a component's opening and closing tags.
* **Separation of concerns**: Container components (like `Card`) handle layout and border styling, while the caller defines the actual content payload.
* **Avoids "prop drilling"**: You don't need to pass deep props like `buttonLabel` and `onButtonClick` into generic wrappers; you just render the button directly inside the container.
