# Practice Exercises: Firebase: Authentication with Email and Password

This section provides hands-on tasks to implement user registration, sign-in, and state management using the Firebase Authentication SDK.

### 1. User Registration Logic
**Task:** Implement a function `registerUser(email, password)` that uses `createUserWithEmailAndPassword` to create a new account and logs the user's UID to the console upon success.

**Starter Code:**
```javascript
import { getAuth, createUserWithEmailAndPassword } from "firebase/auth";
const auth = getAuth();

async function registerUser(email, password) {
  // Your code here
}
```

**Expected Output:** A successful promise resolution returning a user object, with `console.log` displaying the new `user.uid`.

### 2. Handling Authentication Errors
**Task:** Wrap a login function in a `try...catch` block to handle Firebase error codes. Specifically, display "Invalid password" if the error code is `auth/wrong-password` and "User not found" if it is `auth/user-not-found`.

**Scenario:** User attempts to log in with an incorrect password for an existing account.

**Solution Snippet:**
```javascript
try {
  await signInWithEmailAndPassword(auth, email, password);
} catch (error) {
  if (error.code === 'auth/wrong-password') console.log("Invalid password");
  else if (error.code === 'auth/user-not-found') console.log("User not found");
}
```

### 3. Monitoring Auth State
**Task:** Use the `onAuthStateChanged` observer to detect when a user signs in or out. Update a global variable `isAuthenticated` and log a status message whenever the state changes.

**Starter Code:**
```javascript
let isAuthenticated = false;

// Your code here: Use onAuthStateChanged
```

**Expected Output:** Whenever the user logs in or out, the console should print "Status change detected: " followed by the current user object or `null`.

## Self-Check Checklist
* [ ] Did you enable "Email/Password" in the Firebase Console under the Authentication > Sign-in method tab?
* [ ] Are you correctly initializing the Firebase app before calling `getAuth()`?
* [ ] Does your application handle the asynchronous nature of Firebase Auth using `async/await` or `.then()` promises?
* [ ] Have you implemented basic input validation (e.g., checking if the password field is empty) before calling Firebase methods?
