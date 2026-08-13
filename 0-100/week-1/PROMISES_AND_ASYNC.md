# JavaScript/TypeScript Promises & Async Functions

## Overview

**Async Functions** return **Promises**, which are the standardized way to handle asynchronous operation outputs in JavaScript.

---

## Promise States

A Promise can be in one of three states:

| State                    | Description                                                                |
| ------------------------ | -------------------------------------------------------------------------- |
| **Pending**              | Initial state; the Promise is a placeholder while the async operation runs |
| **Resolved (Fulfilled)** | The async operation completed successfully; resolved data is available     |
| **Rejected**             | The async operation failed; an error is available                          |

### State Transitions

- A Promise starts in the **pending** state
- Once an async operation completes, it transitions to either **resolved** OR **rejected** (never both)
- State transitions are **irreversible**

---

## Creating a Promise

```javascript
new Promise((resolve, reject) => {
  // Async operations run here

  // On success:
  resolve(resultData); // transitions to resolved state

  // On error:
  reject(errorData); // transitions to rejected state
});
```

### Important Notes on Promise Execution

- `new Promise(...)` is **not** a function declaration
- Any **synchronous code** inside the Promise constructor runs normally
- `resolve()` is **not** a `return` statement—code after `resolve()` will still execute
- To stop execution after `resolve()`, use an explicit `return`:

  ```javascript
  new Promise((resolve) => {
    resolve(result);
    // This still runs ❌
  });

  new Promise((resolve) => {
    resolve(result);
    return; // Use this to stop execution ✅
  });
  ```

---

## Handling Promises

### `.then()` Method

Called when the Promise is **resolved**. Receives the resolved data as an argument:

```javascript
promise.then((data) => {
  console.log("Success:", data);
});
```

### `.catch()` Method

Called when the Promise is **rejected**. Receives the error data as an argument:

```javascript
promise.catch((error) => {
  console.log("Error:", error);
});
```

### `.finally()` Method

Called **regardless** of whether the Promise is resolved or rejected. Useful for cleanup operations:

```javascript
promise.finally(() => {
  console.log("Operation completed (success or failure)");
});
```

### Chaining

These methods can be chained together:

```javascript
promise
  .then((data) => processData(data))
  .catch((error) => handleError(error))
  .finally(() => cleanup());
```

---

## Async/Await Syntax

An alternative to `.then()` and `.catch()` for handling async functions within an async function:

```javascript
async function myFunction() {
  try {
    const result = await asyncOperation(); // Waits for Promise to resolve
    console.log("Success:", result);
  } catch (error) {
    console.log("Error:", error); // Catches rejected Promise
  } finally {
    console.log("Operation completed"); // Always runs
  }
}
```

### Advantages of Async/Await

- More readable and synchronous-looking code
- Easier error handling with `try/catch`
- Cleaner than nested `.then()` chains

---

## Quick Reference

| Concept              | Purpose                                                        |
| -------------------- | -------------------------------------------------------------- |
| `async function`     | Declares a function that returns a Promise                     |
| `resolve(value)`     | Transition Promise to resolved state with `value`              |
| `reject(error)`      | Transition Promise to rejected state with `error`              |
| `.then(callback)`    | Handle resolved Promise                                        |
| `.catch(callback)`   | Handle rejected Promise                                        |
| `.finally(callback)` | Execute after Promise settles (both resolved & rejected)       |
| `await`              | Pause execution until Promise settles (only in async function) |
| `try/catch/finally`  | Error handling with async/await                                |

---

## Common Pattern: Async/Await with Error Handling

```javascript
async function fetchUserData(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error("Failed to fetch user:", error);
    throw error; // Re-throw or handle as needed
  } finally {
    console.log("Fetch operation completed");
  }
}
```
