# JavaScript Array Methods: map, filter, and reduce

JavaScript's `map`, `filter`, and `reduce` methods provide a declarative, functional approach to collection processing without mutating the original data. `filter` removes unwanted elements, `map` transforms each element into a new representation, and `reduce` aggregates the array into a single accumulated result such as a number, object, or composite array.

```javascript
// Sample dataset: inventory items
const products = [
  { id: 1, name: "Laptop", price: 1000, inStock: true, category: "Tech" },
  { id: 2, name: "Mouse", price: 25, inStock: false, category: "Tech" },
  { id: 3, name: "Notebook", price: 5, inStock: true, category: "Stationery" },
  { id: 4, name: "Pen", price: 2, inStock: true, category: "Stationery" },
  { id: 5, name: "Monitor", price: 200, inStock: true, category: "Tech" },
];

// 1. FILTER: Returns a new array of elements that pass the boolean test
// Keeps only items that are currently in stock
const availableProducts = products.filter((item) => item.inStock);

// 2. MAP: Returns a new array of the same length by transforming each element
// Applies a 10% discount and reshapes each item object
const discountedProducts = availableProducts.map((item) => ({
  name: item.name,
  salePrice: item.price * 0.9,
  category: item.category,
}));

// 3. REDUCE: Accumulates array elements into a single output value
// Example A: Sum total cost of the discounted inventory
const totalValue = discountedProducts.reduce((accumulator, item) => {
  return accumulator + item.salePrice;
}, 0); // 0 initializes the accumulator

// Example B: Group item names by category (accumulator is an object)
const groupedByCategory = products.reduce((acc, item) => {
  // Ensure the category array exists
  acc[item.category] = acc[item.category] || [];
  acc[item.category].push(item.name);
  return acc; // Always return the accumulator for the next iteration
}, {});

// Output the results
console.log("Available & Discounted:", discountedProducts);
console.log("Total Sale Value:", totalValue);
console.log("Grouped by Category:", groupedByCategory);
```

## Key takeaways

* **Immutability:** None of these methods modify the source array; they return newly constructed data structures.
* **`map` vs. `filter`:** `map` always yields an array of the exact same length as the input, whereas `filter` yields an array of length $\le$ the input.
* **`reduce` versatility:** Beyond numeric sums, `reduce` can construct any data shape (objects, sets, or flattened arrays) depending on the initial accumulator argument.
* **Chainability:** Because `filter` and `map` return arrays, they can be chained directly into each other before piping into `reduce`.
