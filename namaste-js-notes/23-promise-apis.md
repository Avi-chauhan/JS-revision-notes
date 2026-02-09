# Episode 23 - Promise APIs (all, allSettled, race, any)

## Concept Summary

JavaScript provides four static methods on the `Promise` constructor for working with **multiple promises** simultaneously: `Promise.all()`, `Promise.allSettled()`, `Promise.race()`, and `Promise.any()`. Each behaves differently in terms of what it waits for, how it handles failures, and what it returns. Understanding the differences between these four APIs is one of the most commonly asked interview questions. This episode also covers `Promise.resolve()` and `Promise.reject()` as utility methods.

---

## Core Concepts

### Quick Comparison Table (Memorize This for Interviews!)

```
+---------------+--------------------+-----------------------+---------------------------+
| API           | Waits For          | Fails On              | Returns                   |
+---------------+--------------------+-----------------------+---------------------------+
| all           | All to fulfill     | First rejection       | Array of values           |
|               |                    | (FAIL FAST)           | (in input order)          |
+---------------+--------------------+-----------------------+---------------------------+
| allSettled    | All to settle      | NEVER fails           | Array of result objects   |
|               | (fulfill or reject)|                       | {status, value/reason}    |
+---------------+--------------------+-----------------------+---------------------------+
| race          | First to settle    | If first settled is   | Single value or error     |
|               | (fulfill or reject)| a rejection           | (whichever settles first) |
+---------------+--------------------+-----------------------+---------------------------+
| any           | First to fulfill   | Only if ALL reject    | Single value              |
|               |                    | (AggregateError)      | (first fulfilled)         |
+---------------+--------------------+-----------------------+---------------------------+
```

### ASCII Timeline Diagrams

For the examples below, let us use these three promises:

```
P1: resolves after 3 seconds with "P1 Success"
P2: rejects  after 1 second  with "P2 Error"
P3: resolves after 2 seconds with "P3 Success"

Timeline:
  0s        1s        2s        3s
  |---------|---------|---------|
  P1: pending.....................fulfilled("P1 Success")
  P2: pending....rejected("P2 Error")
  P3: pending...............fulfilled("P3 Success")
```

#### Promise.all -- Fail Fast on First Rejection

```
  0s        1s        2s        3s
  |---------|---------|---------|
  P1: pending...
  P2: pending....REJECTED!
  P3: pending...
                |
                v
  Promise.all REJECTS immediately at t=1s with "P2 Error"
  (Does NOT wait for P1 or P3)

  If ALL had succeeded:
  0s        1s        2s        3s
  |---------|---------|---------|
  P1: pending.....................fulfilled
  P2: pending....fulfilled
  P3: pending...............fulfilled
                                 |
                                 v
  Promise.all FULFILLS at t=3s with ["P1 Success", "P2 val", "P3 Success"]
  (Waits for the SLOWEST promise)
```

#### Promise.allSettled -- Waits for Everyone, Never Fails

```
  0s        1s        2s        3s
  |---------|---------|---------|
  P1: pending.....................fulfilled
  P2: pending....rejected
  P3: pending...............fulfilled
                                 |
                                 v
  Promise.allSettled FULFILLS at t=3s (waits for ALL to settle)
  Result: [
    { status: "fulfilled", value: "P1 Success" },
    { status: "rejected",  reason: "P2 Error"  },
    { status: "fulfilled", value: "P3 Success" }
  ]
```

#### Promise.race -- First to Settle Wins (Fulfill OR Reject)

```
  0s        1s        2s        3s
  |---------|---------|---------|
  P1: pending...
  P2: pending....REJECTED! <-- First to settle!
  P3: pending...
                |
                v
  Promise.race REJECTS at t=1s with "P2 Error"
  (P2 settled first, and it was a rejection)

  If P2 had fulfilled instead:
  0s        1s        2s        3s
  |---------|---------|---------|
  P1: pending...
  P2: pending....FULFILLED! <-- First to settle!
  P3: pending...
                |
                v
  Promise.race FULFILLS at t=1s with "P2 Value"
```

#### Promise.any -- First to Fulfill Wins (Ignores Rejections)

```
  0s        1s        2s        3s
  |---------|---------|---------|
  P1: pending.....................fulfilled
  P2: pending....rejected (IGNORED by .any)
  P3: pending...............FULFILLED! <-- First SUCCESS!
                            |
                            v
  Promise.any FULFILLS at t=2s with "P3 Success"
  (Skipped P2's rejection, waited for P3's fulfillment)

  If ALL reject:
  0s        1s        2s        3s
  |---------|---------|---------|
  P1: pending.....................rejected
  P2: pending....rejected
  P3: pending...............rejected
                                 |
                                 v
  Promise.any REJECTS at t=3s with AggregateError
  (All three individual errors wrapped in one AggregateError)
```

---

## Code Examples

### Setup -- Helpers Used in Examples

```js
// Helper to create a promise that resolves after `ms` milliseconds
function resolveIn(ms, value) {
  return new Promise(function (resolve) {
    setTimeout(() => resolve(value), ms);
  });
}

// Helper to create a promise that rejects after `ms` milliseconds
function rejectIn(ms, reason) {
  return new Promise(function (resolve, reject) {
    setTimeout(() => reject(reason), ms);
  });
}
```

---

### Promise.all()

#### Example 1: All Promises Succeed

```js
const p1 = resolveIn(3000, "P1 Success"); // resolves at 3s
const p2 = resolveIn(1000, "P2 Success"); // resolves at 1s
const p3 = resolveIn(2000, "P3 Success"); // resolves at 2s

Promise.all([p1, p2, p3])
  .then(function (results) {
    console.log(results);
  })
  .catch(function (err) {
    console.log("Error:", err);
  });

// Output (after 3 seconds -- waits for the SLOWEST):
// ["P1 Success", "P2 Success", "P3 Success"]
//
// Note: Results are in the SAME ORDER as the input array,
// NOT in the order they resolved.
// P2 resolved first (at 1s), but it's still at index 1 in the output.
```

#### Example 2: One Promise Rejects -- Fail Fast

```js
const p1 = resolveIn(3000, "P1 Success"); // resolves at 3s
const p2 = rejectIn(1000, "P2 Error");    // REJECTS at 1s
const p3 = resolveIn(2000, "P3 Success"); // resolves at 2s

Promise.all([p1, p2, p3])
  .then(function (results) {
    console.log(results); // This does NOT run
  })
  .catch(function (err) {
    console.log("Error:", err);
  });

// Output (after 1 second):
// "Error: P2 Error"
//
// Promise.all FAILS FAST: it rejects immediately when ANY promise rejects.
// It does NOT wait for P1 and P3 to finish.
// You get the error from the FIRST promise that rejected.
```

#### Example 3: Multiple Rejections -- Only First is Reported

```js
const p1 = rejectIn(3000, "P1 Error"); // rejects at 3s
const p2 = rejectIn(1000, "P2 Error"); // rejects at 1s (first!)
const p3 = rejectIn(2000, "P3 Error"); // rejects at 2s

Promise.all([p1, p2, p3])
  .catch(function (err) {
    console.log("Error:", err);
  });

// Output (after 1 second):
// "Error: P2 Error"
//
// Only the FIRST rejection is reported (P2 since it rejects at 1s).
// P1 and P3 errors are lost. If you need all errors, use Promise.allSettled.
```

#### Example 4: Empty Array

```js
Promise.all([])
  .then(function (results) {
    console.log(results);
  });

// Output (immediately):
// []
//
// Promise.all with an empty iterable resolves immediately with an empty array.
```

---

### Promise.allSettled()

#### Example 5: Mixed Success and Failure

```js
const p1 = resolveIn(3000, "P1 Success"); // fulfills at 3s
const p2 = rejectIn(1000, "P2 Error");    // rejects at 1s
const p3 = resolveIn(2000, "P3 Success"); // fulfills at 2s

Promise.allSettled([p1, p2, p3])
  .then(function (results) {
    console.log(results);
  });

// Output (after 3 seconds -- waits for ALL to settle):
// [
//   { status: "fulfilled", value: "P1 Success" },
//   { status: "rejected",  reason: "P2 Error"  },
//   { status: "fulfilled", value: "P3 Success" }
// ]
//
// Key differences from Promise.all:
// 1. It NEVER rejects. It always returns a fulfilled promise.
// 2. It ALWAYS waits for ALL promises to settle.
// 3. Results include status information for each promise.
// 4. Fulfilled promises have a "value" property.
// 5. Rejected promises have a "reason" property.
```

#### Example 6: All Reject -- allSettled Still Succeeds

```js
const p1 = rejectIn(3000, "P1 Error");
const p2 = rejectIn(1000, "P2 Error");
const p3 = rejectIn(2000, "P3 Error");

Promise.allSettled([p1, p2, p3])
  .then(function (results) {
    console.log(results);
  });

// Output (after 3 seconds):
// [
//   { status: "rejected", reason: "P1 Error" },
//   { status: "rejected", reason: "P2 Error" },
//   { status: "rejected", reason: "P3 Error" }
// ]
//
// Even though ALL promises rejected, Promise.allSettled itself FULFILLS.
// You never need a .catch() on Promise.allSettled.
```

#### Example 7: Practical Use Case -- Processing Results

```js
const p1 = fetch("/api/users");
const p2 = fetch("/api/posts");
const p3 = fetch("/api/comments");

const results = await Promise.allSettled([p1, p2, p3]);

// Separate successes from failures
const successes = results.filter(r => r.status === "fulfilled");
const failures = results.filter(r => r.status === "rejected");

console.log(`${successes.length} succeeded, ${failures.length} failed`);

successes.forEach(r => console.log("Got:", r.value));
failures.forEach(r => console.log("Failed:", r.reason));
```

---

### Promise.race()

#### Example 8: First to Settle Is a Fulfillment

```js
const p1 = resolveIn(3000, "P1 Success"); // fulfills at 3s
const p2 = resolveIn(1000, "P2 Success"); // fulfills at 1s (FIRST to settle!)
const p3 = resolveIn(2000, "P3 Success"); // fulfills at 2s

Promise.race([p1, p2, p3])
  .then(function (winner) {
    console.log(winner);
  })
  .catch(function (err) {
    console.log("Error:", err);
  });

// Output (after 1 second):
// "P2 Success"
//
// P2 settled first (at 1s), and it was a fulfillment, so .race() fulfills.
// P1 and P3 still complete in the background, but their results are ignored.
```

#### Example 9: First to Settle Is a Rejection

```js
const p1 = resolveIn(3000, "P1 Success"); // fulfills at 3s
const p2 = rejectIn(1000, "P2 Error");    // REJECTS at 1s (FIRST to settle!)
const p3 = resolveIn(2000, "P3 Success"); // fulfills at 2s

Promise.race([p1, p2, p3])
  .then(function (winner) {
    console.log(winner);           // Does NOT run
  })
  .catch(function (err) {
    console.log("Error:", err);
  });

// Output (after 1 second):
// "Error: P2 Error"
//
// P2 settled first, and it was a rejection, so .race() REJECTS.
// This is the key difference from Promise.any:
//   race: first to SETTLE (regardless of fulfillment/rejection)
//   any:  first to FULFILL (ignores rejections)
```

#### Example 10: Practical Use Case -- Timeout Pattern

```js
function fetchWithTimeout(url, timeoutMs) {
  const fetchPromise = fetch(url);
  const timeoutPromise = new Promise(function (_, reject) {
    setTimeout(() => reject(new Error("Request timed out")), timeoutMs);
  });

  // Whichever settles first wins
  return Promise.race([fetchPromise, timeoutPromise]);
}

// Usage:
try {
  const response = await fetchWithTimeout("https://api.example.com/data", 5000);
  const data = await response.json();
  console.log(data);
} catch (err) {
  console.log(err.message); // "Request timed out" OR a network error
}
```

This is one of the most common practical uses of `Promise.race()` -- implementing request timeouts.

---

### Promise.any()

#### Example 11: First Fulfillment Wins (Rejections Ignored)

```js
const p1 = resolveIn(3000, "P1 Success"); // fulfills at 3s
const p2 = rejectIn(1000, "P2 Error");    // rejects at 1s (IGNORED!)
const p3 = resolveIn(2000, "P3 Success"); // fulfills at 2s (first FULFILLMENT!)

Promise.any([p1, p2, p3])
  .then(function (winner) {
    console.log(winner);
  })
  .catch(function (err) {
    console.log("Error:", err);
  });

// Output (after 2 seconds):
// "P3 Success"
//
// P2 rejected at 1s, but Promise.any IGNORES rejections.
// P3 fulfilled at 2s -- it's the FIRST to FULFILL, so .any() resolves with P3.
// P1 fulfills at 3s but is too late -- P3 already won.
```

#### Example 12: All Promises Reject -- AggregateError

```js
const p1 = rejectIn(3000, "P1 Error");
const p2 = rejectIn(1000, "P2 Error");
const p3 = rejectIn(2000, "P3 Error");

Promise.any([p1, p2, p3])
  .then(function (winner) {
    console.log(winner);         // Does NOT run
  })
  .catch(function (err) {
    console.log(err);
    // AggregateError: All promises were rejected

    console.log(err.message);
    // "All promises were rejected"

    console.log(err.errors);
    // ["P1 Error", "P2 Error", "P3 Error"]
    // Note: errors are in the SAME ORDER as the input array,
    // NOT in the order they rejected.
  });

// Output (after 3 seconds -- waits for ALL to reject before giving up):
// AggregateError: All promises were rejected
```

**AggregateError** is a special error type that wraps multiple errors. It has an `errors` property that contains an array of all individual rejection reasons. This is unique to `Promise.any()`.

#### Example 13: Practical Use Case -- Fastest Mirror

```js
// Try multiple CDN mirrors, use whichever responds first
async function loadFromFastestMirror(resource) {
  const mirrors = [
    fetch(`https://cdn1.example.com/${resource}`),
    fetch(`https://cdn2.example.com/${resource}`),
    fetch(`https://cdn3.example.com/${resource}`),
  ];

  try {
    const response = await Promise.any(mirrors);
    // The fastest mirror that SUCCEEDS wins
    // If one mirror is down (rejects), it's automatically ignored
    return await response.json();
  } catch (err) {
    // Only reaches here if ALL mirrors fail
    console.error("All mirrors failed:", err.errors);
    throw err;
  }
}
```

---

### Promise.resolve() and Promise.reject()

#### Example 14: Static Helper Methods

```js
// Promise.resolve() -- creates an immediately fulfilled promise
const p1 = Promise.resolve("hello");
p1.then(val => console.log(val)); // "hello"

// Equivalent to:
const p1Alt = new Promise(resolve => resolve("hello"));


// Promise.reject() -- creates an immediately rejected promise
const p2 = Promise.reject("error");
p2.catch(err => console.log(err)); // "error"

// Equivalent to:
const p2Alt = new Promise((_, reject) => reject("error"));


// Promise.resolve() with a thenable (object with .then method)
const thenable = {
  then: function (resolve) {
    resolve("from thenable");
  }
};
const p3 = Promise.resolve(thenable);
p3.then(val => console.log(val)); // "from thenable"


// Promise.resolve() with another promise -- returns it as-is
const original = new Promise(resolve => setTimeout(() => resolve("done"), 1000));
const wrapped = Promise.resolve(original);
console.log(original === wrapped); // true (NOT a new promise!)
```

---

## Comprehensive Comparison Example

### Example 15: All Four APIs with the Same Input

```js
const p1 = resolveIn(3000, "P1");  // fulfills at 3s
const p2 = rejectIn(1000, "P2");   // rejects at 1s
const p3 = resolveIn(2000, "P3");  // fulfills at 2s

// ---- Promise.all ----
Promise.all([p1, p2, p3])
  .then(res => console.log("all:", res))
  .catch(err => console.log("all error:", err));
// Output at t=1s: "all error: P2"
// (Fails fast on P2's rejection)

// ---- Promise.allSettled ----
Promise.allSettled([p1, p2, p3])
  .then(res => console.log("allSettled:", res));
// Output at t=3s: "allSettled: [
//   { status: 'fulfilled', value: 'P1' },
//   { status: 'rejected', reason: 'P2' },
//   { status: 'fulfilled', value: 'P3' }
// ]"
// (Waits for ALL to settle, never fails)

// ---- Promise.race ----
Promise.race([p1, p2, p3])
  .then(res => console.log("race:", res))
  .catch(err => console.log("race error:", err));
// Output at t=1s: "race error: P2"
// (P2 settled first, and it was a rejection)

// ---- Promise.any ----
Promise.any([p1, p2, p3])
  .then(res => console.log("any:", res))
  .catch(err => console.log("any error:", err));
// Output at t=2s: "any: P3"
// (P2's rejection is ignored. P3 is the first to FULFILL)
```

### Example 16: All Four APIs When ALL Succeed

```js
const p1 = resolveIn(3000, "P1");
const p2 = resolveIn(1000, "P2");
const p3 = resolveIn(2000, "P3");

// Promise.all     --> at t=3s: ["P1", "P2", "P3"]  (waits for all)
// Promise.allSettled --> at t=3s: [{fulfilled,"P1"}, {fulfilled,"P2"}, {fulfilled,"P3"}]
// Promise.race    --> at t=1s: "P2"  (first to settle)
// Promise.any     --> at t=1s: "P2"  (first to fulfill -- same as race when first is success)
```

### Example 17: All Four APIs When ALL Reject

```js
const p1 = rejectIn(3000, "E1");
const p2 = rejectIn(1000, "E2");
const p3 = rejectIn(2000, "E3");

// Promise.all        --> at t=1s: REJECTS with "E2" (first rejection)
// Promise.allSettled  --> at t=3s: [{rejected,"E1"}, {rejected,"E2"}, {rejected,"E3"}]
// Promise.race       --> at t=1s: REJECTS with "E2" (first to settle)
// Promise.any        --> at t=3s: REJECTS with AggregateError (all failed)
//                        err.errors = ["E1", "E2", "E3"]
```

---

## Edge Cases & Gotchas

1. **`Promise.all` with an empty array** resolves immediately with `[]`.
   ```js
   Promise.all([]).then(val => console.log(val)); // []
   ```

2. **`Promise.race` with an empty array** stays pending **forever** -- it never settles.
   ```js
   Promise.race([]).then(val => console.log(val)); // NEVER logs
   ```

3. **`Promise.any` with an empty array** rejects with an AggregateError (no promises to fulfill).
   ```js
   Promise.any([]).catch(err => console.log(err));
   // AggregateError: All promises were rejected
   // err.errors = []
   ```

4. **`Promise.allSettled` with an empty array** resolves immediately with `[]`.
   ```js
   Promise.allSettled([]).then(val => console.log(val)); // []
   ```

5. **All four APIs accept any iterable**, not just arrays. You can pass a `Set`, `Map.values()`, or a generator.

6. **Non-promise values in the iterable** are treated as `Promise.resolve(value)`:
   ```js
   Promise.all([1, 2, 3]).then(console.log); // [1, 2, 3]
   Promise.race([1, 2, 3]).then(console.log); // 1 (first element wins)
   ```

7. **`Promise.all` result order matches input order**, NOT resolution order:
   ```js
   const slow = resolveIn(3000, "slow");
   const fast = resolveIn(1000, "fast");
   Promise.all([slow, fast]).then(console.log); // ["slow", "fast"] (NOT ["fast", "slow"])
   ```

8. **`Promise.race` does NOT cancel the other promises**. The losing promises still complete in the background; their results are just ignored.

9. **`AggregateError` is relatively new** (ES2021). In older environments, you may need a polyfill for `Promise.any()`.

10. **`Promise.allSettled` never needs `.catch()`** because it always fulfills. But it is still good practice to add one for unexpected errors.

---

## Interview Questions with Model Answers

### Q1: What is the difference between `Promise.all` and `Promise.allSettled`?

**Model Answer:**
`Promise.all` and `Promise.allSettled` both take an iterable of promises and wait for multiple promises, but they differ in how they handle rejections:

**`Promise.all`:**
- Waits for **all promises to fulfill**.
- **Fails fast**: if **any** promise rejects, `Promise.all` immediately rejects with that error. It does not wait for the remaining promises.
- On success, returns an **array of resolved values** (in input order).
- Use case: when you need ALL results and any failure should abort the operation (e.g., fetching data for a dashboard where all panels are required).

**`Promise.allSettled`:**
- Waits for **all promises to settle** (fulfill or reject).
- **Never fails**: it always returns a fulfilled promise.
- Returns an array of **result objects**, each with a `status` property ("fulfilled" or "rejected") and either a `value` or `reason` property.
- Use case: when you want results from ALL promises regardless of individual failures (e.g., batch API calls where partial results are acceptable).

```js
// Promise.all with one failure:
Promise.all([Promise.resolve(1), Promise.reject("err"), Promise.resolve(3)])
  .catch(err => console.log(err)); // "err" (fails fast)

// Promise.allSettled with one failure:
Promise.allSettled([Promise.resolve(1), Promise.reject("err"), Promise.resolve(3)])
  .then(results => console.log(results));
// [
//   { status: "fulfilled", value: 1 },
//   { status: "rejected", reason: "err" },
//   { status: "fulfilled", value: 3 }
// ]
```

---

### Q2: What is the difference between `Promise.race` and `Promise.any`?

**Model Answer:**
Both return the result of a single "winning" promise, but they differ in what counts as a "win":

**`Promise.race`:**
- Returns the result of the **first promise to settle**, whether it fulfills or rejects.
- If the first promise to settle is a rejection, `Promise.race` **rejects**.
- It is a true "race" -- whatever happens first (success or failure) determines the outcome.

**`Promise.any`:**
- Returns the result of the **first promise to fulfill**. Rejections are ignored.
- Only rejects if **ALL** promises reject (with an `AggregateError` containing all rejection reasons).
- It is an "optimistic race" -- it keeps waiting for a success even if some promises fail.

```js
const p1 = rejectIn(1000, "fast error");
const p2 = resolveIn(2000, "slow success");

// Promise.race: first to SETTLE wins
Promise.race([p1, p2]).catch(err => console.log("race:", err));
// Output at t=1s: "race: fast error" (p1 settled first, it was a rejection)

// Promise.any: first to FULFILL wins
Promise.any([p1, p2]).then(val => console.log("any:", val));
// Output at t=2s: "any: slow success" (p1's rejection was ignored)
```

---

### Q3: When would you use each Promise API? Give real-world examples.

**Model Answer:**

**`Promise.all` -- "All or nothing"**
- Loading a dashboard that requires data from multiple APIs. If any API fails, the entire dashboard cannot render.
- Running database migrations where all must succeed or none should apply.
```js
const [users, posts, comments] = await Promise.all([
  fetchUsers(), fetchPosts(), fetchComments()
]);
```

**`Promise.allSettled` -- "Best effort, collect all results"**
- Sending notifications to multiple services (email, SMS, push). Some might fail, but you want to know which ones succeeded.
- Batch processing where partial results are acceptable.
```js
const results = await Promise.allSettled([
  sendEmail(user), sendSMS(user), sendPush(user)
]);
const failures = results.filter(r => r.status === "rejected");
if (failures.length) logFailures(failures);
```

**`Promise.race` -- "Fastest response wins"**
- Implementing request timeouts (race between fetch and a timer).
- Choosing between multiple strategies and using whichever completes first.
```js
const result = await Promise.race([
  fetch("/api/data"),
  timeout(5000) // rejects after 5s
]);
```

**`Promise.any` -- "First success wins"**
- Querying multiple redundant servers/mirrors and using the first successful response.
- Fallback patterns where you try multiple approaches and use the first that works.
```js
const data = await Promise.any([
  fetchFromPrimary(),
  fetchFromSecondary(),
  fetchFromCache()
]);
```

---

### Q4: What is `AggregateError` and when does it occur?

**Model Answer:**
`AggregateError` is a special error type introduced in ES2021 that wraps **multiple errors** into a single error object. It is specifically used by `Promise.any()` when **all** promises in the iterable reject.

`AggregateError` has the following properties:
- `message`: A string description, typically "All promises were rejected"
- `errors`: An array containing all individual rejection reasons, in the same order as the input promises

```js
const p1 = Promise.reject("Error 1");
const p2 = Promise.reject("Error 2");
const p3 = Promise.reject("Error 3");

Promise.any([p1, p2, p3]).catch(function (err) {
  console.log(err instanceof AggregateError); // true
  console.log(err.message);                   // "All promises were rejected"
  console.log(err.errors);                    // ["Error 1", "Error 2", "Error 3"]
  console.log(err.errors[0]);                 // "Error 1"
  console.log(err.errors[1]);                 // "Error 2"
  console.log(err.errors[2]);                 // "Error 3"
});
```

`AggregateError` only occurs with `Promise.any()`. The other Promise APIs (`all`, `allSettled`, `race`) do not produce `AggregateError`:
- `Promise.all` rejects with the single first rejection reason (not an AggregateError).
- `Promise.allSettled` never rejects.
- `Promise.race` rejects with the single first settled rejection reason.

---

### Q5: What happens when you pass an empty array to each Promise API?

**Model Answer:**
This is a tricky edge case that varies between the APIs:

| API              | Empty Array Behavior                          |
|-----------------|-----------------------------------------------|
| `Promise.all`    | Resolves immediately with `[]`               |
| `Promise.allSettled` | Resolves immediately with `[]`          |
| `Promise.race`   | Stays pending **forever** (never settles)    |
| `Promise.any`    | Rejects immediately with `AggregateError`    |

The rationale:
- `Promise.all([])`: All zero promises fulfilled (vacuous truth) -> resolves with empty array.
- `Promise.allSettled([])`: All zero promises settled -> resolves with empty array.
- `Promise.race([])`: There is nothing to race, no promise will ever settle -> the result stays pending forever.
- `Promise.any([])`: There is no promise that can fulfill -> immediately rejects because "all zero promises rejected" is vacuously true.

```js
Promise.all([]).then(v => console.log("all:", v));
// "all: []" (immediate)

Promise.allSettled([]).then(v => console.log("allSettled:", v));
// "allSettled: []" (immediate)

Promise.race([]).then(v => console.log("race:", v));
// NEVER logs (forever pending!)

Promise.any([]).catch(e => console.log("any:", e.errors));
// "any: []" (immediate rejection with empty errors)
```

---

## Key Takeaways

- **`Promise.all()`** waits for all promises to fulfill. Fails fast on the first rejection. Returns an array of values in input order. Use when you need ALL results.
- **`Promise.allSettled()`** waits for all promises to settle (fulfill or reject). Never fails. Returns an array of result objects with `status` and `value`/`reason`. Use when you want all results regardless of failures.
- **`Promise.race()`** returns the result of the first promise to settle (fulfill OR reject). Use for timeouts and "fastest response" patterns.
- **`Promise.any()`** returns the result of the first promise to fulfill. Ignores rejections unless ALL promises reject (then throws `AggregateError`). Use for redundancy/fallback patterns.
- **Result order** in `Promise.all()` and `Promise.allSettled()` always matches the **input order**, not the resolution order.
- `Promise.race([])` stays pending forever -- watch out for empty arrays.
- **`AggregateError`** is unique to `Promise.any()` and contains an `errors` array with all individual rejection reasons.
- None of the Promise APIs **cancel** the other promises. Losing promises still run to completion; their results are simply ignored.
- Know the comparison table by heart for interviews -- interviewers love asking "what's the difference between X and Y?"
- `Promise.resolve()` and `Promise.reject()` are utility methods for creating pre-settled promises, useful in testing and as fallback values.
