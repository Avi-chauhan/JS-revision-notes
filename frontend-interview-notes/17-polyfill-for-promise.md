# 17. Polyfill for Promise (Building Promise from Scratch)

## Concept Summary

Building a **Promise** from scratch is one of the most challenging and impressive polyfill questions in frontend interviews. It tests your understanding of:

- Asynchronous programming fundamentals
- State machines (pending -> fulfilled/rejected)
- The microtask queue and event loop
- Callback queuing and deferred execution
- Method chaining patterns
- Error propagation in async flows

A Promise is an object representing the eventual completion or failure of an asynchronous operation. The Promises/A+ specification defines the precise behavior that all conformant implementations must follow.

---

## What We Need to Build

A `MyPromise` class that:

1. Accepts an **executor** function `(resolve, reject) => { ... }` in its constructor
2. Has three **states**: `PENDING`, `FULFILLED`, `REJECTED`
3. Once settled (fulfilled or rejected), **state and value are immutable** -- they can never change again
4. Has a `.then(onFulfilled, onRejected)` method that returns a **new** Promise (for chaining)
5. Has a `.catch(onRejected)` method (syntactic sugar for `.then(null, onRejected)`)
6. Has a `.finally(callback)` method
7. Handlers run **asynchronously** (via microtask queue, per Promises/A+ spec)
8. Supports **thenable** resolution (if resolve is called with a thenable, adopt its state)

---

## Core Concepts

### Promise State Machine

```
                  resolve(value)
                 +---------------+
                 |               |
                 v               |
  +----------+     +-----------+
  |          |     |           |
  | PENDING  +---->| FULFILLED |
  |          |     |           |
  +----+-----+     +-----------+
       |               value: the resolved value
       |
       |  reject(reason)
       |         +------------+
       +-------->|            |
                 |  REJECTED  |
                 |            |
                 +------------+
                      value: the rejection reason

  Rules:
  - Initial state is always PENDING
  - PENDING --> FULFILLED (via resolve) -- IRREVERSIBLE
  - PENDING --> REJECTED  (via reject)  -- IRREVERSIBLE
  - FULFILLED --> nothing (ignored)
  - REJECTED  --> nothing (ignored)
  - Once settled, value/reason is frozen
```

### Handler Queue Mechanism

```
  When .then() is called on a PENDING promise:

  myPromise.then(onFulfilled, onRejected)
      |
      v
  +--------------------------------------------------+
  | Promise is PENDING:                               |
  |   Queue the handler: { onFulfilled, onRejected,  |
  |                         resolve, reject }         |
  |                                                    |
  | Later, when resolve(value) is called:             |
  |   1. State --> FULFILLED, value stored            |
  |   2. Process ALL queued handlers                  |
  |   3. Each handler runs in a microtask             |
  +--------------------------------------------------+

  When .then() is called on an ALREADY SETTLED promise:

  myPromise.then(onFulfilled, onRejected)
      |
      v
  +--------------------------------------------------+
  | Promise is FULFILLED or REJECTED:                 |
  |   Process handler immediately (but still async!)  |
  |   Schedule via queueMicrotask()                   |
  +--------------------------------------------------+
```

### Chaining Mechanism

```
  const p2 = p1.then(onFulfilled);

  p1.then() creates a NEW MyPromise (p2).
  p2's resolve/reject are stored in the handler queue.
  When p1 settles and onFulfilled runs:
    - If onFulfilled returns a value --> p2 resolves with that value
    - If onFulfilled throws an error --> p2 rejects with that error
    - If onFulfilled returns a Promise --> p2 adopts that Promise's state

  p1 --------[settles]-------> onFulfilled(p1.value)
                                      |
                                      v
                              return result
                                      |
                                      v
                              p2.resolve(result) ---------> p2 settles

  This is WHY chaining works:
  p1.then(fn1).then(fn2).then(fn3)
  Each .then() returns a new promise, and the chain propagates values forward.
```

---

## Step-by-Step Implementation

### The Full MyPromise Class

```js
class MyPromise {
  constructor(executor) {
    // Initialize state
    this.state = "pending";
    this.value = undefined;
    this.handlers = []; // Queue of { onFulfilled, onRejected, resolve, reject }

    // ---- RESOLVE function ----
    const resolve = (value) => {
      // Rule: once settled, ignore further resolve/reject calls
      if (this.state !== "pending") return;

      // Handle thenable/promise values:
      // If resolve is called with a thenable (object/function with .then method),
      // we must "unwrap" it by calling its .then() and adopting its eventual state.
      if (
        value &&
        (typeof value === "object" || typeof value === "function") &&
        typeof value.then === "function"
      ) {
        // Delegate to the thenable's .then()
        // This recursively resolves nested promises:
        //   resolve(Promise.resolve(42)) --> eventually settles with 42
        value.then(resolve, reject);
        return;
      }

      // Settle the promise
      this.state = "fulfilled";
      this.value = value;

      // Process all queued handlers (from .then() calls made while PENDING)
      this.handlers.forEach((handler) => this._handle(handler));
      this.handlers = []; // Clear the queue
    };

    // ---- REJECT function ----
    const reject = (reason) => {
      // Rule: once settled, ignore
      if (this.state !== "pending") return;

      this.state = "rejected";
      this.value = reason;

      // Process all queued handlers
      this.handlers.forEach((handler) => this._handle(handler));
      this.handlers = []; // Clear the queue
    };

    // ---- Execute the executor ----
    // The executor runs SYNCHRONOUSLY.
    // If it throws, the promise is rejected.
    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }

  // ---- Internal handler processor ----
  _handle(handler) {
    // If still pending, queue the handler for later
    if (this.state === "pending") {
      this.handlers.push(handler);
      return;
    }

    // Pick the appropriate callback based on state
    const cb =
      this.state === "fulfilled" ? handler.onFulfilled : handler.onRejected;

    // If no callback was provided for this state, pass the value/error through
    // This enables: promise.then().then().catch(err => ...)
    // The error "falls through" then()'s that don't handle it
    if (!cb) {
      if (this.state === "fulfilled") {
        handler.resolve(this.value);
      } else {
        handler.reject(this.value);
      }
      return;
    }

    // Run the callback ASYNCHRONOUSLY (Promises/A+ requirement)
    // queueMicrotask schedules on the microtask queue, just like native Promises
    queueMicrotask(() => {
      try {
        const result = cb(this.value);
        // The callback's return value resolves the chained promise
        handler.resolve(result);
      } catch (err) {
        // If the callback throws, the chained promise is rejected
        handler.reject(err);
      }
    });
  }

  // ---- .then() method ----
  then(onFulfilled, onRejected) {
    // .then() ALWAYS returns a new promise (enables chaining)
    return new MyPromise((resolve, reject) => {
      this._handle({
        onFulfilled: typeof onFulfilled === "function" ? onFulfilled : null,
        onRejected: typeof onRejected === "function" ? onRejected : null,
        resolve, // These are the resolve/reject of the NEW promise
        reject,
      });
    });
  }

  // ---- .catch() method ----
  // Syntactic sugar: .catch(fn) is identical to .then(null, fn)
  catch(onRejected) {
    return this.then(null, onRejected);
  }

  // ---- .finally() method ----
  // Runs callback regardless of fulfillment/rejection
  // Does NOT receive the value/reason
  // Passes through the original value/reason to the next .then()
  finally(callback) {
    return this.then(
      (value) => MyPromise.resolve(callback()).then(() => value),
      (reason) =>
        MyPromise.resolve(callback()).then(() => {
          throw reason;
        })
    );
  }

  // ---- Static methods ----

  static resolve(value) {
    // If already a MyPromise, return it as-is
    if (value instanceof MyPromise) return value;
    // Otherwise, wrap in a resolved promise
    return new MyPromise((resolve) => resolve(value));
  }

  static reject(reason) {
    return new MyPromise((_, reject) => reject(reason));
  }
}
```

---

## Detailed Walkthrough of Each Part

### 1. Constructor and Executor

```js
constructor(executor) {
  this.state = "pending";
  this.value = undefined;
  this.handlers = [];
  // ...
  try {
    executor(resolve, reject);
  } catch (err) {
    reject(err);
  }
}
```

- The executor runs **immediately and synchronously** when `new MyPromise(...)` is called.
- We wrap it in `try/catch` because if the executor throws (e.g., `new MyPromise(() => { throw new Error("oops") })`), the promise should be rejected with that error.
- `this.handlers` is a queue because `.then()` might be called multiple times before the promise settles.

```js
// Example: multiple .then() on the same promise
const p = new MyPromise((resolve) => {
  setTimeout(() => resolve(42), 1000);
});

// Both handlers are queued while p is pending
p.then((v) => console.log("Handler 1:", v)); // Handler 1: 42
p.then((v) => console.log("Handler 2:", v)); // Handler 2: 42
```

### 2. The resolve Function and Thenable Handling

```js
const resolve = (value) => {
  if (this.state !== "pending") return;
  if (value && typeof value.then === "function") {
    value.then(resolve, reject);
    return;
  }
  this.state = "fulfilled";
  this.value = value;
  this.handlers.forEach((h) => this._handle(h));
};
```

The thenable check is crucial. Without it:

```js
const p = new MyPromise((resolve) => {
  // Resolving with another promise
  resolve(new MyPromise((innerResolve) => innerResolve(42)));
});

// WITHOUT thenable handling: p.value would be the MyPromise object itself
// WITH thenable handling: p.value is 42 (the inner promise is "unwrapped")

p.then((v) => console.log(v)); // 42 (correct!)
```

### 3. The _handle Method -- Heart of the Implementation

```
  _handle(handler)
       |
       v
  Is state PENDING?
  +----- YES ----> Push handler to queue, wait
  |
  NO
  |
  v
  Pick callback: onFulfilled (if FULFILLED) or onRejected (if REJECTED)
       |
       v
  Is callback null/undefined?
  +----- YES ----> Pass value through (resolve or reject the chained promise)
  |
  NO
  |
  v
  Schedule via queueMicrotask:
    try {
      result = callback(this.value)
      handler.resolve(result)    <-- resolves the CHAINED promise
    } catch {
      handler.reject(err)        <-- rejects the CHAINED promise
    }
```

This method is the engine that makes chaining work. Each handler object contains:
- `onFulfilled` / `onRejected` -- the user's callbacks from `.then()`
- `resolve` / `reject` -- the resolve/reject functions of the **next** promise in the chain

### 4. Why queueMicrotask?

The Promises/A+ specification (section 2.2.4) requires that `onFulfilled` and `onRejected` must not be called until the execution context stack contains only platform code. In practice, this means they must run asynchronously.

```js
console.log("1");

const p = new MyPromise((resolve) => {
  console.log("2"); // Executor runs synchronously
  resolve("3");
});

p.then((v) => console.log(v)); // Runs asynchronously

console.log("4");

// Output: 1, 2, 4, 3
// NOT:    1, 2, 3, 4
// The .then() handler runs AFTER the current synchronous code finishes.
```

Without `queueMicrotask`, the handler would run synchronously, which breaks the contract:

```js
// WRONG implementation (no queueMicrotask):
// cb(this.value) runs synchronously
// This can cause subtle bugs when code depends on async execution order

// CORRECT: queueMicrotask(() => cb(this.value))
// Ensures handler runs after current call stack clears
```

### 5. How .then() Chaining Works

```js
const result = new MyPromise((resolve) => resolve(1))
  .then((v) => v + 1) // returns 2 --> next promise resolves with 2
  .then((v) => v * 3) // returns 6 --> next promise resolves with 6
  .then((v) => {
    console.log(v); // 6
  });
```

Step-by-step:

```
  Step 1: new MyPromise(resolve => resolve(1))
    - Creates Promise A, immediately fulfilled with value 1

  Step 2: .then(v => v + 1)
    - Creates Promise B
    - Stores handler: { onFulfilled: v => v+1, resolve: B's resolve, reject: B's reject }
    - Promise A is already fulfilled, so _handle runs immediately (async)
    - queueMicrotask: callback(1) returns 2, B.resolve(2) is called
    - Promise B is now fulfilled with value 2

  Step 3: .then(v => v * 3)
    - Creates Promise C
    - Stores handler on Promise B
    - When B settles, callback(2) returns 6, C.resolve(6)
    - Promise C is now fulfilled with value 6

  Step 4: .then(v => console.log(v))
    - Creates Promise D
    - When C settles, callback(6) logs 6
```

### 6. Error Propagation

```js
new MyPromise((resolve) => resolve(1))
  .then((v) => {
    throw new Error("oops");
  })
  .then((v) => {
    console.log("This never runs");
  })
  .catch((err) => {
    console.log("Caught:", err.message); // "Caught: oops"
  });
```

```
  Promise A: fulfilled(1)
       |
       v
  .then(v => { throw Error("oops") })
       |
       v
  Promise B: REJECTED("oops")   <-- error caught in _handle's try/catch
       |
       v
  .then(v => console.log("skip"))
       |
  No onRejected handler (cb is null), so error passes through:
       handler.reject(this.value)
       |
       v
  Promise C: REJECTED("oops")
       |
       v
  .catch(err => console.log(err))   <-- .catch is .then(null, onRejected)
       |
  onRejected IS provided, so it runs:
       console.log("Caught: oops")
       |
       v
  Promise D: FULFILLED(undefined)   <-- catch handler returned normally
```

---

## Test Cases

### Test 1: Basic Resolve

```js
const p = new MyPromise((resolve) => {
  resolve(42);
});

p.then((value) => {
  console.log(value); // 42
});
```

### Test 2: Basic Reject

```js
const p = new MyPromise((_, reject) => {
  reject("Something went wrong");
});

p.catch((reason) => {
  console.log(reason); // "Something went wrong"
});
```

### Test 3: Async Executor

```js
const p = new MyPromise((resolve) => {
  setTimeout(() => resolve("delayed"), 1000);
});

p.then((value) => {
  console.log(value); // "delayed" (after 1 second)
});
```

### Test 4: Chaining

```js
new MyPromise((resolve) => resolve(10))
  .then((v) => {
    console.log(v); // 10
    return v * 2;
  })
  .then((v) => {
    console.log(v); // 20
    return v + 5;
  })
  .then((v) => {
    console.log(v); // 25
  });
```

### Test 5: Error Propagation Through Chain

```js
new MyPromise((resolve) => resolve("start"))
  .then((v) => {
    throw new Error("broken");
  })
  .then(() => {
    console.log("This is skipped");
  })
  .then(() => {
    console.log("This is also skipped");
  })
  .catch((err) => {
    console.log("Caught:", err.message); // "Caught: broken"
    return "recovered";
  })
  .then((v) => {
    console.log(v); // "recovered" -- chain continues after catch!
  });
```

### Test 6: Resolving with a Promise (Thenable)

```js
const inner = new MyPromise((resolve) =>
  setTimeout(() => resolve("inner value"), 500)
);

const outer = new MyPromise((resolve) => {
  resolve(inner); // Resolving with another promise
});

outer.then((v) => {
  console.log(v); // "inner value" (not the promise object!)
});
```

### Test 7: Executor Throws

```js
const p = new MyPromise(() => {
  throw new Error("executor exploded");
});

p.catch((err) => {
  console.log(err.message); // "executor exploded"
});
```

### Test 8: Resolve Called Multiple Times (Ignored)

```js
const p = new MyPromise((resolve, reject) => {
  resolve("first");  // This settles the promise
  resolve("second"); // Ignored
  reject("error");   // Ignored
});

p.then((v) => console.log(v)); // "first"
```

### Test 9: .finally()

```js
new MyPromise((resolve) => resolve(42))
  .finally(() => {
    console.log("cleanup"); // Runs regardless
    // Return value is ignored (unlike .then)
    return 999;
  })
  .then((v) => {
    console.log(v); // 42 -- original value passes through!
  });

new MyPromise((_, reject) => reject("error"))
  .finally(() => {
    console.log("cleanup for error"); // Runs regardless
  })
  .catch((err) => {
    console.log(err); // "error" -- original reason passes through!
  });
```

---

## Simplified Interview Version (15-Minute Implementation)

In a real interview, you usually have 15-20 minutes. Here is a streamlined version that covers the most important behavior without every edge case:

```js
class SimplePromise {
  constructor(executor) {
    this.state = "pending";
    this.value = undefined;
    this.callbacks = [];

    const resolve = (value) => {
      if (this.state !== "pending") return;
      this.state = "fulfilled";
      this.value = value;
      this.callbacks.forEach((cb) => cb());
    };

    const reject = (reason) => {
      if (this.state !== "pending") return;
      this.state = "rejected";
      this.value = reason;
      this.callbacks.forEach((cb) => cb());
    };

    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }

  then(onFulfilled, onRejected) {
    return new SimplePromise((resolve, reject) => {
      const handle = () => {
        const cb = this.state === "fulfilled" ? onFulfilled : onRejected;

        // No handler: pass through
        if (typeof cb !== "function") {
          if (this.state === "fulfilled") resolve(this.value);
          else reject(this.value);
          return;
        }

        try {
          const result = cb(this.value);
          resolve(result);
        } catch (err) {
          reject(err);
        }
      };

      if (this.state === "pending") {
        this.callbacks.push(handle);
      } else {
        // Use setTimeout for simplicity (queueMicrotask is more accurate)
        setTimeout(handle, 0);
      }
    });
  }

  catch(onRejected) {
    return this.then(null, onRejected);
  }
}
```

### What This Simplified Version Covers

| Feature | Included? |
|---------|-----------|
| Three states (pending/fulfilled/rejected) | Yes |
| Immutable once settled | Yes |
| .then() returns new promise | Yes |
| Chaining | Yes |
| Error propagation | Yes |
| .catch() | Yes |
| Executor try/catch | Yes |

### What It Omits (Mention Verbally in Interview)

| Feature | Omitted? | Explain? |
|---------|----------|----------|
| Thenable resolution | Yes | "If resolve receives a thenable, we should unwrap it by calling its .then()" |
| queueMicrotask | Yes (uses setTimeout) | "Native promises use the microtask queue, not the macrotask queue" |
| .finally() | Yes | "It's sugar that runs a callback regardless and passes the value through" |
| Static methods | Yes | "Promise.resolve/reject wrap values in settled promises" |

---

## How .then() Chaining Works Internally -- Deep Dive

This is a common follow-up question. Let's trace through the internal mechanics:

```js
MyPromise.resolve(1)
  .then((x) => x + 1)
  .then((x) => x + 1)
  .then((x) => console.log(x));
// Output: 3
```

```
  Execution trace:

  1. MyPromise.resolve(1)
     --> Creates PA, state=fulfilled, value=1

  2. PA.then(x => x + 1)
     --> Creates PB (new MyPromise)
     --> Calls PA._handle({ onFulfilled: x=>x+1, resolve: PB.resolve, reject: PB.reject })
     --> PA is already fulfilled, so schedules microtask:
         queueMicrotask(() => {
           result = (x => x+1)(1)  // result = 2
           PB.resolve(2)
         })
     --> Returns PB

  3. PB.then(x => x + 1)
     --> Creates PC (new MyPromise)
     --> Calls PB._handle({ onFulfilled: x=>x+1, resolve: PC.resolve, reject: PC.reject })
     --> PB is still PENDING (microtask hasn't run yet!)
     --> Handler is QUEUED in PB.handlers
     --> Returns PC

  4. PC.then(x => console.log(x))
     --> Creates PD (new MyPromise)
     --> Calls PC._handle({ onFulfilled: x=>console.log(x), resolve: PD.resolve, ... })
     --> PC is still PENDING
     --> Handler is QUEUED in PC.handlers
     --> Returns PD

  -- Synchronous code ends, microtask queue runs --

  Microtask 1 (from step 2):
     result = (x => x+1)(1)  --> 2
     PB.resolve(2)
       PB.state = "fulfilled", PB.value = 2
       Process PB's queued handlers:
         _handle({ onFulfilled: x=>x+1, resolve: PC.resolve })
         Schedules ANOTHER microtask

  Microtask 2:
     result = (x => x+1)(2)  --> 3
     PC.resolve(3)
       PC.state = "fulfilled", PC.value = 3
       Process PC's queued handlers:
         _handle({ onFulfilled: x=>console.log(x), resolve: PD.resolve })
         Schedules ANOTHER microtask

  Microtask 3:
     (x => console.log(x))(3)
     --> Console: 3
     PD.resolve(undefined)
```

---

## Edge Cases & Gotchas

### 1. Resolve With the Promise Itself (Circular Reference)

```js
const p = new Promise((resolve) => {
  resolve(p); // Resolving with itself!
});
// Native: TypeError: Chaining cycle detected for promise

// Our polyfill doesn't handle this -- production polyfills should:
// if (value === this) {
//   reject(new TypeError("Chaining cycle detected"));
//   return;
// }
```

### 2. .then() Without Arguments

```js
MyPromise.resolve(42).then().then().then((v) => console.log(v));
// 42 -- the value passes through empty .then() calls
// This works because _handle checks if cb is null and does handler.resolve(this.value)
```

### 3. Returning a Promise from .then()

```js
MyPromise.resolve(1)
  .then((v) => {
    return new MyPromise((resolve) => {
      setTimeout(() => resolve(v * 10), 1000);
    });
  })
  .then((v) => {
    console.log(v); // 10 (after 1 second)
    // The inner promise is "unwrapped" -- you get the VALUE, not the Promise object
  });
```

### 4. Throwing in .catch() Re-Rejects

```js
MyPromise.reject("fail")
  .catch((err) => {
    throw new Error("catch also failed");
  })
  .catch((err) => {
    console.log(err.message); // "catch also failed"
  });
```

### 5. .finally() Does Not Receive a Value

```js
MyPromise.resolve(42).finally((value) => {
  console.log(value); // undefined -- finally callback gets NO arguments!
});
```

---

## Interview Questions with Model Answers

### Q1: "Implement a Promise from scratch."

**Model Answer:**

"I'll implement a class with three states: pending, fulfilled, and rejected. The key insight is that `.then()` returns a new promise, and handlers are queued when the promise is still pending."

Write the simplified version first, then mention you can add thenable resolution and queueMicrotask for full compliance.

---

### Q2: "How does .then() chaining work internally?"

**Model Answer:**

"Each call to `.then()` creates a brand new Promise. The resolve and reject functions of this new promise are stored alongside the user's callbacks in the handler queue. When the previous promise settles, the user's callback runs, and its return value is passed to the new promise's resolve function. This creates a cascade: settling promise A triggers the handler, which resolves promise B, which triggers the next handler, which resolves promise C, and so on.

If a callback throws an error, the new promise's reject function is called instead, which is how errors propagate down the chain until a `.catch()` (which is just `.then(null, errorHandler)`) handles them.

If `.then()` is called without a handler for the current state (e.g., `.then(null)` on a fulfilled promise), the value is passed through directly to the next promise."

---

### Q3: "Why do Promise handlers run asynchronously?"

**Model Answer:**

"The Promises/A+ specification requires that `onFulfilled` and `onRejected` handlers must not be called until the call stack is empty of application code. This is specified in section 2.2.4.

The reason is **predictability**. Consider this code:

```js
let x = 0;
promise.then(() => { x = 1; });
console.log(x);
```

If handlers ran synchronously and the promise was already resolved, `x` would be `1`. But if the promise was pending, `x` would be `0`. The behavior would depend on timing, making code unpredictable.

By always running handlers asynchronously, `console.log(x)` always prints `0`, regardless of whether the promise is already settled or not. This consistency is crucial for writing reliable async code.

Native promises use the **microtask queue** (not the macrotask queue), which means they run before `setTimeout` callbacks but after the current synchronous code."

---

### Q4: "What is the difference between microtasks and macrotasks in the context of Promises?"

**Model Answer:**

"Both are queues of callbacks waiting to execute, but they have different priorities:

- **Microtasks** (Promise callbacks, `queueMicrotask()`, `MutationObserver`): Run after the current script/task finishes but BEFORE the event loop picks the next macrotask. The entire microtask queue is drained before any macrotask runs.

- **Macrotasks** (`setTimeout`, `setInterval`, `setImmediate`, I/O callbacks): Run one per event loop iteration.

```js
setTimeout(() => console.log('timeout'), 0);    // macrotask
Promise.resolve().then(() => console.log('promise')); // microtask
console.log('sync');

// Output: sync, promise, timeout
// The microtask (promise) runs before the macrotask (timeout)
```

In our polyfill, using `queueMicrotask()` matches native Promise behavior. Using `setTimeout` (as in the simplified version) works functionally but places handlers in the macrotask queue, which changes timing relative to other microtasks."

---

### Q5: "How does error handling work in a Promise chain?"

**Model Answer:**

"Error handling in Promise chains follows a 'bubble up' pattern, similar to synchronous try/catch:

1. If a `.then()` callback **throws**, the returned promise is rejected with that error.
2. The error **skips** any subsequent `.then()` calls that don't have a rejection handler.
3. The error is caught by the first `.catch()` (or `.then(null, handler)`) in the chain.
4. After `.catch()` handles the error, the chain **continues normally** with the value returned from `.catch()`.
5. If `.catch()` itself throws, the error continues down the chain.

This works in our polyfill because `_handle` wraps the callback execution in a try/catch. If the callback throws, we call `handler.reject(err)`, which rejects the next promise in the chain. If a `.then()` doesn't have an `onRejected` callback (`cb` is null), we call `handler.reject(this.value)`, passing the error through to the next promise."

---

## Key Takeaways

- A Promise is a **state machine** with three states: pending, fulfilled, rejected. Once settled, it is immutable.
- The **executor** function runs synchronously. If it throws, the promise is rejected.
- `.then()` always returns a **new** promise, enabling chaining. The resolve/reject of this new promise are stored in the handler queue.
- Handlers are stored in a **queue** because `.then()` may be called multiple times on the same promise, and can be called while the promise is still pending.
- The `_handle` method is the **heart** of the implementation: it decides whether to queue or execute, picks the right callback, handles missing callbacks (pass-through), and resolves/rejects the chained promise.
- Handlers must run **asynchronously** (via `queueMicrotask`) to guarantee predictable execution order.
- **Thenable resolution**: if `resolve()` is called with a thenable (an object with a `.then()` method), the promise adopts the thenable's eventual state.
- `.catch(fn)` is syntactic sugar for `.then(null, fn)`.
- `.finally(fn)` runs regardless of outcome, does not receive the value/reason, and passes the original value/reason through.
- In the **simplified interview version**, focus on: three states, immutability, `.then()` returns new promise, handler queuing, error propagation, and `.catch()`.
- Mention `queueMicrotask` vs. `setTimeout` difference verbally even if you use `setTimeout` in the interview for simplicity.
- The most common follow-up question is "How does chaining work?" -- be ready to trace through the mechanics step by step.
