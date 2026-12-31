# Firebase Email and Password Authentication

Firebase Authentication provides ready-to-use SDKs to securely manage user credentials. This example demonstrates how to initialize the modern modular Firebase SDK (v9+), register a new account, observe login state changes, and authenticate using an email and password.

```javascript
import { initializeApp } from "firebase/app";
import {
  getAuth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut,
  onAuthStateChanged,
} from "firebase/auth";

// 1. Replace with your actual Firebase project configuration
const firebaseConfig = {
  apiKey: "AIzaSyYOUR_API_KEY_HERE",
  authDomain: "your-project-id.firebaseapp.com",
  projectId: "your-project-id",
};

// 2. Initialize Firebase App and Auth instances
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);

// 3. Listen to auth state transitions in real time
const unsubscribe = onAuthStateChanged(auth, (user) => {
  if (user) {
    console.log(`[Auth Listener] Logged in as: ${user.email} (UID: ${user.uid})`);
  } else {
    console.log("[Auth Listener] Logged out.");
  }
});

async function authenticate() {
  const email = "testuser@example.com";
  const password = "StrongPassword123!";

  try {
    // Register a new user
    console.log("1. Creating user...");
    const newUserCred = await createUserWithEmailAndPassword(auth, email, password);
    console.log("Created:", newUserCred.user.email);

    // Sign out the current user
    console.log("2. Signing out...");
    await signOut(auth);

    // Sign back in with the created credentials
    console.log("3. Signing in...");
    const loggedInCred = await signInWithEmailAndPassword(auth, email, password);
    console.log("Success! Active session for:", loggedInCred.user.email);
  } catch (error) {
    // Handle standard Firebase auth error codes (e.g., auth/email-already-in-use)
    console.error(`Auth Error [${error.code}]:`, error.message);
  } finally {
    // Clean up observer subscription
    unsubscribe();
  }
}

authenticate();
```

## Key takeaways
* **Enable Provider**: Email/Password authentication must be enabled in the Firebase Console under **Authentication > Sign-in method**.
* **State Persistence**: `onAuthStateChanged` attaches an observer that persists across page refreshes and tracks sign-in/sign-out events.
* **Modular SDK**: Using functions like `getAuth()` and `signInWithEmailAndPassword()` from `firebase/auth` enables modern build tools to tree-shake unused features.
* **Error Handling**: Authentication errors return standardized codes (such as `auth/user-not-found` or `auth/wrong-password`) inside the `error.code` property.
