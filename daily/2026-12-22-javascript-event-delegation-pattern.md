# JavaScript Event Delegation

Event delegation uses a single parent element to manage events for multiple child elements. By attaching one listener to a container, you improve performance and handle dynamically added children automatically.

```javascript
// Get the parent container
const list = document.querySelector('#item-list');

// Add one event listener to the parent
list.addEventListener('click', (event) => {
  // Check if the clicked element is an <li>
  if (event.target.tagName === 'LI') {
    console.log('Clicked item:', event.target.textContent);
    
    // Toggle a class for visual feedback
    event.target.classList.toggle('active');
  }
});

// Even if new <li> elements are added later, 
// they will work without adding new event listeners.
```

## Key takeaways
* **Memory Efficiency:** Reduces the number of event listeners attached to the DOM.
* **Dynamic Content:** Automatically handles elements added to the DOM after the initial page load.
* **Event Bubbling:** Relies on the fact that events "bubble up" from the target element to its ancestors.
