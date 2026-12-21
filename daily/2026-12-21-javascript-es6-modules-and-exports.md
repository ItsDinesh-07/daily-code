# JavaScript: ES6 Modules and Exports

ES6 modules provide a native, standardized mechanism for sharing code between files using `import` and `export` statements. They support both named exports (for sharing multiple variables or functions) and default exports (for the module's primary functionality).

```javascript
// To demonstrate ES6 module syntax in a single runnable script,
// we define a module as code and import it via a Data URL.
const mathModuleCode = `
  // 1. Named Exports: individual declarations
  export const PI = 3.14159;

  export function add(a, b) {
    return a + b;
  }

  // 2. Default Export: the main fallback value (one per module)
  export default function multiply(a, b) {
    return a * b;
  }
`;

// Create a standard Data URI to load the module dynamically
const moduleUri = `data:text/javascript,${encodeURIComponent(mathModuleCode)}`;

async function main() {
  // Dynamic import() returns a Promise resolving to the module's namespace object
  // - 'default' maps to the default export (renamed to 'multiply')
  // - 'PI' and 'add' map to the named exports
  const { default: multiply, PI, add } = await import(moduleUri);

  // Using named exports
  console.log(`Named constant (PI): ${PI}`);
  console.log(`Named function (add): 5 + 3 = ${add(5, 3)}`);

  // Using default export
  console.log(`Default function (multiply): 5 * 3 = ${multiply(5, 3)}`);

  // Importing the entire namespace object (equivalent to: import * as MathUtils from './math.js')
  const MathUtils = await import(moduleUri);
  console.log(`Namespace access: ${MathUtils.default(2, MathUtils.PI)}`);
}

main();
```

## Key takeaways

- **Named Exports**: Defined via `export const/function` or `export { a, b }`; consumers import them using exact identifiers inside curly braces (`import { add } from './module.js'`).
- **Default Export**: Declared via `export default`; each module can only have one, and consumers can import it using any chosen name without curly braces (`import multiply from './module.js'`).
- **Strict Mode & Scope**: ES6 modules execute in strict mode (`'use strict'`) by default and have their own top-level module scope, preventing pollution of the global namespace.
- **Static vs. Dynamic**: Static `import` declarations must be placed at the file's top level, whereas `import()` expressions allow asynchronous and conditional imports at runtime.
