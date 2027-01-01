# Practice Exercises: Firebase: Realtime Database Listener Subscriptions

This section focuses on implementing and managing data synchronization listeners to ensure your application reacts dynamically to database changes.

### Exercise 1: Listening for Single Child Updates
**Task:** Attach a `value` listener to a specific node named `/status` and log the updated data whenever it changes. Ensure the listener only executes once on initial load and again for every subsequent change.

**Starter Code:**
```javascript
const dbRef = firebase.database().ref('status');
// Write your code here
```

**Solution:**
```javascript
dbRef.on('value', (snapshot) => {
  console.log("Status updated:", snapshot.val());
});
```

---

### Exercise 2: Implementing a List Listener
**Task:** Use the `child_added` event to listen for new entries in a `/messages` node. Append each new message to an array called `messageList` and log the updated array length.

**Scenario:** The database contains an object of messages. You need to capture each new child as it is pushed to the database.

**Solution:**
```javascript
const messagesRef = firebase.database().ref('messages');
const messageList = [];

messagesRef.on('child_added', (data) => {
  messageList.push(data.val());
  console.log("Current message count:", messageList.length);
});
```

---

### Exercise 3: Preventing Memory Leaks
**Task:** Create a listener that tracks a user's score, then write the logic to detach that listener once the user navigates away or the component is destroyed.

**Starter Code:**
```javascript
const scoreRef = firebase.database().ref('users/user1/score');
const handleScore = (snapshot) => console.log(snapshot.val());

scoreRef.on('value', handleScore);

// Add logic to remove the listener below
```

**Solution:**
```javascript
scoreRef.off('value', handleScore);
```

## Self-Check Checklist
* [ ] Did I choose the correct event type (`value` vs `child_added`) for the intended data structure?
* [ ] Have I implemented the `.off()` method to prevent memory leaks and unnecessary background processes?
* [ ] Does my code handle the initial state load as well as subsequent data changes?
* [ ] Have I verified that my path references match the database JSON structure exactly?
