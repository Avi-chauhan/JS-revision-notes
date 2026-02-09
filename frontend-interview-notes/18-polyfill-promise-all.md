# 18. Polyfill for Promise.all, Promise.allSettled, Promise.race, and Promise.any

## Concept Summary

The four **Promise combinator** static methods -- `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any` -- are essential tools for managing multiple concurrent asynchronous operations. Writing polyfills for them is a very common interview question, especially `Promise.all`.

Each combinator takes an **iterable** of promises (or values) and returns a single promise. The key differences lie in how they handle fulfillment and rejection:

| Method | Resolves when... | Rejects when... | Use case |
|--------|------------------|-----------------|----------|
| `Promise.all` | ALL fulfill | ANY rejects (fail-fast) | "I need everything to succeed" |
| `Promise.allSettled` | ALL settle (fulfill or reject) | NEVER rejects | "I want results regardless of success/failure" |
| `Promise.race` | FIRST settles (fulfill or reject) | FIRST settles (fulfill or reject) | "Give me the fastest result" |
| `Promise.any` | FIRST fulfills | ALL reject | "Give me the first success" |

---

## Core Concepts

### How the Four Combinators Compare

```
  Promise.all([p1, p2, p3])
  +-----+-----+-----+
  | p1  | p2  | p3  |       ALL must FULFILL
  |  v  |  v  |  v  |       Result: [v1, v2, v3] (in order)
  +-----+-----+-----+       If ANY rejects --> whole thing rejects immediately
        |
        v
  resolve([v1, v2, v3])


  Promise.allSettled([p1, p2, p3])
  +-----+-----+-----+
  | p1  | p2  | p3  |       WAIT for ALL to settle (fulfill OR reject)
  |  v  |  x  |  v  |       Result: [{status, value}, {status, reason}, ...]
  +-----+-----+-----+       NEVER rejects
        |
        v
  resolve([{status:"fulfilled", value:v1},
           {status:"rejected", reason:r2},
           {status:"fulfilled", value:v3}])


  Promise.race([p1, p2, p3])
  +-----+-----+-----+
  | p1  | p2  | p3  |       FIRST to settle (fulfill OR reject) WINS
  |     |  v  |     |       Others are ignored (but still run)
  +-----+-----+-----+
        |
        v
  resolve(v2) or reject(r2)   <-- depends on what p2 did


  Promise.any([p1, p2, p3])
  +-----+-----+-----+
  | p1  | p2  | p3  |       FIRST to FULFILL wins
  |  x  |  v  |  x  |       Rejections are collected
  +-----+-----+-----+       Only rejects if ALL reject (AggregateError)
        |
        v
  resolve(v2)
```

---

## Promise.all Polyfill

### Full Implementation

```js
Promise.myAll = function (promises) {
  return new Promise((resolve, reject) => {
    // Convert iterable to array (handles Sets, generators, etc.)
    const promiseArray = Array.from(promises);

    // Edge case: empty iterable resolves immediately with []
    if (promiseArray.length === 0) {
      resolve([]);
      return;
    }

    const results = [];
    let completed = 0;

    promiseArray.forEach((promise, index) => {
      // IMPORTANT: Wrap in Promise.resolve() to handle non-promise values
      // Promise.resolve(42) --> creates a fulfilled promise with value 42
      // Promise.resolve(somePromise) --> returns somePromise as-is
      Promise.resolve(promise).then(
        (value) => {
          // CRITICAL: Store by INDEX, not push!
          // Promises resolve in unpredictable order, but we need
          // results in the SAME order as the input.
          results[index] = value;

          // Increment counter
          completed++;

          // Check if ALL promises are done
          if (completed === promiseArray.length) {
            resolve(results);
          }
        },
        (reason) => {
          // FAIL-FAST: First rejection causes the entire Promise.all to reject
          // Remaining promises still run (we can't cancel them),
          // but their results are ignored
          reject(reason);
        }
      );
    });
  });
};
```

### Line-by-Line Explanation

| Line | Purpose |
|------|---------|
| `Array.from(promises)` | The spec says Promise.all accepts any iterable, not just arrays. `Array.from` handles `Set`, generators, `arguments`, etc. |
| `promiseArray.length === 0` | Empty input resolves immediately with `[]`. This is per spec. |
| `const results = []` | Pre-declare the results array. Will be filled in by index. |
| `let completed = 0` | Counter for resolved promises. We cannot use `results.length` because index assignment can create sparse arrays. |
| `Promise.resolve(promise)` | Handles mixed input: `Promise.all([1, fetch(...), "hello"])`. Non-promise values are wrapped in resolved promises. |
| `results[index] = value` | **Not `results.push(value)`!** Promises resolve in unpredictable order. If p2 resolves before p1, `push` would put p2's value first. Index assignment guarantees order matches input. |
| `completed++` | Increment only on fulfillment. |
| `completed === promiseArray.length` | All done. Resolve with the complete results array. |
| `reject(reason)` | Any single rejection immediately rejects the whole Promise.all. |

### Why `results[index]` Instead of `results.push()`

This is the most common mistake in interviews. Here is why it matters:

```js
// Imagine three promises that resolve at different times:
const p1 = new Promise((r) => setTimeout(() => r("first"), 300));
const p2 = new Promise((r) => setTimeout(() => r("second"), 100));
const p3 = new Promise((r) => setTimeout(() => r("third"), 200));

// Resolution ORDER:         p2 (100ms), p3 (200ms), p1 (300ms)
// Expected output ORDER:    ["first", "second", "third"]  (matches INPUT order)

// With push:
//   p2 resolves first  --> results = ["second"]
//   p3 resolves second --> results = ["second", "third"]
//   p1 resolves third  --> results = ["second", "third", "first"]
//   WRONG! Order matches resolution time, not input order.

// With index assignment:
//   p2 resolves first  --> results[1] = "second" --> results = [empty, "second"]
//   p3 resolves second --> results[2] = "third"  --> results = [empty, "second", "third"]
//   p1 resolves third  --> results[0] = "first"  --> results = ["first", "second", "third"]
//   CORRECT! Order matches input.
```

### Why `completed` Counter Instead of `results.length`

```js
// After p2 resolves (index 1):
// results = [empty, "second"]
// results.length === 2  <-- WRONG! Only 1 promise has resolved.
//
// This is because assigning to index 1 creates a sparse array of length 2.
// Using results.length would prematurely trigger resolve().
//
// The `completed` counter accurately tracks how many promises have resolved.
```

### Why `Promise.resolve(promise)` for Non-Promise Values

```js
// Promise.all can accept non-promise values:
Promise.all([1, 2, Promise.resolve(3)]).then(console.log);
// [1, 2, 3]

// Without Promise.resolve(promise):
//   value 1 has no .then() method --> crash!
//
// With Promise.resolve(1):
//   Creates a promise that immediately resolves with 1
//   .then() works fine
```

### Test Cases for Promise.all

```js
// Test 1: All fulfill
Promise.myAll([
  Promise.resolve(1),
  Promise.resolve(2),
  Promise.resolve(3),
]).then((results) => {
  console.log(results); // [1, 2, 3]
});

// Test 2: Mixed values (non-promises included)
Promise.myAll([1, "hello", Promise.resolve(true)]).then((results) => {
  console.log(results); // [1, "hello", true]
});

// Test 3: One rejection causes fail-fast
Promise.myAll([
  Promise.resolve(1),
  Promise.reject("ERROR"),
  Promise.resolve(3), // This still runs but result is ignored
]).catch((reason) => {
  console.log(reason); // "ERROR"
});

// Test 4: Order is maintained regardless of resolution time
Promise.myAll([
  new Promise((r) => setTimeout(() => r("slow"), 300)),
  new Promise((r) => setTimeout(() => r("fast"), 100)),
  new Promise((r) => setTimeout(() => r("medium"), 200)),
]).then((results) => {
  console.log(results); // ["slow", "fast", "medium"] -- input order!
});

// Test 5: Empty iterable
Promise.myAll([]).then((results) => {
  console.log(results); // []
});

// Test 6: With async/await
async function example() {
  const [user, posts, comments] = await Promise.myAll([
    fetchUser(1),
    fetchPosts(1),
    fetchComments(1),
  ]);
  console.log(user, posts, comments);
}

// Test 7: First rejection wins (if multiple reject)
Promise.myAll([
  new Promise((_, rej) => setTimeout(() => rej("Error A"), 200)),
  new Promise((_, rej) => setTimeout(() => rej("Error B"), 100)),
  Promise.resolve("ok"),
]).catch((reason) => {
  console.log(reason); // "Error B" -- first to reject (100ms < 200ms)
});
```

---

## Promise.allSettled Polyfill

### Full Implementation

```js
Promise.myAllSettled = function (promises) {
  return new Promise((resolve) => {
    // NOTE: The outer promise NEVER rejects -- allSettled always resolves
    const promiseArray = Array.from(promises);

    // Edge case: empty iterable
    if (promiseArray.length === 0) {
      resolve([]);
      return;
    }

    const results = [];
    let completed = 0;

    promiseArray.forEach((promise, index) => {
      Promise.resolve(promise).then(
        (value) => {
          // Fulfilled: store status object
          results[index] = { status: "fulfilled", value };
          completed++;
          if (completed === promiseArray.length) resolve(results);
        },
        (reason) => {
          // Rejected: store status object (NOT reject the outer promise!)
          results[index] = { status: "rejected", reason };
          completed++;
          if (completed === promiseArray.length) resolve(results);
        }
      );
    });
  });
};
```

### Key Difference from Promise.all

```
  Promise.all:
    onFulfilled: increment counter, store value
    onRejected:  REJECT immediately (fail-fast)

  Promise.allSettled:
    onFulfilled: increment counter, store { status: "fulfilled", value }
    onRejected:  increment counter, store { status: "rejected", reason }
                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                 Both cases increment the counter! No fail-fast.
                 The outer promise ALWAYS resolves.
```

### The Result Object Shape

```js
// Fulfilled result:
{ status: "fulfilled", value: <resolved value> }

// Rejected result:
{ status: "rejected", reason: <rejection reason> }

// Note the property name difference:
//   fulfilled --> "value"
//   rejected  --> "reason"   (NOT "value"!)
```

### Test Cases for Promise.allSettled

```js
// Test 1: Mix of fulfilled and rejected
Promise.myAllSettled([
  Promise.resolve(1),
  Promise.reject("oops"),
  Promise.resolve(3),
]).then((results) => {
  console.log(results);
  // [
  //   { status: "fulfilled", value: 1 },
  //   { status: "rejected", reason: "oops" },
  //   { status: "fulfilled", value: 3 },
  // ]
});

// Test 2: All rejected -- still resolves!
Promise.myAllSettled([
  Promise.reject("a"),
  Promise.reject("b"),
]).then((results) => {
  console.log(results);
  // [
  //   { status: "rejected", reason: "a" },
  //   { status: "rejected", reason: "b" },
  // ]
});

// Test 3: Empty input
Promise.myAllSettled([]).then((results) => {
  console.log(results); // []
});

// Test 4: Practical use case -- fire multiple API calls, handle each individually
async function fetchAllUsers(ids) {
  const results = await Promise.myAllSettled(
    ids.map((id) => fetch(`/api/users/${id}`))
  );

  const successful = results
    .filter((r) => r.status === "fulfilled")
    .map((r) => r.value);

  const failed = results
    .filter((r) => r.status === "rejected")
    .map((r) => r.reason);

  console.log(`${successful.length} succeeded, ${failed.length} failed`);
}
```

### Implementing allSettled Using Promise.all (Alternative)

An elegant alternative implementation shows deep understanding:

```js
Promise.myAllSettled2 = function (promises) {
  const wrappedPromises = Array.from(promises).map((p) =>
    Promise.resolve(p).then(
      (value) => ({ status: "fulfilled", value }),
      (reason) => ({ status: "rejected", reason })
    )
  );
  // Every wrapped promise always FULFILLS (rejection is caught above)
  // So Promise.all never rejects here
  return Promise.all(wrappedPromises);
};
```

This works because each promise is individually caught -- the `.then(onFulfilled, onRejected)` always returns a fulfilled status object, so `Promise.all` never encounters a rejection.

---

## Promise.race Polyfill

### Full Implementation

```js
Promise.myRace = function (promises) {
  return new Promise((resolve, reject) => {
    const promiseArray = Array.from(promises);

    // NOTE: If empty, the returned promise remains PENDING forever
    // (consistent with native Promise.race behavior)

    promiseArray.forEach((promise) => {
      // First promise to settle (fulfill OR reject) wins
      // Subsequent calls to resolve/reject are ignored
      // (because once a promise settles, state is immutable)
      Promise.resolve(promise).then(resolve, reject);
    });
  });
};
```

### Why This Works (It Looks Too Simple!)

The elegance comes from the fact that `resolve` and `reject` are the **same functions** for every promise in the loop. The first promise to settle calls `resolve(value)` or `reject(reason)`. Once the outer promise settles, all subsequent calls to `resolve` or `reject` are silently ignored (because a promise can only settle once).

```
  Promise.myRace([p1, p2, p3])

  p1.then(resolve, reject)    <-- same resolve/reject for all
  p2.then(resolve, reject)    <-- same resolve/reject for all
  p3.then(resolve, reject)    <-- same resolve/reject for all

  If p2 settles first:
    resolve(p2Value) or reject(p2Reason)
    --> Outer promise settles

  When p1 settles later:
    resolve(p1Value) --> IGNORED (outer promise already settled)

  When p3 settles later:
    resolve(p3Value) --> IGNORED
```

### Test Cases for Promise.race

```js
// Test 1: Fastest fulfillment wins
Promise.myRace([
  new Promise((r) => setTimeout(() => r("slow"), 300)),
  new Promise((r) => setTimeout(() => r("fast"), 100)),
  new Promise((r) => setTimeout(() => r("medium"), 200)),
]).then((winner) => {
  console.log(winner); // "fast"
});

// Test 2: Fastest rejection wins (race doesn't care about fulfill vs reject)
Promise.myRace([
  new Promise((r) => setTimeout(() => r("slow resolve"), 300)),
  new Promise((_, rej) => setTimeout(() => rej("fast reject"), 100)),
]).catch((reason) => {
  console.log(reason); // "fast reject"
});

// Test 3: Non-promise value settles immediately
Promise.myRace([
  42, // This resolves immediately (before any setTimeout)
  new Promise((r) => setTimeout(() => r("delayed"), 100)),
]).then((winner) => {
  console.log(winner); // 42
});

// Test 4: Timeout pattern (common use case)
function withTimeout(promise, ms) {
  const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error(`Timeout after ${ms}ms`)), ms)
  );
  return Promise.myRace([promise, timeout]);
}

withTimeout(fetch("/api/data"), 5000)
  .then((response) => console.log("Got data"))
  .catch((err) => console.log(err.message)); // "Timeout after 5000ms"

// Test 5: Empty iterable -- promise stays pending forever
const raceEmpty = Promise.myRace([]);
// raceEmpty is perpetually pending
// This matches native behavior!
```

### Edge Case: Empty Iterable

```js
// Native Promise.race([]) returns a forever-pending promise
// This is intentional per spec -- there's nothing to race against!
const p = Promise.race([]);
// p.state is "pending" and will never settle

// This can cause memory leaks if you're not careful:
// await Promise.race([]) // Hangs forever!
```

---

## Promise.any Polyfill

### Full Implementation

```js
Promise.myAny = function (promises) {
  return new Promise((resolve, reject) => {
    const promiseArray = Array.from(promises);

    // Edge case: empty iterable rejects with AggregateError
    if (promiseArray.length === 0) {
      reject(new AggregateError([], "All promises were rejected"));
      return;
    }

    const errors = [];
    let rejectedCount = 0;

    promiseArray.forEach((promise, index) => {
      Promise.resolve(promise).then(
        // First fulfillment wins! (opposite of Promise.all's fail-fast)
        resolve,
        (reason) => {
          // Store rejection reason at correct index (maintain order)
          errors[index] = reason;
          rejectedCount++;

          // Only reject if ALL promises have rejected
          if (rejectedCount === promiseArray.length) {
            reject(
              new AggregateError(errors, "All promises were rejected")
            );
          }
        }
      );
    });
  });
};
```

### Promise.any vs. Promise.all -- Mirror Images

```
  Promise.all:
    Resolves when ALL fulfill
    Rejects on FIRST rejection (fail-fast)
    --> Optimistic about rejections being rare, pessimistic about needing all results

  Promise.any:
    Resolves on FIRST fulfillment (succeed-fast)
    Rejects when ALL reject
    --> Optimistic about at least one succeeding
```

```
  Promise.all     = AND logic  (ALL must succeed)
  Promise.any     = OR  logic  (ANY must succeed)
  Promise.race    = FIRST logic (first to settle, regardless of outcome)
  Promise.allSettled = WAIT logic (wait for everything, no matter what)
```

### AggregateError

`AggregateError` is a special error type introduced in ES2021 alongside `Promise.any`. It wraps multiple errors into a single error object.

```js
// AggregateError structure:
const aggErr = new AggregateError(
  [new Error("err1"), new Error("err2"), new Error("err3")],
  "All promises were rejected"
);

console.log(aggErr.message); // "All promises were rejected"
console.log(aggErr.errors);  // [Error: err1, Error: err2, Error: err3]
console.log(aggErr.errors.length); // 3

// It extends Error:
console.log(aggErr instanceof Error);          // true
console.log(aggErr instanceof AggregateError); // true
```

### Test Cases for Promise.any

```js
// Test 1: First fulfillment wins
Promise.myAny([
  Promise.reject("fail 1"),
  Promise.resolve("success!"),
  Promise.reject("fail 2"),
]).then((value) => {
  console.log(value); // "success!"
});

// Test 2: All reject --> AggregateError
Promise.myAny([
  Promise.reject("err1"),
  Promise.reject("err2"),
  Promise.reject("err3"),
]).catch((err) => {
  console.log(err instanceof AggregateError); // true
  console.log(err.message); // "All promises were rejected"
  console.log(err.errors);  // ["err1", "err2", "err3"]
});

// Test 3: Fastest fulfillment wins (rejections ignored)
Promise.myAny([
  new Promise((_, rej) => setTimeout(() => rej("fast reject"), 100)),
  new Promise((res) => setTimeout(() => res("slow resolve"), 300)),
  new Promise((_, rej) => setTimeout(() => rej("medium reject"), 200)),
]).then((value) => {
  console.log(value); // "slow resolve" -- the ONLY fulfillment
});

// Test 4: First of multiple fulfillments wins
Promise.myAny([
  new Promise((res) => setTimeout(() => res("200ms"), 200)),
  new Promise((res) => setTimeout(() => res("100ms"), 100)),
  new Promise((res) => setTimeout(() => res("300ms"), 300)),
]).then((value) => {
  console.log(value); // "100ms" -- first to fulfill
});

// Test 5: Empty iterable
Promise.myAny([]).catch((err) => {
  console.log(err instanceof AggregateError); // true
  console.log(err.errors); // []
});

// Test 6: Practical use case -- try multiple CDNs
async function loadScript(url) {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`Failed: ${url}`);
  return response.text();
}

Promise.myAny([
  loadScript("https://cdn1.example.com/lib.js"),
  loadScript("https://cdn2.example.com/lib.js"),
  loadScript("https://cdn3.example.com/lib.js"),
])
  .then((script) => eval(script))
  .catch((err) => console.log("All CDNs failed:", err.errors));
```

---

## Side-by-Side Comparison

### Behavior Summary

```
  +---------------------+----------------------------+----------------------------+
  | Method              | Resolves with...           | Rejects with...            |
  +---------------------+----------------------------+----------------------------+
  | Promise.all         | Array of ALL values        | FIRST rejection reason     |
  |                     | (in input order)           | (fail-fast)                |
  +---------------------+----------------------------+----------------------------+
  | Promise.allSettled  | Array of status objects     | NEVER rejects              |
  |                     | (in input order)           |                            |
  +---------------------+----------------------------+----------------------------+
  | Promise.race        | Value of FIRST settled     | Reason of FIRST settled    |
  |                     | promise (if it fulfilled)  | promise (if it rejected)   |
  +---------------------+----------------------------+----------------------------+
  | Promise.any         | Value of FIRST fulfilled   | AggregateError (when       |
  |                     | promise                    | ALL reject)                |
  +---------------------+----------------------------+----------------------------+
```

### Empty Iterable Behavior

```
  +---------------------+----------------------------+
  | Method              | Behavior with []           |
  +---------------------+----------------------------+
  | Promise.all([])     | Resolves with []           |
  | Promise.allSettled  | Resolves with []           |
  | Promise.race([])    | Stays PENDING forever      |
  | Promise.any([])     | Rejects (AggregateError)   |
  +---------------------+----------------------------+
```

### Pattern Comparison in Code

```js
const promises = [
  Promise.resolve(1),
  Promise.reject("error"),
  Promise.resolve(3),
];

// Promise.all
Promise.myAll(promises).catch((e) => console.log("all:", e));
// all: error   (fail-fast, rejects with first rejection)

// Promise.allSettled
Promise.myAllSettled(promises).then((r) => console.log("allSettled:", r));
// allSettled: [
//   { status: "fulfilled", value: 1 },
//   { status: "rejected", reason: "error" },
//   { status: "fulfilled", value: 3 }
// ]

// Promise.race
Promise.myRace(promises).then(
  (v) => console.log("race resolved:", v),
  (e) => console.log("race rejected:", e)
);
// race resolved: 1   (first to settle was Promise.resolve(1))

// Promise.any
Promise.myAny(promises).then((v) => console.log("any:", v));
// any: 1   (first fulfillment wins)
```

---

## Edge Cases & Gotchas

### 1. Non-Promise Values in the Iterable

```js
// All combinators handle non-promise values via Promise.resolve()
Promise.myAll([1, 2, 3]).then(console.log); // [1, 2, 3]
Promise.myRace([1, 2, 3]).then(console.log); // 1 (first value resolves first)
Promise.myAny([1, 2, 3]).then(console.log);  // 1 (first fulfillment)
```

### 2. Promise.all -- Already Rejected Promise in the Mix

```js
const alreadyRejected = Promise.reject("already failed");

Promise.myAll([
  alreadyRejected,
  new Promise((r) => setTimeout(() => r("I resolve later"), 1000)),
]).catch((reason) => {
  console.log(reason); // "already failed" -- immediately
  // The setTimeout promise still runs, but its result is wasted
});
```

### 3. Multiple Rejections in Promise.all

```js
// Only the FIRST rejection is reported
Promise.myAll([
  new Promise((_, rej) => setTimeout(() => rej("A"), 100)),
  new Promise((_, rej) => setTimeout(() => rej("B"), 200)),
  new Promise((_, rej) => setTimeout(() => rej("C"), 300)),
]).catch((reason) => {
  console.log(reason); // "A" -- first to reject
  // "B" and "C" rejections are silently ignored
});
```

### 4. Passing a Non-Iterable to Combinators

```js
// Native behavior: TypeError
try {
  Promise.all(123); // TypeError: 123 is not iterable
} catch (e) {
  console.log(e.message);
}

// Our polyfill using Array.from() also handles this:
// Array.from(123) returns [] for non-iterables... which is not quite right.
// A production polyfill should check Symbol.iterator:

Promise.myAllStrict = function (promises) {
  return new Promise((resolve, reject) => {
    if (promises == null || typeof promises[Symbol.iterator] !== "function") {
      reject(new TypeError(typeof promises + " is not iterable"));
      return;
    }
    // ... rest of implementation
  });
};
```

### 5. Thenable Objects (Not Just Promise Instances)

```js
// All combinators work with thenables, not just Promises
const thenable = {
  then(onFulfilled) {
    onFulfilled(42);
  },
};

Promise.myAll([thenable]).then(console.log);
// [42] -- thenable is treated like a promise that resolves with 42
```

### 6. Promise.race with a Mix of Sync and Async

```js
Promise.myRace([
  new Promise((r) => setTimeout(() => r("async"), 0)),
  Promise.resolve("sync"),
]).then((winner) => {
  console.log(winner); // "sync" -- already resolved beats setTimeout
});
```

### 7. Promise.any -- All Sync Rejections

```js
Promise.myAny([
  Promise.reject(1),
  Promise.reject(2),
  Promise.reject(3),
]).catch((err) => {
  console.log(err.errors); // [1, 2, 3] -- ORDER matches input, not rejection time
});
```

---

## Common Mistakes in Interviews

| Mistake | Why It's Wrong | Correct Approach |
|---------|---------------|-----------------|
| Using `results.push(value)` in Promise.all | Breaks order guarantee; async resolution means push order is unpredictable | Use `results[index] = value` |
| Using `results.length` to check completion | Index assignment creates sparse arrays with wrong `.length` | Use a separate `completed` counter |
| Not wrapping values with `Promise.resolve()` | Non-promise values in the iterable would crash (no `.then()` method) | Always wrap: `Promise.resolve(promise)` |
| Forgetting the empty array edge case | `Promise.all([])` should resolve with `[]`, not hang forever | Check `promiseArray.length === 0` at the start |
| Not handling the AggregateError in Promise.any | Promise.any must reject with AggregateError, not a plain Error | Use `new AggregateError(errors, message)` |
| Using `promiseArray.length` before converting iterable | A `Set` has `.size`, not `.length`; a generator has neither | Always convert first with `Array.from()`, then use `.length` |
| Confusing Promise.race and Promise.any | Race settles on first fulfill OR reject; Any only settles on first fulfill | Race = first settlement; Any = first fulfillment |

---

## Interview Questions with Model Answers

### Q1: "Implement Promise.all from scratch."

**Model Answer:**

"Promise.all takes an iterable of promises, returns a single promise that resolves with an array of all values when all input promises fulfill, or rejects with the reason of the first promise that rejects."

```js
Promise.myAll = function (promises) {
  return new Promise((resolve, reject) => {
    const arr = Array.from(promises);
    if (arr.length === 0) return resolve([]);

    const results = [];
    let count = 0;

    arr.forEach((p, i) => {
      Promise.resolve(p).then(
        (val) => {
          results[i] = val;
          if (++count === arr.length) resolve(results);
        },
        reject
      );
    });
  });
};
```

"Three critical details: First, I use `results[i]` not `push` to maintain order. Second, I use a counter because `results.length` is unreliable with index assignment. Third, I wrap with `Promise.resolve` to handle non-promise values."

---

### Q2: "What is the difference between Promise.all and Promise.allSettled?"

**Model Answer:**

"The key difference is how they handle rejections:

- **Promise.all** is 'fail-fast' -- if any promise rejects, the entire result rejects immediately with that reason. It only resolves if every single promise fulfills.

- **Promise.allSettled** never rejects. It waits for every promise to settle (either fulfill or reject) and resolves with an array of objects, each containing `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }`.

Use `Promise.all` when you need all operations to succeed (e.g., loading all required resources). Use `Promise.allSettled` when you want to know the outcome of each operation independently (e.g., sending notifications to multiple users where some failures are acceptable)."

---

### Q3: "Implement Promise.race. Why is the code so short?"

**Model Answer:**

```js
Promise.myRace = function (promises) {
  return new Promise((resolve, reject) => {
    Array.from(promises).forEach((p) => {
      Promise.resolve(p).then(resolve, reject);
    });
  });
};
```

"It looks short because the key insight is that the **same** resolve and reject functions are passed to every promise's `.then()`. The first promise to settle calls resolve or reject on the outer promise. Once settled, subsequent calls are silently ignored because a promise can only transition from pending to a settled state once. This is why no counter or result array is needed.

One subtle behavior: `Promise.race([])` returns a forever-pending promise because there are no promises to call resolve or reject."

---

### Q4: "How does Promise.any differ from Promise.race?"

**Model Answer:**

"Promise.race resolves or rejects based on whichever promise settles first, regardless of whether it fulfilled or rejected. Promise.any specifically waits for the first **fulfillment**, ignoring rejections as long as at least one promise still has a chance to fulfill.

```js
const promises = [
  new Promise((_, rej) => setTimeout(() => rej('fast error'), 100)),
  new Promise((res) => setTimeout(() => res('slow success'), 300)),
];

Promise.race(promises).catch(e => console.log('race:', e));
// race: fast error  (first to settle was a rejection)

Promise.any(promises).then(v => console.log('any:', v));
// any: slow success  (first fulfillment, rejection was ignored)
```

Promise.any only rejects if ALL promises reject, in which case it rejects with an AggregateError containing all the individual rejection reasons."

---

### Q5: "Can you implement Promise.allSettled using Promise.all?"

**Model Answer:**

"Yes! The trick is to wrap each promise so that both fulfillment and rejection produce a fulfilled status object:

```js
Promise.myAllSettled = function (promises) {
  return Promise.all(
    Array.from(promises).map((p) =>
      Promise.resolve(p).then(
        (value) => ({ status: 'fulfilled', value }),
        (reason) => ({ status: 'rejected', reason })
      )
    )
  );
};
```

Each promise's `.then(onFulfilled, onRejected)` catches the rejection and transforms it into a fulfilled result. Since every wrapped promise always fulfills, `Promise.all` will never encounter a rejection and will always resolve with the full array of status objects."

---

## Comprehensive Test Suite: All Four Together

```js
// Setup: promises with different timings and outcomes
const pass1 = new Promise((r) => setTimeout(() => r("A"), 100));
const pass2 = new Promise((r) => setTimeout(() => r("B"), 200));
const fail1 = new Promise((_, r) => setTimeout(() => r("X"), 150));
const fail2 = new Promise((_, r) => setTimeout(() => r("Y"), 250));

const mixed = [pass1, fail1, pass2, fail2];

// Promise.all -- fails fast
Promise.myAll(mixed).catch((e) => console.log("all rejected:", e));
// "all rejected: X" (fail1 rejects at 150ms, before pass2 at 200ms)

// Promise.allSettled -- waits for all
Promise.myAllSettled(mixed).then((r) =>
  console.log(
    "allSettled:",
    r.map((x) => `${x.status}: ${x.value || x.reason}`)
  )
);
// allSettled: ["fulfilled: A", "rejected: X", "fulfilled: B", "rejected: Y"]

// Promise.race -- first to settle
Promise.myRace(mixed).then(
  (v) => console.log("race resolved:", v),
  (e) => console.log("race rejected:", e)
);
// "race resolved: A" (pass1 settles at 100ms, the fastest)

// Promise.any -- first to fulfill
Promise.myAny(mixed).then((v) => console.log("any:", v));
// "any: A" (pass1 fulfills at 100ms, ignoring fail1 at 150ms)
```

---

## Key Takeaways

- **Promise.all** resolves when ALL fulfill, rejects on FIRST rejection (fail-fast). Use `results[index]` for order, a `completed` counter for tracking, and `Promise.resolve()` for non-promise values.
- **Promise.allSettled** NEVER rejects. Both fulfillment and rejection increment the counter and store a status object (`{ status, value/reason }`). Useful when you need to know the outcome of every operation.
- **Promise.race** is the simplest to implement -- just pass the same resolve/reject to every promise. First to settle wins. Empty input stays pending forever.
- **Promise.any** is the mirror of Promise.all -- resolves on first fulfillment, rejects only when ALL reject (with an `AggregateError`). Empty input rejects immediately.
- All four combinators must handle **non-promise values** by wrapping with `Promise.resolve()`.
- All four must handle **iterables** (not just arrays) by converting with `Array.from()`.
- The most commonly asked in interviews is **Promise.all** -- make sure you can write it from memory and explain the three key details: index assignment, counter variable, and Promise.resolve wrapping.
- Promise.allSettled can be elegantly implemented using Promise.all by wrapping each promise to always fulfill with a status object.
- Understanding these combinators deeply shows you understand Promise semantics, async execution order, and practical patterns for concurrent programming.
