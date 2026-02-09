# Episode 20 - Promises in JavaScript

## Concept Summary

A **Promise** is an object representing the eventual completion or failure of an asynchronous operation. It is the foundation of modern asynchronous JavaScript and one of the most frequently asked interview topics. Promises solve critical problems that existed with the older callback pattern -- namely **Inversion of Control** and **Callback Hell**. Instead of handing our function over to some other code (and hoping it gets called correctly), we receive a Promise object back and attach our handler to it. This keeps control in our hands.

---

## Core Concepts

### 1. The Problem with Callbacks -- Inversion of Control

Before Promises, we relied entirely on callbacks. The fundamental issue: we **pass our function into** someone else's code and trust them to call it correctly.

```js
// OLD WAY -- Callback Pattern
// We hand our callback to createOrder. We HOPE it calls it once, correctly.
createOrder(cart, function (orderId) {
  proceedToPayment(orderId);
});
```

Problems with this approach:
- What if `createOrder` never calls our callback?
- What if `createOrder` calls our callback **twice**?
- What if `createOrder` calls our callback with wrong data?
- We have **no control** -- we've handed our function away.

This is called **Inversion of Control** -- we've inverted the control of our program's flow by handing it to a third-party function.

### 2. The Promise Way -- We Keep Control

```js
// NEW WAY -- Promise Pattern
const promise = createOrder(cart);

// We attach our callback TO the promise object. We keep control!
promise.then(function (orderId) {
  proceedToPayment(orderId);
});
```

The key difference:
- **Callbacks**: We pass our function INTO `createOrder` (giving up control)
- **Promises**: `createOrder` returns a Promise, and we attach our callback TO that promise (keeping control)

### 3. What Is a Promise Object?

A Promise is a plain JavaScript object with a special internal structure:

```
+--------------------------------------------+
|              Promise Object                 |
|--------------------------------------------|
|  [[PromiseState]]:  "pending"               |
|  [[PromiseResult]]: undefined               |
+--------------------------------------------+
          |
          |  (async operation completes)
          v
+--------------------------------------------+
|         EITHER (Fulfilled)                  |
|--------------------------------------------|
|  [[PromiseState]]:  "fulfilled"             |
|  [[PromiseResult]]: <value>                 |
+--------------------------------------------+
          OR
+--------------------------------------------+
|         OR (Rejected)                       |
|--------------------------------------------|
|  [[PromiseState]]:  "rejected"              |
|  [[PromiseResult]]: <error>                 |
+--------------------------------------------+
```

### 4. Promise Lifecycle (ASCII Diagram)

```
                    +-------------------+
                    |     PENDING       |
                    | state: "pending"  |
                    | result: undefined |
                    +-------------------+
                       /            \
                      /              \
              resolve(value)     reject(error)
                    /                \
                   v                  v
     +-------------------+   +-------------------+
     |    FULFILLED       |   |     REJECTED      |
     | state: "fulfilled" |   | state: "rejected" |
     | result: value      |   | result: error     |
     +-------------------+   +-------------------+
              |                        |
              v                        v
        .then(handler)           .catch(handler)
              |                        |
              v                        v
     handler(value) runs       handler(error) runs
     (queued in Microtask Q)   (queued in Microtask Q)
```

### 5. Promise States -- Immutability

A promise can only transition **once**:
- `pending` --> `fulfilled` (via `resolve()`)
- `pending` --> `rejected` (via `reject()`)

Once settled (fulfilled or rejected), the state **NEVER changes again**. The promise is **immutable** once settled.

```
Timeline:
  t=0     t=1          t=2 (ignored!)
  |--------|------------|
  pending  fulfilled    resolve() called again --> NO EFFECT
                        reject() called --> NO EFFECT
```

This immutability solves the "callback called twice" problem. Even if the internal code tries to resolve or reject the promise multiple times, only the first call takes effect.

### 6. Microtask Queue Priority

When a `.then()` handler is ready to execute, it goes into the **Microtask Queue**, not the regular Callback Queue (also called the Task Queue or Macrotask Queue).

```
+------------------------------------------------------+
|                    EVENT LOOP                         |
|                                                      |
|  Call Stack         Microtask Queue    Callback Queue |
|  +----------+      +-----------+     +------------+  |
|  |          |  <-- | .then()   | <-- | setTimeout |  |
|  |          |      | .catch()  |     | setInterval|  |
|  |          |      | .finally()|     | DOM events |  |
|  |          |      | await     |     |            |  |
|  +----------+      +-----------+     +------------+  |
|                         ^                    ^        |
|                         |                    |        |
|                  HIGHER PRIORITY      LOWER PRIORITY  |
|                                                      |
|  Event Loop checks Microtask Queue FIRST.            |
|  ALL microtasks run before ANY macrotask.             |
+------------------------------------------------------+
```

Microtask Queue has **higher priority** than the Callback Queue. The event loop will drain ALL microtasks before picking up the next macrotask.

---

## Code Examples

### Example 1: Basic -- Understanding the Promise Object

```js
const GITHUB_API = "https://api.github.com/users/akshaymarch7";

const user = fetch(GITHUB_API);

// At this point, user is a Promise in "pending" state
console.log(user);
// Output: Promise {<pending>}

// Attach a handler for when the promise fulfills
user.then(function (data) {
  console.log(data);
});
// Output (after network response): Response { ... }
```

**What happens step-by-step:**
1. `fetch()` is called -- it immediately returns a Promise in `pending` state.
2. `console.log(user)` runs synchronously -- it logs `Promise {<pending>}` because the fetch hasn't completed yet.
3. `.then()` attaches a callback to the promise -- this callback will run when the promise fulfills.
4. When the network response arrives, the promise transitions from `pending` to `fulfilled`.
5. The `.then()` handler is queued in the Microtask Queue.
6. When the Call Stack is empty, the event loop picks up the handler from the Microtask Queue and executes it.

### Example 2: Callback Pattern vs Promise Pattern (Side-by-Side)

```js
// ============ CALLBACK PATTERN (OLD) ============

function createOrderCallback(cart, callback) {
  // Simulate async operation
  setTimeout(function () {
    const orderId = "12345";
    callback(orderId); // We HOPE this is called correctly
    callback(orderId); // BUG: callback called twice! No protection!
  }, 2000);
}

createOrderCallback(cart, function (orderId) {
  proceedToPayment(orderId);
});

// Problem 1: proceedToPayment will be called TWICE
// Problem 2: We have no control over when/how our callback is invoked


// ============ PROMISE PATTERN (NEW) ============

function createOrderPromise(cart) {
  return new Promise(function (resolve, reject) {
    // Simulate async operation
    setTimeout(function () {
      const orderId = "12345";
      resolve(orderId);
      resolve(orderId); // Second call is IGNORED -- Promise already settled!
    }, 2000);
  });
}

const promise = createOrderPromise(cart);

promise.then(function (orderId) {
  proceedToPayment(orderId);
});

// proceedToPayment is called exactly ONCE
// Promise is immutable after settlement -- second resolve() has no effect
```

### Example 3: Inspecting Promise States in the Browser

```js
const p = fetch("https://api.github.com/users/akshaymarch7");

// Immediately after fetch
console.log(p);
// Promise {<pending>}
//   [[Prototype]]: Promise
//   [[PromiseState]]: "pending"
//   [[PromiseResult]]: undefined

// After some time (once the network request completes)
// If you inspect `p` in the console again:
// Promise {<fulfilled>: Response}
//   [[Prototype]]: Promise
//   [[PromiseState]]: "fulfilled"
//   [[PromiseResult]]: Response { ... }
```

**Note:** `[[PromiseState]]` and `[[PromiseResult]]` are internal properties. You cannot access them directly in code (e.g., `p.PromiseState` does not work). You interact with them through `.then()`, `.catch()`, and `.finally()`.

### Example 4: Tricky -- Microtask Queue vs Callback Queue

```js
console.log("Start");

setTimeout(function () {
  console.log("setTimeout callback");  // Callback Queue (macrotask)
}, 0);

Promise.resolve("Promise resolved").then(function (val) {
  console.log(val);  // Microtask Queue
});

console.log("End");

// Output:
// "Start"
// "End"
// "Promise resolved"       <-- Microtask runs FIRST
// "setTimeout callback"    <-- Macrotask runs AFTER all microtasks
```

**Explanation:**
1. `"Start"` is logged (synchronous).
2. `setTimeout` callback is placed in the **Callback Queue** (macrotask).
3. `Promise.resolve()` creates an already-fulfilled promise. `.then()` handler is placed in the **Microtask Queue**.
4. `"End"` is logged (synchronous).
5. Call Stack is now empty. Event loop checks **Microtask Queue first** -- runs the `.then()` handler, logging `"Promise resolved"`.
6. Microtask Queue is empty. Event loop checks **Callback Queue** -- runs the `setTimeout` callback, logging `"setTimeout callback"`.

### Example 5: Tricky -- Promise Settles Only Once

```js
const p = new Promise(function (resolve, reject) {
  resolve("First");    // Promise is now FULFILLED with "First"
  resolve("Second");   // IGNORED -- already settled
  reject("Error");     // IGNORED -- already settled
  console.log("Inside executor");  // This STILL runs! resolve/reject don't stop execution
});

p.then(function (val) {
  console.log(val);
});

// Output:
// "Inside executor"     <-- executor function runs to completion
// "First"               <-- only the FIRST resolve() took effect
```

**Key insight:** `resolve()` and `reject()` do NOT return from the executor function. Code after them still executes. But only the first `resolve()` or `reject()` call has any effect on the promise's state.

### Example 6: Tricky -- Nested Microtasks

```js
Promise.resolve()
  .then(function () {
    console.log("then 1");
    return Promise.resolve("inner");
  })
  .then(function (val) {
    console.log("then 2:", val);
  });

Promise.resolve()
  .then(function () {
    console.log("then 3");
  })
  .then(function () {
    console.log("then 4");
  });

// Output:
// "then 1"
// "then 3"
// "then 4"
// "then 2: inner"
```

**Explanation:** When a `.then()` handler returns a Promise (not a plain value), the resolution of the outer promise is deferred. This causes "then 2" to be delayed. The engine needs extra microtask ticks to unwrap the returned Promise. This is a common tricky interview question.

---

## Edge Cases & Gotchas

1. **`resolve()` does not stop execution of the executor function.**
   ```js
   new Promise(function (resolve) {
     resolve("done");
     console.log("This still runs!"); // YES, this executes
   });
   ```
   If you want to stop execution after resolving, use `return resolve("done");`.

2. **Promises are eagerly evaluated.** The executor function runs immediately when the Promise is created, not when `.then()` is called.
   ```js
   const p = new Promise(function (resolve) {
     console.log("Executor runs NOW");
     resolve("value");
   });
   // Output: "Executor runs NOW" (logged immediately, even without .then())
   ```

3. **A `.then()` with no arguments is valid** -- it just passes the value through.
   ```js
   Promise.resolve(42).then().then(val => console.log(val)); // 42
   ```

4. **A promise resolved with another promise** will "unwrap" the inner promise.
   ```js
   const inner = Promise.resolve("hello");
   const outer = Promise.resolve(inner);
   outer.then(val => console.log(val)); // "hello" (not the Promise object)
   ```

5. **Unhandled Promise Rejections** will cause warnings or errors in modern environments.
   ```js
   const p = Promise.reject("error!");
   // No .catch() attached -- browser/Node logs:
   // "Unhandled promise rejection: error!"
   ```

6. **`typeof` a Promise is `"object"`**, not `"promise"`.
   ```js
   console.log(typeof Promise.resolve()); // "object"
   ```

7. **`.then()` always returns a NEW promise**, even if the handler returns nothing.
   ```js
   const p1 = Promise.resolve(1);
   const p2 = p1.then(val => val + 1);
   console.log(p1 === p2); // false -- different promise objects
   ```

---

## Interview Questions with Model Answers

### Q1: What is a Promise in JavaScript?

**Model Answer:**
A Promise is an object representing the eventual completion or failure of an asynchronous operation. It serves as a placeholder for a value that is not yet available but will be at some point in the future.

A Promise has three states:
- **pending**: initial state, the operation has not completed yet
- **fulfilled**: the operation completed successfully and produced a value
- **rejected**: the operation failed and produced an error

Once a promise transitions from pending to either fulfilled or rejected, it is considered **settled** and its state never changes again -- it is immutable.

The key advantage of Promises over callbacks is that they solve the Inversion of Control problem. Instead of passing our callback into another function (and hoping it is called correctly), we receive a Promise object back and attach our handler to it using `.then()`. This keeps control of our program flow in our hands.

---

### Q2: How are Promises different from callbacks?

**Model Answer:**
There are several key differences:

1. **Inversion of Control**: With callbacks, we pass our function into third-party code, giving up control over when and how it is called. With Promises, we get back an object and attach our handler, keeping control.

2. **Single Settlement**: A Promise can only be resolved or rejected once. Callbacks can be called multiple times (intentionally or due to bugs).

3. **Guaranteed Async**: `.then()` handlers always execute asynchronously (via the Microtask Queue), even if the promise is already settled. Callbacks can be called synchronously or asynchronously depending on implementation.

4. **Chaining**: Promises support clean chaining with `.then()`, avoiding deeply nested "callback hell."

5. **Error Propagation**: Errors automatically propagate down a promise chain to the nearest `.catch()`. With callbacks, error handling must be done manually at each level.

6. **Composition**: Promise APIs like `Promise.all()`, `Promise.race()`, etc., make it easy to compose multiple async operations. This is much harder with raw callbacks.

---

### Q3: What are the different states of a Promise? Can a promise go from fulfilled to rejected?

**Model Answer:**
A Promise has exactly three states:

1. **pending** -- the initial state. The asynchronous operation has not yet completed.
2. **fulfilled** -- the operation completed successfully. The promise now has a result value.
3. **rejected** -- the operation failed. The promise now has a reason (error).

A promise **cannot** go from fulfilled to rejected or vice versa. The transition is one-way and permanent:
- `pending` --> `fulfilled` (via `resolve()`)
- `pending` --> `rejected` (via `reject()`)

Once a promise is settled (either fulfilled or rejected), its state and result are **frozen**. Any subsequent calls to `resolve()` or `reject()` are silently ignored. This immutability is one of the guarantees Promises provide -- you can be certain that a `.then()` or `.catch()` handler will be called at most once.

---

### Q4: Is a Promise immutable? What does that mean?

**Model Answer:**
Yes, a Promise is immutable once settled. This means:

1. Once a promise is fulfilled with a value, that value cannot be changed, and the promise cannot transition to rejected.
2. Once a promise is rejected with a reason, that reason cannot be changed, and the promise cannot transition to fulfilled.
3. The `.then()` handler receives the value, but it receives it in a way that it cannot alter the original promise.

This immutability is crucial because it guarantees reliability:
- A `.then()` handler will be called exactly once (not zero times, not multiple times).
- The value/error received is the same value/error the promise was settled with.
- Multiple `.then()` handlers on the same promise all receive the same value.

```js
const p = Promise.resolve("hello");
p.then(val => console.log(val)); // "hello"
p.then(val => console.log(val)); // "hello" (same value, runs independently)
```

---

### Q5: Where do Promise callbacks (`.then()` handlers) execute -- the Callback Queue or somewhere else?

**Model Answer:**
Promise `.then()`, `.catch()`, and `.finally()` handlers execute via the **Microtask Queue** (also called the Job Queue), not the regular Callback Queue (also called the Task Queue or Macrotask Queue).

The Microtask Queue has **higher priority** than the Callback Queue. The event loop processes ALL pending microtasks before processing the next macrotask.

This means that if you have both a `setTimeout(..., 0)` and a `Promise.resolve().then(...)`, the promise handler will always execute first, because microtasks are drained before the next macrotask is picked up.

Other things that go into the Microtask Queue include `MutationObserver` callbacks and `queueMicrotask()` calls.

---

## Key Takeaways

- A **Promise** is an object representing the eventual completion or failure of an async operation.
- Promises solve the **Inversion of Control** problem by letting us attach callbacks to a returned object, instead of passing callbacks into other code.
- A Promise has two internal properties: `[[PromiseState]]` (pending/fulfilled/rejected) and `[[PromiseResult]]` (the value or error).
- A Promise is **immutable once settled** -- it can only be resolved or rejected once, and subsequent calls are ignored.
- `.then()` attaches a handler that is queued in the **Microtask Queue** (higher priority than the Callback Queue).
- The executor function passed to `new Promise()` runs **immediately and synchronously** -- only the `.then()` handlers are deferred.
- `resolve()` and `reject()` do NOT stop execution of the executor function -- use `return resolve()` if you want to stop.
- Always attach a `.catch()` to handle rejections -- unhandled rejections cause warnings/errors in modern runtimes.
- Understanding the difference between Microtask Queue and Callback Queue is essential for predicting execution order.
