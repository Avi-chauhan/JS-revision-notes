# Episode 21 - Creating a Promise, Chaining & Error Handling

## Concept Summary

This episode covers three essential aspects of working with Promises: **creating** them from scratch using the `new Promise()` constructor, **chaining** multiple asynchronous operations together using `.then()`, and **handling errors** gracefully using `.catch()` and `.finally()`. Understanding promise chaining is critical because almost every real-world async workflow involves multiple sequential steps. Understanding `.catch()` placement is one of the most commonly asked interview questions on Promises.

---

## Core Concepts

### 1. Creating a Promise

The `Promise` constructor takes a single argument: an **executor function**. This executor receives two arguments provided by the JavaScript engine -- `resolve` and `reject` -- which are functions you call to settle the promise.

```js
const promise = new Promise(function (resolve, reject) {
  // Perform async operation here
  // Call resolve(value) on success
  // Call reject(error) on failure
});
```

```
+-----------------------------------------------+
|         new Promise(executor)                  |
|-----------------------------------------------|
|                                                |
|  executor(resolve, reject) runs IMMEDIATELY    |
|                                                |
|  Call resolve(value) --> state = "fulfilled"   |
|                          result = value        |
|                                                |
|  Call reject(error)  --> state = "rejected"    |
|                          result = error        |
|                                                |
|  Only the FIRST call to resolve/reject works.  |
|  Subsequent calls are silently ignored.        |
+-----------------------------------------------+
```

### 2. Promise Chaining

Each `.then()` call returns a **new Promise**. This allows chaining multiple `.then()` calls, where each step receives the result of the previous step.

```
createOrder(cart)
       |
       v
  .then(orderId => {
       return proceedToPayment(orderId);  <-- MUST return!
  })
       |
       v  (receives paymentInfo)
  .then(paymentInfo => {
       return showOrderSummary(paymentInfo);  <-- MUST return!
  })
       |
       v  (receives summary)
  .then(summary => {
       updateWalletBalance(summary);
  })
```

**CRITICAL RULE**: You **MUST** return the value or promise from inside `.then()` for the next `.then()` in the chain to receive it. If you forget to `return`, the next `.then()` receives `undefined`.

```
  With return:                    Without return:

  .then(orderId => {              .then(orderId => {
    return pay(orderId);            pay(orderId);     // no return!
  })                              })
  .then(paymentInfo => {          .then(paymentInfo => {
    // paymentInfo = result         // paymentInfo = undefined !!
  })                              })
```

### 3. Error Handling with `.catch()`

`.catch()` is syntactic sugar for `.then(null, rejectionHandler)`. It handles rejected promises.

**The Placement of `.catch()` Matters:**

```
Scenario A: .catch() at the END (catches everything above)

  createOrder(cart)
       |
       v
  .then(cb1)  ----------+
       |                 |
       v                 |  .catch() catches errors from
  .then(cb2)  ----------+   ALL of these
       |                 |
       v                 |
  .catch(handleError) <--+
       |
       v
  .then(cb3)   <-- This STILL RUNS after .catch()!


Scenario B: .catch() in the MIDDLE

  createOrder(cart)
       |
       v
  .then(cb1)  ----------+
       |                 |
       v                 |  .catch() catches errors from
  .catch(handleError) <--+   ONLY these (above it)
       |
       v
  .then(cb2)   <-- Runs even if catch triggered
       |
       v
  .then(cb3)   <-- Also runs
                   (errors here are NOT caught by the above .catch())
```

### 4. `.finally()` -- Always Runs

`.finally()` runs whether the promise fulfilled or rejected. It is used for cleanup operations.

```
  Promise
     |
     +--> fulfilled --> .then() runs --> .finally() runs
     |
     +--> rejected  --> .catch() runs --> .finally() runs

  .finally() does NOT receive any argument (no value, no error).
  .finally() passes through the original result to the next handler.
```

### 5. Error Propagation Flow

```
  .then(cb1)    <-- if cb1 throws Error...
       |
       v
  .then(cb2)    <-- SKIPPED (no .catch() here)
       |
       v
  .then(cb3)    <-- SKIPPED (no .catch() here)
       |
       v
  .catch(err)   <-- Error caught HERE (nearest .catch() below the throw)
       |
       v
  .then(cb4)    <-- Runs normally (chain recovered after .catch())
```

Errors "fall through" `.then()` calls until they find a `.catch()`. This is analogous to how exceptions propagate up the call stack until they find a `try/catch`.

---

## Code Examples

### Example 1: Creating a Promise

```js
function createOrder(cart) {
  return new Promise(function (resolve, reject) {
    // Validate cart
    if (!cart || cart.length === 0) {
      const err = new Error("Cart is empty");
      reject(err);
      return; // Important: stop further execution in executor
    }

    // Simulate async order creation
    setTimeout(function () {
      const orderId = "ORD-" + Math.floor(Math.random() * 10000);
      resolve(orderId);
    }, 2000);
  });
}

// Usage:
const cart = ["shoes", "pants", "kurta"];

const orderPromise = createOrder(cart);
console.log(orderPromise); // Promise {<pending>}

orderPromise.then(function (orderId) {
  console.log("Order created:", orderId);
  // Output (after 2s): "Order created: ORD-7382" (random)
});
```

### Example 2: Promise Chaining -- The E-commerce Flow

```js
function createOrder(cart) {
  return new Promise(function (resolve, reject) {
    if (!cart.length) return reject(new Error("Cart is empty"));
    setTimeout(() => resolve("ORD-123"), 1000);
  });
}

function proceedToPayment(orderId) {
  return new Promise(function (resolve, reject) {
    setTimeout(() => resolve({ orderId: orderId, amount: 500, status: "paid" }), 1000);
  });
}

function showOrderSummary(paymentInfo) {
  return new Promise(function (resolve, reject) {
    setTimeout(() => resolve({ ...paymentInfo, summary: "Order complete!" }), 1000);
  });
}

function updateWalletBalance(summary) {
  return new Promise(function (resolve, reject) {
    setTimeout(() => resolve("Wallet updated. Remaining: $9500"), 1000);
  });
}

// CORRECT: Promise Chain with returns
createOrder(["shoes", "pants"])
  .then(function (orderId) {
    console.log("Order ID:", orderId);
    return proceedToPayment(orderId); // MUST return!
  })
  .then(function (paymentInfo) {
    console.log("Payment:", paymentInfo);
    return showOrderSummary(paymentInfo); // MUST return!
  })
  .then(function (summary) {
    console.log("Summary:", summary);
    return updateWalletBalance(summary); // MUST return!
  })
  .then(function (walletMsg) {
    console.log(walletMsg);
  });

// Output (each separated by ~1 second):
// "Order ID: ORD-123"
// "Payment: { orderId: 'ORD-123', amount: 500, status: 'paid' }"
// "Summary: { orderId: 'ORD-123', amount: 500, status: 'paid', summary: 'Order complete!' }"
// "Wallet updated. Remaining: $9500"
```

### Example 3: What Happens WITHOUT `return` in `.then()`

```js
createOrder(["shoes"])
  .then(function (orderId) {
    console.log("Order ID:", orderId);
    proceedToPayment(orderId); // FORGOT to return!
  })
  .then(function (paymentInfo) {
    console.log("Payment:", paymentInfo);
    // Output: "Payment: undefined"   <-- NOT the payment result!
    // Because previous .then() didn't return anything,
    // so this .then() receives undefined
  });
```

**Key lesson:** Always `return` from `.then()` handlers when chaining. Without `return`, the chain breaks -- the next `.then()` gets `undefined` and the returned promise from `proceedToPayment()` is lost (its result is never used).

### Example 4: `.catch()` at the End -- Catches All Errors

```js
createOrder([]) // Empty cart --> will reject!
  .then(function (orderId) {
    console.log("Step 1:", orderId);     // SKIPPED -- promise rejected
    return proceedToPayment(orderId);
  })
  .then(function (paymentInfo) {
    console.log("Step 2:", paymentInfo);  // SKIPPED -- error propagating
    return showOrderSummary(paymentInfo);
  })
  .catch(function (err) {
    console.log("Error caught:", err.message);
    // Output: "Error caught: Cart is empty"
  });

// The error from createOrder propagated through .then() calls
// until it reached .catch()
```

### Example 5: `.catch()` in the Middle -- Chain Continues After Catch

```js
createOrder([]) // Empty cart --> will reject!
  .then(function (orderId) {
    console.log("Step 1:", orderId);     // SKIPPED
    return proceedToPayment(orderId);
  })
  .catch(function (err) {
    console.log("Caught:", err.message);
    // Output: "Caught: Cart is empty"
    // .catch() returns undefined by default (fulfilled promise)
  })
  .then(function (data) {
    console.log("Step 3:", data);
    // Output: "Step 3: undefined"
    // This RUNS because .catch() returned a fulfilled promise!
  })
  .then(function (data) {
    console.log("Step 4:", data);
    // Output: "Step 4: undefined"
    // This also runs!
  });
```

**Key insight:** `.catch()` does NOT stop the chain. After `.catch()` handles the error, the chain continues as if everything is fine. The `.catch()` returns a new fulfilled promise (with whatever value `.catch()` returns, or `undefined` if it returns nothing).

### Example 6: `.catch()` Returning a Value to Recover the Chain

```js
Promise.reject("Something went wrong")
  .catch(function (err) {
    console.log("Error handled:", err);
    return "default value"; // Recover with a fallback value
  })
  .then(function (val) {
    console.log("Recovered:", val);
  });

// Output:
// "Error handled: Something went wrong"
// "Recovered: default value"
```

This pattern is useful for providing fallback values when an operation fails.

### Example 7: `.catch()` Re-throwing an Error

```js
Promise.reject("Network error")
  .catch(function (err) {
    console.log("First catch:", err);
    throw new Error("Failed after retry"); // Re-throw!
  })
  .then(function (val) {
    console.log("This is SKIPPED"); // Does not run
  })
  .catch(function (err) {
    console.log("Second catch:", err.message);
  });

// Output:
// "First catch: Network error"
// "Second catch: Failed after retry"
```

If `.catch()` throws or returns a rejected promise, the error continues propagating down the chain.

### Example 8: `.finally()` -- Cleanup Regardless of Outcome

```js
function fetchData(shouldFail) {
  console.log("Loading started...");

  return new Promise(function (resolve, reject) {
    setTimeout(function () {
      if (shouldFail) {
        reject(new Error("Fetch failed"));
      } else {
        resolve({ name: "Akshay", age: 26 });
      }
    }, 1000);
  });
}

// Success case:
fetchData(false)
  .then(function (data) {
    console.log("Data:", data);
  })
  .catch(function (err) {
    console.log("Error:", err.message);
  })
  .finally(function () {
    console.log("Loading finished."); // Runs regardless!
  });

// Output:
// "Loading started..."
// "Data: { name: 'Akshay', age: 26 }"
// "Loading finished."


// Failure case:
fetchData(true)
  .then(function (data) {
    console.log("Data:", data);      // SKIPPED
  })
  .catch(function (err) {
    console.log("Error:", err.message);
  })
  .finally(function () {
    console.log("Loading finished."); // Runs regardless!
  });

// Output:
// "Loading started..."
// "Error: Fetch failed"
// "Loading finished."
```

### Example 9: `.finally()` Does Not Receive Arguments and Passes Through

```js
Promise.resolve("hello")
  .finally(function (val) {
    console.log("finally got:", val);  // "finally got: undefined"
    // .finally() does NOT receive the resolved value
    return "something else"; // This return value is IGNORED
  })
  .then(function (val) {
    console.log("then got:", val);     // "then got: hello"
    // .then() receives the ORIGINAL resolved value, not .finally()'s return
  });

// Output:
// "finally got: undefined"
// "then got: hello"
```

**Exception:** If `.finally()` throws an error or returns a rejected promise, that error DOES propagate:

```js
Promise.resolve("hello")
  .finally(function () {
    throw new Error("finally error");
  })
  .then(function (val) {
    console.log("then:", val); // SKIPPED
  })
  .catch(function (err) {
    console.log("catch:", err.message); // "catch: finally error"
  });
```

### Example 10: Tricky -- Multiple `.catch()` Blocks

```js
Promise.reject("Error at start")
  .then(function (val) {
    console.log("then 1:", val);       // SKIPPED
  })
  .catch(function (err) {
    console.log("catch 1:", err);       // "catch 1: Error at start"
    // Returns undefined (fulfilled promise)
  })
  .then(function (val) {
    console.log("then 2:", val);        // "then 2: undefined"
    throw new Error("Error in then 2"); // New error thrown!
  })
  .catch(function (err) {
    console.log("catch 2:", err.message); // "catch 2: Error in then 2"
  })
  .then(function (val) {
    console.log("then 3:", val);         // "then 3: undefined"
  });

// Output:
// "catch 1: Error at start"
// "then 2: undefined"
// "catch 2: Error in then 2"
// "then 3: undefined"
```

### Example 11: Tricky -- `.then()` with Two Arguments (Rarely Used)

```js
// .then() can take two arguments: onFulfilled and onRejected
Promise.reject("Error!")
  .then(
    function onFulfilled(val) {
      console.log("Success:", val);   // NOT called
    },
    function onRejected(err) {
      console.log("Handled:", err);   // "Handled: Error!"
      // This is similar to .catch(), but there is a subtle difference
    }
  )
  .then(function (val) {
    console.log("Next:", val);        // "Next: undefined"
    // Chain continues because the rejection was handled
  });

// Output:
// "Handled: Error!"
// "Next: undefined"
```

**Subtle difference from `.catch()`**: If the `onFulfilled` handler itself throws, the `onRejected` in the same `.then()` will NOT catch it. A `.catch()` on the next line would.

```js
Promise.resolve("ok")
  .then(
    function (val) { throw new Error("oops"); },  // throws!
    function (err) { console.log("caught:", err); } // Does NOT catch the above throw!
  )
  .catch(function (err) {
    console.log("catch got it:", err.message); // "catch got it: oops"
  });
```

---

## Edge Cases & Gotchas

1. **Forgetting to `return` in `.then()` is the #1 chaining bug.**
   The chain appears to work but downstream `.then()` handlers receive `undefined`. This is a silent bug that is hard to debug.

2. **`.catch()` does NOT terminate the chain.**
   Code after `.catch()` still executes. If you want to stop the chain after an error, you must throw inside `.catch()` or not have subsequent `.then()` calls.

3. **`.finally()` does not receive any argument.**
   Unlike `.then()` and `.catch()`, `.finally()` gets no parameter. It also does not alter the resolved value (it passes through), unless it throws.

4. **A `.then()` handler that returns a rejected promise triggers the next `.catch()`.**
   ```js
   Promise.resolve("ok")
     .then(function () {
       return Promise.reject("bad"); // returns rejected promise
     })
     .catch(function (err) {
       console.log(err); // "bad"
     });
   ```

5. **Calling `reject()` does not throw an exception.** It just settles the promise. Code after `reject()` in the executor still runs:
   ```js
   new Promise(function (resolve, reject) {
     reject("error");
     console.log("This still runs"); // YES, it runs
   });
   ```

6. **An error thrown inside the executor is automatically caught** and results in the promise being rejected:
   ```js
   const p = new Promise(function (resolve, reject) {
     throw new Error("oops"); // Same as calling reject(new Error("oops"))
   });
   p.catch(err => console.log(err.message)); // "oops"
   ```

7. **Returning a non-thenable value from `.then()` wraps it in a resolved promise:**
   ```js
   Promise.resolve(1)
     .then(val => val + 1) // returns 2, wrapped in Promise.resolve(2)
     .then(val => console.log(val)); // 2
   ```

8. **An unhandled rejection inside `.then()` does NOT crash synchronous code:**
   ```js
   Promise.resolve()
     .then(() => { throw new Error("async error"); });
   console.log("This runs fine"); // Still runs, the error is async
   ```

---

## Interview Questions with Model Answers

### Q1: How does Promise chaining work?

**Model Answer:**
Promise chaining works because every `.then()` call returns a **new Promise**. This new promise resolves with whatever value the `.then()` handler returns. This allows us to chain multiple `.then()` calls one after another, where each step receives the result of the previous step.

The critical rule is that you **must return** a value from inside the `.then()` handler for it to be passed to the next `.then()` in the chain. If you forget to return, the next `.then()` receives `undefined`.

When the `.then()` handler returns:
- A plain value: the next `.then()` receives that value
- A Promise: the next `.then()` waits for that promise to settle and receives its result
- Nothing (no return statement): the next `.then()` receives `undefined`

```js
fetch("/api/user")
  .then(response => response.json())       // returns a Promise
  .then(user => fetch(`/api/posts/${user.id}`))  // returns a Promise
  .then(response => response.json())       // returns a Promise
  .then(posts => console.log(posts));      // end of chain
```

Each step depends on the previous step's result, forming a clean, readable sequence of async operations without nested callbacks.

---

### Q2: Where should you place `.catch()` in a promise chain? Does its position matter?

**Model Answer:**
Yes, the position of `.catch()` matters significantly.

**`.catch()` only catches errors that occur ABOVE it in the chain.** It does not catch errors from `.then()` calls that come after it.

There are two common patterns:

1. **`.catch()` at the end** (most common): catches errors from any step in the entire chain.
   ```js
   step1()
     .then(step2)
     .then(step3)
     .catch(handleError); // catches errors from step1, step2, or step3
   ```

2. **`.catch()` in the middle**: catches errors from steps above it, and the chain continues after it.
   ```js
   step1()
     .then(step2)
     .catch(handleError) // catches errors from step1 or step2
     .then(step3);       // this RUNS even if catch was triggered
   ```

An important behavior: after `.catch()` handles an error, the chain continues as if the error was resolved. The `.catch()` returns a new fulfilled promise (with whatever `.catch()` returns). If you want the error to stop the chain, you must re-throw inside `.catch()`.

For most real-world scenarios, placing `.catch()` at the end of the chain is the safest approach, ensuring all errors are handled.

---

### Q3: What happens if you don't return a value from `.then()`?

**Model Answer:**
If you don't return a value from a `.then()` handler, the next `.then()` in the chain receives `undefined`. This is one of the most common bugs in promise chains.

```js
Promise.resolve(1)
  .then(val => {
    console.log(val);     // 1
    val + 1;              // computed but NOT returned!
  })
  .then(val => {
    console.log(val);     // undefined (not 2!)
  });
```

This is especially problematic when the `.then()` handler calls an async function that returns a promise but does not return that promise:

```js
getUser()
  .then(user => {
    fetchPosts(user.id); // returns a promise, but we didn't return it!
  })
  .then(posts => {
    console.log(posts);  // undefined, not the posts array!
  });
```

The correct version:
```js
getUser()
  .then(user => {
    return fetchPosts(user.id); // return the promise!
  })
  .then(posts => {
    console.log(posts);  // now we get the actual posts
  });
```

Or more concisely with arrow functions:
```js
getUser()
  .then(user => fetchPosts(user.id)) // implicit return with arrow
  .then(posts => console.log(posts));
```

---

### Q4: What is the difference between `.catch()` and the second argument of `.then()`?

**Model Answer:**
Both can handle rejections, but there is a subtle and important difference:

`.then(onFulfilled, onRejected)` -- the `onRejected` handler only catches rejections from the promise that `.then()` is called on. It does **NOT** catch errors thrown by the `onFulfilled` handler in the same `.then()` call.

`.catch(onRejected)` -- catches rejections from **any** previous step, including the `.then()` handler immediately before it.

```js
// Using .then(onFulfilled, onRejected):
somePromise.then(
  function () { throw new Error("oops"); },  // this throws
  function (err) { /* will NOT catch the error above */ }
);

// Using .catch():
somePromise
  .then(function () { throw new Error("oops"); })  // this throws
  .catch(function (err) { /* WILL catch the error above */ });
```

For this reason, using `.catch()` is generally preferred over the two-argument form of `.then()`, as it provides more comprehensive error handling.

---

### Q5: What does `.finally()` do and when would you use it?

**Model Answer:**
`.finally()` is a handler that runs when a promise settles, regardless of whether it was fulfilled or rejected. It is called without any arguments and is primarily used for cleanup operations.

Key characteristics:
1. It does NOT receive the resolved value or rejection reason as an argument.
2. It "passes through" the original result -- the next `.then()` or `.catch()` after `.finally()` receives the original value, not `.finally()`'s return value.
3. Exception: if `.finally()` throws an error or returns a rejected promise, that error propagates and overrides the original result.

Common use cases:
- Hiding loading spinners or indicators
- Closing database connections
- Releasing resources or locks
- Resetting UI state

```js
showLoadingSpinner();
fetchData()
  .then(data => displayData(data))
  .catch(err => showError(err))
  .finally(() => hideLoadingSpinner()); // always hide the spinner
```

The `.finally()` method was added in ES2018 and is now widely supported.

---

## Key Takeaways

- Create promises with `new Promise(function(resolve, reject) { ... })`. The executor runs immediately.
- **Promise chaining** works because `.then()` always returns a new Promise. Each `.then()` receives the result of the previous `.then()`.
- **Always `return`** from `.then()` handlers when chaining. Forgetting `return` means the next `.then()` gets `undefined`.
- **`.catch()` placement matters**: it only catches errors from steps **above** it in the chain, not below.
- **`.catch()` does not terminate the chain**: execution continues to subsequent `.then()` handlers after a `.catch()`, unless the catch itself throws.
- Use `.catch()` at the **end** of the chain to catch all possible errors. Place it in the **middle** only if you want the chain to recover and continue.
- **`.finally()`** runs regardless of outcome. It receives no arguments and passes through the original result. Use it for cleanup.
- Throwing an error inside a `.then()` handler is equivalent to returning a rejected promise -- the error propagates to the next `.catch()`.
- Prefer `.catch()` over the two-argument form of `.then()` for more comprehensive error handling.
- Always handle promise rejections to avoid unhandled rejection warnings in production.
