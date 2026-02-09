# Episode 22 - async/await in JavaScript

## Concept Summary

`async` and `await` are syntactic sugar built on top of Promises. They allow us to write asynchronous code that reads like synchronous code, making it easier to understand, write, and debug. Under the hood, `async`/`await` still uses Promises -- it is not a new mechanism, but a cleaner syntax for working with the same Promise infrastructure. Understanding how `async`/`await` works behind the scenes (specifically how the Call Stack is freed and the function is suspended) is critical for interviews.

---

## Core Concepts

### 1. `async` Functions

An `async` function **always returns a Promise**, no matter what you return from it.

- If you return a **non-promise value**, it is automatically wrapped in `Promise.resolve()`.
- If you return a **Promise**, it is returned as-is (not double-wrapped).
- If the function **throws**, the returned promise is rejected.

```
+------------------------------------------------+
|  async function getData() {                     |
|    return "Namaste";                            |
|  }                                              |
|                                                 |
|  What JS does internally:                       |
|  return Promise.resolve("Namaste");             |
|                                                 |
|  getData() --> Promise {<fulfilled>: "Namaste"} |
+------------------------------------------------+
```

### 2. `await` Keyword

`await` pauses the execution of the `async` function until the awaited Promise settles. But crucially, **it does NOT block the main thread** -- the async function is suspended and removed from the Call Stack, allowing other code to execute.

```
+----------------------------------------------------------------+
|  async function handleOrder() {                                 |
|    console.log("Start");                                        |
|    const order = await createOrder(cart);  // <-- suspends here |
|    console.log("Order:", order);           // resumes when done  |
|  }                                                              |
|                                                                 |
|  handleOrder();                                                 |
|  console.log("After calling handleOrder");                      |
+----------------------------------------------------------------+

Output:
  "Start"
  "After calling handleOrder"    <-- This runs WHILE awaiting!
  "Order: ORD-123"               <-- Resumes after promise settles
```

### 3. Behind the Scenes -- How `await` Works

```
Call Stack during execution of an async function with await:

Timeline:
=========

Step 1: handleOrder() is called
  +-------------------+
  | handleOrder()     |   <-- pushed onto Call Stack
  | console.log(...)  |
  +-------------------+

Step 2: await is reached
  +-------------------+
  |                   |   <-- handleOrder() is SUSPENDED & REMOVED
  |                   |       from Call Stack. It's not blocking!
  +-------------------+

  Other synchronous code runs freely...
  The promise is being awaited in the background.

Step 3: Awaited promise settles
  +-------------------+
  | handleOrder()     |   <-- handleOrder() is RESUMED on Call Stack
  | (continues from   |       execution picks up right after await
  |  where it left)   |
  +-------------------+
```

**Key insight:** The async function is **suspended**, not **blocking**. The Call Stack is freed, and the engine can execute other code. When the awaited promise settles, the async function is placed back on the Call Stack via the Microtask Queue.

### 4. `.then()` vs `await` -- Execution Difference

```
.then() approach:             await approach:
==================            ================

function handleOrder() {      async function handleOrder() {
  createOrder(cart)              const order = await createOrder(cart);
    .then(order => {             console.log(order);
      console.log(order);      }
    });
}

In .then():                   In await:
- JS does NOT wait            - JS SUSPENDS the function
- .then() callback is         - Call Stack is freed
  registered and JS           - When promise resolves, the
  moves on                      function RESUMES from where
- The callback runs later       it was suspended
  via Microtask Queue         - Also runs via Microtask Queue
```

Both approaches are functionally equivalent -- they produce the same result. The difference is in code readability and how the flow is expressed.

### 5. Error Handling

```
+----------------------------------------------+
|  Two ways to handle errors with async/await:  |
|                                               |
|  WAY 1: try/catch inside the function         |
|  +-----------------------------------------+  |
|  | async function fn() {                   |  |
|  |   try {                                 |  |
|  |     const data = await riskyOperation().|  |
|  |   } catch (err) {                       |  |
|  |     console.log(err);                   |  |
|  |   }                                     |  |
|  | }                                       |  |
|  +-----------------------------------------+  |
|                                               |
|  WAY 2: .catch() on the function call         |
|  +-----------------------------------------+  |
|  | async function fn() {                   |  |
|  |   const data = await riskyOperation();  |  |
|  | }                                       |  |
|  | fn().catch(err => console.log(err));     |  |
|  +-----------------------------------------+  |
+----------------------------------------------+
```

---

## Code Examples

### Example 1: Basic `async` Function -- Always Returns a Promise

```js
// Case 1: returning a plain value
async function greet() {
  return "Namaste";
}

const result = greet();
console.log(result);
// Output: Promise {<fulfilled>: "Namaste"}
// NOT "Namaste" -- it's a Promise!

greet().then(function (val) {
  console.log(val);
  // Output: "Namaste"
});


// Case 2: returning a Promise explicitly
async function greetAsync() {
  return Promise.resolve("Hello");
}

greetAsync().then(function (val) {
  console.log(val);
  // Output: "Hello" (not double-wrapped in a Promise)
});


// Case 3: returning nothing
async function doNothing() {
  // no return statement
}

doNothing().then(function (val) {
  console.log(val);
  // Output: undefined (wrapped in a fulfilled Promise)
});
```

### Example 2: Basic `await` Usage

```js
function resolveAfter(ms, value) {
  return new Promise(function (resolve) {
    setTimeout(() => resolve(value), ms);
  });
}

async function demo() {
  console.log("Before await");

  const result = await resolveAfter(2000, "Done!");
  // Execution PAUSES here for 2 seconds
  // But the main thread is NOT blocked!

  console.log("After await:", result);
}

demo();
console.log("This runs IMMEDIATELY, not after 2 seconds!");

// Output:
// "Before await"
// "This runs IMMEDIATELY, not after 2 seconds!"
// (2 seconds pass...)
// "After await: Done!"
```

**Explanation:**
1. `demo()` is called. It logs "Before await".
2. `await` is hit. `demo()` is **suspended** and removed from the Call Stack.
3. The Call Stack is free. `console.log("This runs IMMEDIATELY...")` executes immediately.
4. After 2 seconds, the promise resolves. `demo()` is placed back on the Call Stack via the Microtask Queue.
5. Execution resumes: `"After await: Done!"` is logged.

### Example 3: Sequential `await` -- The E-commerce Flow

```js
function createOrder(cart) {
  return new Promise(function (resolve, reject) {
    if (!cart.length) return reject(new Error("Cart is empty"));
    setTimeout(() => resolve("ORD-123"), 1000);
  });
}

function proceedToPayment(orderId) {
  return new Promise(function (resolve) {
    setTimeout(() => resolve({ orderId, amount: 500 }), 1000);
  });
}

function showOrderSummary(paymentInfo) {
  return new Promise(function (resolve) {
    setTimeout(() => resolve("Summary: " + JSON.stringify(paymentInfo)), 1000);
  });
}

// Using async/await -- reads like synchronous code!
async function handleOrder() {
  const orderId = await createOrder(["shoes", "pants"]);
  console.log("Order:", orderId);

  const paymentInfo = await proceedToPayment(orderId);
  console.log("Payment:", paymentInfo);

  const summary = await showOrderSummary(paymentInfo);
  console.log(summary);
}

handleOrder();

// Output (each ~1 second apart):
// "Order: ORD-123"
// "Payment: { orderId: 'ORD-123', amount: 500 }"
// "Summary: {\"orderId\":\"ORD-123\",\"amount\":500}"
```

### Example 4: Comparing `.then()` Chain vs `async/await` -- Same Logic

```js
// ========== .then() chain ==========
function handleOrderWithThen() {
  createOrder(["shoes"])
    .then(function (orderId) {
      console.log("Order:", orderId);
      return proceedToPayment(orderId);
    })
    .then(function (paymentInfo) {
      console.log("Payment:", paymentInfo);
      return showOrderSummary(paymentInfo);
    })
    .then(function (summary) {
      console.log(summary);
    })
    .catch(function (err) {
      console.log("Error:", err.message);
    });
}


// ========== async/await (equivalent) ==========
async function handleOrderWithAwait() {
  try {
    const orderId = await createOrder(["shoes"]);
    console.log("Order:", orderId);

    const paymentInfo = await proceedToPayment(orderId);
    console.log("Payment:", paymentInfo);

    const summary = await showOrderSummary(paymentInfo);
    console.log(summary);
  } catch (err) {
    console.log("Error:", err.message);
  }
}

// Both produce the EXACT same output. async/await is just cleaner syntax.
```

### Example 5: Error Handling with try/catch

```js
async function handleOrder() {
  try {
    const orderId = await createOrder([]); // Empty cart --> rejects!
    console.log("Order:", orderId);        // SKIPPED

    const paymentInfo = await proceedToPayment(orderId); // SKIPPED
    console.log("Payment:", paymentInfo);                 // SKIPPED
  } catch (err) {
    console.log("Error caught:", err.message);
    // Output: "Error caught: Cart is empty"
  }
}

handleOrder();
```

**Explanation:** When the awaited promise rejects, it throws an error inside the `async` function. This error is caught by the `try/catch` block, just like synchronous error handling. The remaining `await` statements are skipped.

### Example 6: Error Handling with `.catch()` on Function Call

```js
async function handleOrder() {
  const orderId = await createOrder([]); // Rejects! No try/catch here.
  console.log("Order:", orderId);        // SKIPPED
}

// Handle error externally using .catch()
handleOrder().catch(function (err) {
  console.log("Error caught externally:", err.message);
  // Output: "Error caught externally: Cart is empty"
});
```

Both approaches (try/catch inside vs .catch() outside) are valid. Use try/catch when you need to handle errors differently for different `await` statements. Use `.catch()` on the call when you want a single error handler.

### Example 7: Parallel Execution with `await` -- The Right and Wrong Way

```js
function fetchUser() {
  return new Promise(resolve => setTimeout(() => resolve("User"), 2000));
}

function fetchPosts() {
  return new Promise(resolve => setTimeout(() => resolve("Posts"), 3000));
}

// WRONG: Sequential (takes 5 seconds total)
async function loadSequential() {
  console.time("sequential");
  const user = await fetchUser();   // waits 2 seconds
  const posts = await fetchPosts(); // THEN waits 3 more seconds
  console.log(user, posts);
  console.timeEnd("sequential");
  // Total time: ~5 seconds (2 + 3)
}

// RIGHT: Parallel (takes 3 seconds total)
async function loadParallel() {
  console.time("parallel");
  const userPromise = fetchUser();   // Start BOTH immediately
  const postsPromise = fetchPosts(); // (no await yet!)

  const user = await userPromise;    // Now await both
  const posts = await postsPromise;
  console.log(user, posts);
  console.timeEnd("parallel");
  // Total time: ~3 seconds (max of 2 and 3)
}

// BEST: Use Promise.all for parallel (cleaner)
async function loadParallelBest() {
  console.time("parallel-best");
  const [user, posts] = await Promise.all([fetchUser(), fetchPosts()]);
  console.log(user, posts);
  console.timeEnd("parallel-best");
  // Total time: ~3 seconds
}
```

**Key lesson:** If two async operations are **independent** of each other, do NOT `await` them sequentially. Either start both promises first and then `await`, or use `Promise.all()`.

### Example 8: `await` with Non-Promise Values

```js
async function demo() {
  const val = await 42; // Not a promise, but await still works
  console.log(val);     // 42

  const str = await "hello";
  console.log(str);     // "hello"
}

demo();

// Output:
// 42
// "hello"
```

When `await` receives a non-promise value, it wraps it in `Promise.resolve()` first. So `await 42` becomes `await Promise.resolve(42)`. It still yields to the event loop before continuing.

### Example 9: Tricky -- `await` Inside a Loop

```js
async function processItems(items) {
  // Sequential processing -- each iteration waits for the previous
  for (const item of items) {
    const result = await processItem(item);
    console.log(result);
  }
  // Total time: sum of ALL processing times

  // For parallel processing, use Promise.all:
  const results = await Promise.all(items.map(item => processItem(item)));
  console.log(results);
  // Total time: max of individual processing times
}

function processItem(item) {
  return new Promise(resolve => {
    setTimeout(() => resolve(`Processed: ${item}`), 1000);
  });
}

processItems(["A", "B", "C"]);

// Sequential output (each 1 second apart):
// "Processed: A"
// "Processed: B"
// "Processed: C"
//
// Then parallel output (all at once, 1 second after the sequential batch):
// ["Processed: A", "Processed: B", "Processed: C"]
```

### Example 10: Tricky -- Top-Level `await`

```js
// In ES Modules (type="module" in browser, or .mjs in Node),
// you can use await at the top level:

// index.mjs
const response = await fetch("https://api.github.com/users/akshaymarch7");
const data = await response.json();
console.log(data);

// In regular scripts (non-modules), top-level await is NOT allowed:
// SyntaxError: await is only valid in async functions and the top level bodies of modules

// Workaround for non-modules -- use an IIFE:
(async function () {
  const response = await fetch("https://api.github.com/users/akshaymarch7");
  const data = await response.json();
  console.log(data);
})();
```

### Example 11: Tricky -- `async` Function Throwing an Error

```js
async function willThrow() {
  throw new Error("Something broke");
}

// The thrown error becomes a rejected promise
willThrow();
// Unhandled promise rejection: Error: Something broke

// Proper handling:
willThrow().catch(err => console.log("Caught:", err.message));
// Output: "Caught: Something broke"
```

An error thrown inside an `async` function does NOT crash the program synchronously. It results in a rejected promise, which must be handled with `.catch()` or `try/catch` in the caller.

### Example 12: Real-World Example -- Fetch with async/await

```js
async function getUserData(username) {
  try {
    // Step 1: Fetch user profile
    const response = await fetch(`https://api.github.com/users/${username}`);

    // Step 2: Check if response is OK
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    // Step 3: Parse JSON
    const userData = await response.json();
    // Note: response.json() also returns a promise!

    console.log("Name:", userData.name);
    console.log("Public repos:", userData.public_repos);

    return userData;
  } catch (err) {
    console.error("Failed to fetch user:", err.message);
    return null; // Return fallback value
  }
}

getUserData("akshaymarch7");

// Output:
// "Name: Akshay Saini"
// "Public repos: 30" (approximate)
```

---

## Edge Cases & Gotchas

1. **`await` can only be used inside an `async` function** (or at the top level of an ES module).
   ```js
   function notAsync() {
     const data = await fetch("/api"); // SyntaxError!
   }
   ```

2. **`await` does NOT block the main thread.** This is the most common misconception. The `async` function is suspended, but the Call Stack is freed. Other code runs normally.

3. **Sequential `await` is a performance trap** when operations are independent.
   ```js
   // BAD: takes 4 seconds
   const a = await fetchA(); // 2 seconds
   const b = await fetchB(); // 2 more seconds

   // GOOD: takes 2 seconds
   const [a, b] = await Promise.all([fetchA(), fetchB()]);
   ```

4. **`await` with `forEach` does NOT work as expected.**
   ```js
   // BROKEN: forEach does not await each iteration
   [1, 2, 3].forEach(async (num) => {
     await doSomething(num); // These all fire at once!
   });

   // CORRECT: use for...of loop
   for (const num of [1, 2, 3]) {
     await doSomething(num); // Sequential
   }
   ```
   `forEach` calls the callback but does not await the returned promise. Use `for...of` for sequential processing.

5. **Returning `await` is usually redundant** but matters inside `try/catch`:
   ```js
   // These are functionally the same:
   async function foo() { return await fetchData(); }
   async function bar() { return fetchData(); }

   // BUT inside try/catch, return await matters:
   async function baz() {
     try {
       return await fetchData(); // Error IS caught by try/catch
     } catch (err) {
       console.log("Caught"); // This runs if fetchData rejects
     }
   }

   async function qux() {
     try {
       return fetchData(); // Error is NOT caught -- promise passes through!
     } catch (err) {
       console.log("NOT caught"); // This does NOT run
     }
   }
   ```

6. **An `async` function without `await` is legal** but the function still returns a Promise:
   ```js
   async function noAwait() {
     return 42;
   }
   console.log(noAwait()); // Promise {<fulfilled>: 42}
   ```

7. **`await` pauses only the enclosing `async` function**, not any outer function:
   ```js
   async function inner() {
     await new Promise(r => setTimeout(r, 1000));
     console.log("inner done");
   }

   function outer() {
     inner(); // fires and forgets -- outer does NOT wait
     console.log("outer continues immediately");
   }

   outer();
   // Output:
   // "outer continues immediately"
   // (1 second later) "inner done"
   ```

---

## Interview Questions with Model Answers

### Q1: What is async/await in JavaScript? Is it something new or built on top of existing features?

**Model Answer:**
`async/await` is syntactic sugar built on top of **Promises**. It is not a new async mechanism -- it uses the same Promise infrastructure under the hood but provides a cleaner, more readable syntax for writing asynchronous code.

An `async` function always returns a Promise. The `await` keyword can only be used inside an `async` function (or at the top level of an ES module). When `await` is encountered, it pauses the execution of the `async` function until the awaited promise settles, then resumes with the resolved value.

The key benefit is readability: async/await makes asynchronous code look and behave like synchronous code, eliminating the need for `.then()` chains while maintaining the same non-blocking behavior.

```js
// Promise .then() chain:
function getData() {
  return fetch("/api/data")
    .then(res => res.json())
    .then(data => {
      console.log(data);
      return data;
    });
}

// Same logic with async/await:
async function getData() {
  const res = await fetch("/api/data");
  const data = await res.json();
  console.log(data);
  return data;
}
```

Both are functionally identical, but async/await is easier to read, especially when there are many sequential steps or conditional logic.

---

### Q2: Does `await` block the main thread? Explain how it works behind the scenes.

**Model Answer:**
No, `await` does **NOT** block the main thread. This is a critical distinction and a very common misconception.

Here is what actually happens behind the scenes:

1. The `async` function starts executing on the Call Stack like any normal function.
2. When `await` is encountered, the `async` function is **suspended**. It is removed from the Call Stack.
3. The Call Stack is now free. Any other synchronous code (code that called the async function, event handlers, etc.) continues to execute normally.
4. When the awaited promise settles, a microtask is queued. When the Call Stack is empty and the event loop picks up this microtask, the `async` function is placed back on the Call Stack and resumes execution from the point right after the `await`.

So `await` does not freeze the thread or prevent other code from running. It only pauses the specific `async` function that contains it. The rest of the application continues normally.

```js
async function demo() {
  console.log("1 - before await");
  await somePromise;
  console.log("3 - after await (resumes later)");
}

demo();
console.log("2 - this runs while demo is suspended!");

// Output order: 1, 2, 3
```

---

### Q3: How do you handle errors in async/await?

**Model Answer:**
There are two primary approaches:

**Approach 1: `try/catch` inside the async function (most common)**
```js
async function fetchData() {
  try {
    const response = await fetch("/api/data");
    const data = await response.json();
    return data;
  } catch (err) {
    console.error("Error:", err.message);
    return null; // fallback value
  }
}
```

This is the most common approach. When an awaited promise rejects, it throws an error that is caught by the `catch` block. This works identically to synchronous try/catch.

**Approach 2: `.catch()` on the function call**
```js
async function fetchData() {
  const response = await fetch("/api/data");
  const data = await response.json();
  return data;
}

fetchData().catch(err => console.error("Error:", err.message));
```

This keeps the `async` function clean and lets the caller decide how to handle errors.

**Approach 3: Per-await catch (for granular error handling)**
```js
async function loadDashboard() {
  const user = await fetchUser().catch(() => null);
  const posts = await fetchPosts().catch(() => []);
  // Each operation has its own fallback
  return { user, posts };
}
```

The choice depends on the use case. Use `try/catch` when you want to handle all errors in one place. Use `.catch()` on individual awaits when different operations have different fallback strategies.

---

### Q4: What is the difference between `await`-ing sequentially vs using `Promise.all()`?

**Model Answer:**
When you have multiple independent async operations, how you `await` them matters for performance:

**Sequential `await`** -- each operation waits for the previous one to complete:
```js
const user = await fetchUser();    // 2 seconds
const posts = await fetchPosts();  // 3 more seconds
// Total: 5 seconds
```

**`Promise.all()`** -- all operations run concurrently:
```js
const [user, posts] = await Promise.all([
  fetchUser(),   // starts immediately
  fetchPosts(),  // also starts immediately
]);
// Total: 3 seconds (max of 2 and 3)
```

Use sequential `await` when each operation depends on the result of the previous one (e.g., fetch user, then fetch that user's posts). Use `Promise.all()` when operations are independent and can run in parallel.

However, `Promise.all()` has a fail-fast behavior: if any promise rejects, the entire `Promise.all()` rejects. If you want all results regardless of failures, use `Promise.allSettled()`.

---

### Q5: Can you use `await` outside of an `async` function?

**Model Answer:**
In regular scripts, no -- `await` can only be used inside an `async` function. Using it outside results in a `SyntaxError`.

However, **top-level `await`** is supported in **ES Modules** (ECMAScript modules). This was introduced in ES2022.

```js
// In an ES Module (type="module" in HTML, or .mjs file in Node.js):
const response = await fetch("/api/data"); // Valid!
const data = await response.json();
```

For non-module scripts, you can use an **Immediately Invoked Async Function Expression (IIAFE)** as a workaround:
```js
(async () => {
  const response = await fetch("/api/data");
  const data = await response.json();
  console.log(data);
})();
```

Top-level `await` also has an important implication for module loading: it makes the module's evaluation asynchronous, meaning any module that imports it will wait until the top-level `await` resolves before its own code runs.

---

## Key Takeaways

- `async` functions **always return a Promise**. A non-promise return value is automatically wrapped in `Promise.resolve()`.
- `await` **pauses the async function**, not the entire main thread. The Call Stack is freed while waiting, allowing other code to run.
- `await` can only be used inside an `async` function or at the top level of an ES module.
- **Error handling** in async/await uses `try/catch` (inside the function) or `.catch()` (on the function call) -- both are valid patterns.
- For **independent async operations**, use `Promise.all()` instead of sequential `await` to run them in parallel and save time.
- **`await` with `forEach` does not work** as expected -- use `for...of` for sequential processing of arrays.
- `return await` inside `try/catch` behaves differently from `return` without `await` -- the `await` version properly catches rejections, while the non-`await` version lets the rejection escape the `try/catch`.
- async/await is syntactic sugar over Promises -- understanding Promises is essential to understanding async/await.
- When debugging, remember that the async function resumes via the **Microtask Queue**, just like `.then()` handlers.
