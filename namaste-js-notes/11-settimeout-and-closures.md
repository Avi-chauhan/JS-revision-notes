# Episode 11: setTimeout + Closures -- The Classic Interview Question

## Concept Summary

This is arguably the **most frequently asked closure interview question** in JavaScript. It combines two concepts -- closures and `setTimeout` -- to create a behavior that trips up many developers. The question tests your understanding of:

1. How closures capture variables by **reference**, not by value
2. The difference between `var` (function-scoped) and `let` (block-scoped)
3. How the JavaScript event loop defers `setTimeout` callbacks
4. How to use IIFEs to create new scopes

If you can explain this question clearly, you demonstrate a solid understanding of closures, scoping, and asynchronous JavaScript all at once.

---

## The Classic Problem

### The Question

> "Write code to print numbers 1 through 5, each after a delay of 1 second, 2 seconds, 3 seconds, 4 seconds, and 5 seconds respectively."

### The Naive (Broken) Attempt

```js
for (var i = 1; i <= 5; i++) {
  setTimeout(function() {
    console.log(i);
  }, i * 1000);
}
```

### Expected vs Actual Output

```
EXPECTED:                    ACTUAL:
(after 1 sec) 1              (after 1 sec) 6
(after 2 sec) 2              (after 2 sec) 6
(after 3 sec) 3              (after 3 sec) 6
(after 4 sec) 4              (after 4 sec) 6
(after 5 sec) 5              (after 5 sec) 6
```

**It prints `6` five times!** Not 1, 2, 3, 4, 5.

---

## Why Does This Happen? (Detailed Explanation)

There are two critical concepts at play:

### 1. `var` is Function-Scoped, Not Block-Scoped

When you use `var` inside a `for` loop, the variable `i` is **not** scoped to the loop block. It is scoped to the enclosing function (or global scope if there is no enclosing function). This means there is **only one `i`** variable, shared across all iterations of the loop.

```
With var:
+--------------------------------------------------+
|  Enclosing Scope (function or global)            |
|                                                  |
|  var i;    <--- ONLY ONE 'i' exists here         |
|                                                  |
|  for (i = 1; i <= 5; i++) {                      |
|    setTimeout(callback, i * 1000);               |
|  }                                               |
|                                                  |
|  After loop: i = 6                               |
+--------------------------------------------------+
```

### 2. setTimeout Callbacks Are Deferred

`setTimeout` does not execute the callback immediately. It registers the callback to be executed **later**, after the specified delay has elapsed AND after the current synchronous code finishes. The `for` loop is synchronous code -- it runs to completion before any setTimeout callback gets a chance to execute.

```
TIMELINE:

t=0ms   |  Loop iteration 1: i=1, schedule callback for t=1000ms
        |  Loop iteration 2: i=2, schedule callback for t=2000ms
        |  Loop iteration 3: i=3, schedule callback for t=3000ms
        |  Loop iteration 4: i=4, schedule callback for t=4000ms
        |  Loop iteration 5: i=5, schedule callback for t=5000ms
        |  Loop ends: i=6 (i++ makes it 6, condition fails, loop stops)
        |
        |  --- All synchronous code is done. i is now 6. ---
        |
t=1000  |  Callback 1 runs: console.log(i) -> console.log(6) -> prints 6
t=2000  |  Callback 2 runs: console.log(i) -> console.log(6) -> prints 6
t=3000  |  Callback 3 runs: console.log(i) -> console.log(6) -> prints 6
t=4000  |  Callback 4 runs: console.log(i) -> console.log(6) -> prints 6
t=5000  |  Callback 5 runs: console.log(i) -> console.log(6) -> prints 6
```

### 3. All Closures Reference the SAME Variable

Each `setTimeout` callback forms a closure over the variable `i`. But since `var` creates only one `i`, all five closures reference the **same** `i`. When the callbacks finally execute, they all read the current value of `i`, which is `6` (the value that caused the loop to terminate).

```
THE PROBLEM VISUALIZED:

+-----------------------------------------------------------+
|  Single 'i' variable (var is function-scoped)             |
|                                                           |
|  i = 6  (final value after loop completes)                |
|    ^  ^  ^  ^  ^                                          |
|    |  |  |  |  |                                          |
|    |  |  |  |  +---- Callback 5 closure: "i" -> [6]       |
|    |  |  |  +------- Callback 4 closure: "i" -> [6]       |
|    |  |  +---------- Callback 3 closure: "i" -> [6]       |
|    |  +------------- Callback 2 closure: "i" -> [6]       |
|    +---------------- Callback 1 closure: "i" -> [6]       |
|                                                           |
|  ALL closures point to the SAME variable!                 |
|  That variable's final value is 6.                        |
+-----------------------------------------------------------+
```

---

## Step-by-Step Walkthrough (var case)

Let us trace through the code execution step by step:

```js
for (var i = 1; i <= 5; i++) {
  setTimeout(function() {
    console.log(i);
  }, i * 1000);
}
```

| Step | Action | Value of `i` | What Happens |
|------|--------|:---:|---|
| 1 | Loop starts | `i = 1` | `1 <= 5` is true. Enter loop body. |
| 2 | setTimeout called | `i = 1` | Register callback to fire at `1*1000 = 1000ms`. Callback is `function() { console.log(i); }` -- it holds a reference to `i`, not the value `1`. |
| 3 | `i++` | `i = 2` | Increment i. `2 <= 5` is true. Enter loop body. |
| 4 | setTimeout called | `i = 2` | Register callback to fire at `2*1000 = 2000ms`. Same `i` variable. |
| 5 | `i++` | `i = 3` | Increment i. `3 <= 5` is true. Enter loop body. |
| 6 | setTimeout called | `i = 3` | Register callback to fire at `3*1000 = 3000ms`. Same `i` variable. |
| 7 | `i++` | `i = 4` | Increment i. `4 <= 5` is true. Enter loop body. |
| 8 | setTimeout called | `i = 4` | Register callback to fire at `4*1000 = 4000ms`. Same `i` variable. |
| 9 | `i++` | `i = 5` | Increment i. `5 <= 5` is true. Enter loop body. |
| 10 | setTimeout called | `i = 5` | Register callback to fire at `5*1000 = 5000ms`. Same `i` variable. |
| 11 | `i++` | `i = 6` | Increment i. `6 <= 5` is **false**. Loop ends. |
| 12 | Sync code done | `i = 6` | All synchronous code is complete. The call stack is empty. The event loop can now process the queued callbacks. |
| 13 | At t=1000ms | `i = 6` | Callback 1 runs: `console.log(i)` prints `6`. |
| 14 | At t=2000ms | `i = 6` | Callback 2 runs: `console.log(i)` prints `6`. |
| 15 | At t=3000ms | `i = 6` | Callback 3 runs: `console.log(i)` prints `6`. |
| 16 | At t=4000ms | `i = 6` | Callback 4 runs: `console.log(i)` prints `6`. |
| 17 | At t=5000ms | `i = 6` | Callback 5 runs: `console.log(i)` prints `6`. |

**Result:** `6 6 6 6 6`

---

## Solution 1: Use `let` Instead of `var`

```js
for (let i = 1; i <= 5; i++) {
  setTimeout(function() {
    console.log(i);
  }, i * 1000);
}

// Output:
// (after 1 sec) 1
// (after 2 sec) 2
// (after 3 sec) 3
// (after 4 sec) 4
// (after 5 sec) 5
```

### Why Does `let` Fix It?

`let` is **block-scoped**. In a `for` loop, `let` has special behavior: JavaScript creates a **new binding** of `i` for each iteration of the loop. Each iteration gets its own copy of `i` in its own block scope.

```
With let:
+-----------------------------------------------------------+
|  Iteration 1:                                             |
|  +-----------------------------------------------------+  |
|  |  Block Scope 1                                      |  |
|  |  let i = 1  (unique to this iteration)              |  |
|  |  setTimeout callback -> closes over THIS i (= 1)   |  |
|  +-----------------------------------------------------+  |
|                                                           |
|  Iteration 2:                                             |
|  +-----------------------------------------------------+  |
|  |  Block Scope 2                                      |  |
|  |  let i = 2  (unique to this iteration)              |  |
|  |  setTimeout callback -> closes over THIS i (= 2)   |  |
|  +-----------------------------------------------------+  |
|                                                           |
|  Iteration 3:                                             |
|  +-----------------------------------------------------+  |
|  |  Block Scope 3                                      |  |
|  |  let i = 3  (unique to this iteration)              |  |
|  |  setTimeout callback -> closes over THIS i (= 3)   |  |
|  +-----------------------------------------------------+  |
|                                                           |
|  Iteration 4:                                             |
|  +-----------------------------------------------------+  |
|  |  Block Scope 4                                      |  |
|  |  let i = 4  (unique to this iteration)              |  |
|  |  setTimeout callback -> closes over THIS i (= 4)   |  |
|  +-----------------------------------------------------+  |
|                                                           |
|  Iteration 5:                                             |
|  +-----------------------------------------------------+  |
|  |  Block Scope 5                                      |  |
|  |  let i = 5  (unique to this iteration)              |  |
|  |  setTimeout callback -> closes over THIS i (= 5)   |  |
|  +-----------------------------------------------------+  |
|                                                           |
|  Each closure has its own 'i'. They do NOT share.         |
+-----------------------------------------------------------+
```

### Step-by-Step Walkthrough (let case)

| Step | Action | Block-scoped `i` | What Happens |
|------|--------|:---:|---|
| 1 | Iteration 1 | `i = 1` (block 1) | New block scope created. `let i = 1`. setTimeout callback closes over this specific `i`. |
| 2 | Iteration 2 | `i = 2` (block 2) | New block scope created. `let i = 2`. setTimeout callback closes over this specific `i`. |
| 3 | Iteration 3 | `i = 3` (block 3) | New block scope created. `let i = 3`. setTimeout callback closes over this specific `i`. |
| 4 | Iteration 4 | `i = 4` (block 4) | New block scope created. `let i = 4`. setTimeout callback closes over this specific `i`. |
| 5 | Iteration 5 | `i = 5` (block 5) | New block scope created. `let i = 5`. setTimeout callback closes over this specific `i`. |
| 6 | Loop ends | -- | Synchronous code complete. |
| 7 | At t=1000ms | Block 1: `i = 1` | Callback 1 runs: `console.log(i)` prints `1`. |
| 8 | At t=2000ms | Block 2: `i = 2` | Callback 2 runs: `console.log(i)` prints `2`. |
| 9 | At t=3000ms | Block 3: `i = 3` | Callback 3 runs: `console.log(i)` prints `3`. |
| 10 | At t=4000ms | Block 4: `i = 4` | Callback 4 runs: `console.log(i)` prints `4`. |
| 11 | At t=5000ms | Block 5: `i = 5` | Callback 5 runs: `console.log(i)` prints `5`. |

**Result:** `1 2 3 4 5`

---

## Solution 2: Use an IIFE (Immediately Invoked Function Expression)

This was the standard solution before `let` existed (pre-ES6).

```js
for (var i = 1; i <= 5; i++) {
  (function(j) {
    // j is a NEW variable, scoped to this IIFE
    // j receives the CURRENT value of i as an argument
    setTimeout(function() {
      console.log(j);
    }, j * 1000);
  })(i);  // Pass the current value of i as argument
}

// Output:
// (after 1 sec) 1
// (after 2 sec) 2
// (after 3 sec) 3
// (after 4 sec) 4
// (after 5 sec) 5
```

### Why Does the IIFE Fix It?

The IIFE creates a **new function scope** for each iteration. The parameter `j` is a new variable in each invocation's scope. When we call the IIFE with `(i)`, the current value of `i` is **copied** into `j`. Each setTimeout callback then closes over its own `j`, which holds the value of `i` at that specific iteration.

```
IIFE Solution Visualized:

Iteration 1: i=1
  IIFE(1) called -> creates new scope with j=1
    setTimeout callback closes over j=1

Iteration 2: i=2
  IIFE(2) called -> creates new scope with j=2
    setTimeout callback closes over j=2

Iteration 3: i=3
  IIFE(3) called -> creates new scope with j=3
    setTimeout callback closes over j=3

Iteration 4: i=4
  IIFE(4) called -> creates new scope with j=4
    setTimeout callback closes over j=4

Iteration 5: i=5
  IIFE(5) called -> creates new scope with j=5
    setTimeout callback closes over j=5

Each callback has its own 'j' with the correct value!
```

### Important Detail

You could also name the IIFE parameter `i` (same name as the loop variable):

```js
for (var i = 1; i <= 5; i++) {
  (function(i) {           // This 'i' shadows the outer 'i'
    setTimeout(function() {
      console.log(i);      // This refers to the IIFE's 'i', not the loop's 'i'
    }, i * 1000);
  })(i);
}
```

This works because the IIFE's parameter `i` creates a new local variable that **shadows** the outer `i`. The setTimeout callback closes over the IIFE's `i`, which holds the copied value.

---

## Solution 3: Pass `i` as the Third Argument to setTimeout

```js
for (var i = 1; i <= 5; i++) {
  setTimeout(function(j) {
    console.log(j);
  }, i * 1000, i);  // Third argument is passed to the callback as its first parameter
}

// Output:
// (after 1 sec) 1
// (after 2 sec) 2
// (after 3 sec) 3
// (after 4 sec) 4
// (after 5 sec) 5
```

### How Does This Work?

`setTimeout` accepts additional arguments after the delay. These arguments are passed to the callback function when it is eventually invoked. Since the value of `i` is evaluated at the time `setTimeout` is called (not when the callback runs), each callback receives the correct value.

```
setTimeout(callback, delay, arg1, arg2, ...);

// arg1, arg2, etc. are passed to callback when it fires:
// callback(arg1, arg2, ...)
```

This is essentially the same mechanism as the IIFE -- the current value of `i` is captured at each iteration. But instead of using a closure over a new scope, the value is explicitly passed as an argument.

---

## Solution 4: Use `.bind()` (Bonus)

```js
for (var i = 1; i <= 5; i++) {
  setTimeout(console.log.bind(console, i), i * 1000);
}

// Output:
// (after 1 sec) 1
// (after 2 sec) 2
// (after 3 sec) 3
// (after 4 sec) 4
// (after 5 sec) 5
```

`bind` creates a new function with the provided arguments pre-filled. Since `i`'s current value is captured at the time of the `.bind()` call, each created function has the correct value baked in.

---

## Comparison of All Solutions

```
+-------------------------------------------------------------------+
|  Solution       |  Mechanism              |  ES Version  | Clean? |
+-----------------+-------------------------+--------------+--------+
|  let            |  Block scoping          |  ES6+        |  Yes   |
|  IIFE           |  New function scope     |  ES3+        |  No    |
|  3rd arg        |  setTimeout arg passing |  ES5+        |  Yes   |
|  .bind()        |  Partial application    |  ES5+        |  Yes   |
+-----------------+-------------------------+--------------+--------+
|                                                                   |
|  Recommended: Use 'let'. It is the cleanest and most modern.     |
|  Know the IIFE solution for interviews -- it shows deep           |
|  understanding of closures and scoping.                           |
+-------------------------------------------------------------------+
```

---

## Additional Tricky Variations

### Variation 1: What if the delay is 0?

```js
for (var i = 1; i <= 5; i++) {
  setTimeout(function() {
    console.log(i);
  }, 0);  // Delay is 0ms
}

// Output: 6 6 6 6 6
//
// Even with 0ms delay, the callbacks are still ASYNCHRONOUS.
// They go to the callback queue and wait for the call stack to be empty.
// The loop finishes first (i becomes 6), THEN the callbacks run.
// 0ms delay does NOT mean "run immediately" -- it means
// "run as soon as possible AFTER the current synchronous code finishes."
```

### Variation 2: Using setTimeout with `let` but printing in reverse

```js
for (let i = 1; i <= 5; i++) {
  setTimeout(function() {
    console.log(i);
  }, (6 - i) * 1000);  // Reverse the delays
}

// Output:
// (after 1 sec) 5
// (after 2 sec) 4
// (after 3 sec) 3
// (after 4 sec) 2
// (after 5 sec) 1
//
// The values are correct (1-5) because let creates separate bindings,
// but the ORDER of printing is reversed because the delays are reversed.
```

### Variation 3: Using var but only one setTimeout

```js
var i = 1;

setTimeout(function() {
  console.log(i);   // What does this print?
}, 0);

i = 2;

// Output: 2
//
// The setTimeout callback is deferred. By the time it runs,
// i has been reassigned to 2. The closure references the same i.
```

### Variation 4: Nested setTimeout

```js
for (var i = 1; i <= 3; i++) {
  setTimeout(function outer() {
    console.log("outer:", i);

    setTimeout(function inner() {
      console.log("inner:", i);
    }, 0);

  }, i * 1000);
}

// Output:
// (after 1 sec)  outer: 4
// (immediately)  inner: 4
// (after 2 sec)  outer: 4
// (immediately)  inner: 4
// (after 3 sec)  outer: 4
// (immediately)  inner: 4
//
// Both outer and inner callbacks close over the same var i.
// The loop ends with i=4. Every callback (both outer and inner) prints 4.
```

### Variation 5: What does this print?

```js
for (var i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i);
  }, 0);
  console.log(i);
}

// Output:
// 0          <-- synchronous console.log in iteration 1
// 1          <-- synchronous console.log in iteration 2
// 2          <-- synchronous console.log in iteration 3
// 3          <-- setTimeout callback 1 (i is 3 after loop)
// 3          <-- setTimeout callback 2
// 3          <-- setTimeout callback 3
//
// The synchronous console.log(i) runs immediately during each iteration,
// printing the current value. The setTimeout callbacks run AFTER the
// loop, when i is 3.
```

### Variation 6: Combining closure + setTimeout + promises

```js
for (var i = 1; i <= 3; i++) {
  setTimeout(function() {
    console.log("timeout:", i);
  }, 0);

  Promise.resolve().then(function() {
    console.log("promise:", i);
  });
}

console.log("sync:", i);

// Output:
// sync: 4              <-- synchronous code runs first
// promise: 4           <-- microtask queue (promises) runs next
// promise: 4           <-- all 3 promise callbacks with i=4
// promise: 4
// timeout: 4           <-- macrotask queue (setTimeout) runs last
// timeout: 4           <-- all 3 timeout callbacks with i=4
// timeout: 4
//
// Order: sync code -> microtasks (promises) -> macrotasks (setTimeout)
// All closures reference the same var i, which is 4 after the loop.
```

### Variation 7: Mixed let and var

```js
for (let i = 1; i <= 3; i++) {
  var timer = setTimeout(function() {
    console.log(i);
  }, i * 1000);
}

// Output:
// (after 1 sec) 1
// (after 2 sec) 2
// (after 3 sec) 3
//
// 'let i' creates a new binding per iteration (so closures capture correct i).
// 'var timer' is function-scoped (only one timer variable, repeatedly overwritten).
// But timer is not used in the callback, so it has no effect on the output.
// The key takeaway: it's the LOOP VARIABLE that matters for closures.
```

---

## The Event Loop Connection

Understanding why setTimeout callbacks are deferred requires knowing how the event loop works:

```
+---------------------------------------------------+
|                                                   |
|  CALL STACK                                       |
|  +-----------+                                    |
|  | for loop  |  <-- Synchronous code runs first   |
|  +-----------+                                    |
|  | Global    |                                    |
|  +-----------+                                    |
|                                                   |
|         |  setTimeout registers callbacks         |
|         |  in the Web APIs environment             |
|         v                                         |
|  WEB APIs / TIMER                                 |
|  +-------------------------------------------+   |
|  | Timer 1: callback, 1000ms                 |   |
|  | Timer 2: callback, 2000ms                 |   |
|  | Timer 3: callback, 3000ms                 |   |
|  | Timer 4: callback, 4000ms                 |   |
|  | Timer 5: callback, 5000ms                 |   |
|  +-------------------------------------------+   |
|         |                                         |
|         |  After timer expires, callback moves    |
|         |  to the callback queue                  |
|         v                                         |
|  CALLBACK QUEUE (Macrotask Queue)                 |
|  +-------------------------------------------+   |
|  | callback1 | callback2 | callback3 | ...   |   |
|  +-------------------------------------------+   |
|         |                                         |
|         |  Event loop moves callback to call      |
|         |  stack ONLY when call stack is empty     |
|         v                                         |
|  CALL STACK (now empty, loop finished)            |
|  +-----------+                                    |
|  | callback1 |  <-- Now it runs console.log(i)    |
|  +-----------+       but i is already 6!          |
|                                                   |
+---------------------------------------------------+
```

The critical insight: **The `for` loop is synchronous. It completes entirely before any setTimeout callback can run.** By the time the callbacks run, the loop variable has already reached its final value.

---

## Edge Cases and Gotchas

### Gotcha 1: setTimeout's Minimum Delay

Even `setTimeout(fn, 0)` does not run `fn` immediately. It schedules `fn` to run after the current call stack clears. In practice, browsers enforce a minimum delay of approximately 4ms for nested setTimeout calls (after 5 nested levels, per the HTML spec).

### Gotcha 2: The Delay is Not Guaranteed

`setTimeout(fn, 1000)` does not guarantee that `fn` runs exactly at 1000ms. It guarantees `fn` will not run BEFORE 1000ms. If the call stack is busy at 1000ms, the callback waits until the stack is clear.

### Gotcha 3: Block Scope vs Function Scope

```js
// This does NOT fix the problem:
for (var i = 1; i <= 5; i++) {
  {
    // A bare block with var does NOT create a new scope for var
    setTimeout(function() { console.log(i); }, i * 1000);
  }
}
// Still prints: 6 6 6 6 6
// Blocks only create new scopes for let and const, NOT for var.
```

### Gotcha 4: const in a for Loop

```js
// This will throw an error:
for (const i = 1; i <= 5; i++) {  // TypeError: Assignment to constant variable
  // const creates a new binding per iteration (like let),
  // but the i++ at the end of each iteration tries to reassign it,
  // which is not allowed for const.
}

// However, const works fine in for...of:
const arr = [1, 2, 3, 4, 5];
for (const val of arr) {
  setTimeout(function() {
    console.log(val);  // Prints 1, 2, 3, 4, 5 correctly
  }, val * 1000);
}
// In for...of, const is re-bound each iteration (no i++ reassignment).
```

---

## Interview Questions with Model Answers

### Question 1: What will the following code output and why? How would you fix it?

```js
for (var i = 1; i <= 5; i++) {
  setTimeout(function() {
    console.log(i);
  }, i * 1000);
}
```

**Model Answer:**

This code prints `6` five times, with each `6` appearing one second apart.

The reason is twofold:

1. `var` is function-scoped, not block-scoped. There is only one `i` variable shared across all loop iterations.
2. `setTimeout` is asynchronous. The callbacks are registered but do not execute until after the loop completes. By the time the callbacks run, the loop has finished and `i` has been incremented to `6` (the value that caused `i <= 5` to be false).

All five closures reference the same `i`, which is `6` when they execute.

**Three ways to fix it:**

1. **Use `let`**: `for (let i = 1; i <= 5; i++)` -- `let` creates a new block-scoped `i` for each iteration.
2. **Use an IIFE**: Wrap the `setTimeout` in an IIFE that takes `i` as a parameter, creating a new scope.
3. **Use setTimeout's third argument**: Pass `i` as an additional argument to setTimeout, which forwards it to the callback.

---

### Question 2: Explain the difference between `var` and `let` in the context of closures inside loops.

**Model Answer:**

The fundamental difference is **scope**:

- `var` is **function-scoped**: A `var` declared in a `for` loop is scoped to the enclosing function (or global scope). There is only ONE variable, shared across all iterations. When callbacks (closures) reference this variable later, they all see the same (final) value.

- `let` is **block-scoped**: A `let` declared in a `for` loop is scoped to the loop's block. JavaScript creates a **new binding** of the variable for each iteration. Each callback (closure) captures its own independent copy of the variable, preserving the value from that specific iteration.

This is why replacing `var` with `let` in the classic setTimeout-in-a-loop question changes the output from `6 6 6 6 6` to `1 2 3 4 5`.

---

### Question 3: Without using `let` or `const`, how would you fix the setTimeout loop problem?

**Model Answer:**

The most common pre-ES6 solution is to use an **IIFE (Immediately Invoked Function Expression)**:

```js
for (var i = 1; i <= 5; i++) {
  (function(j) {
    setTimeout(function() {
      console.log(j);
    }, j * 1000);
  })(i);
}
```

The IIFE creates a new function scope for each iteration of the loop. The parameter `j` is a new local variable in each invocation. When we call the IIFE with `(i)`, the current value of `i` is passed as an argument and copied into `j`. The setTimeout callback then closes over `j` (not the loop's `i`), so each callback has its own copy with the correct value.

Another approach is to use setTimeout's additional arguments feature:

```js
for (var i = 1; i <= 5; i++) {
  setTimeout(function(j) {
    console.log(j);
  }, i * 1000, i);
}
```

Both approaches achieve the same result: capturing the current value of `i` at each iteration rather than sharing a single reference.

---

### Question 4: What is the output of the following code?

```js
for (var i = 0; i < 3; i++) {
  setTimeout(function() { console.log(i); }, 0);
  console.log(i);
}
```

**Model Answer:**

The output is:

```
0
1
2
3
3
3
```

Here is why:

- The synchronous `console.log(i)` statements run immediately during each iteration, printing `0`, `1`, `2` (the current value of `i` at each iteration).
- The three `setTimeout` callbacks are asynchronous. Even though the delay is `0`, they are placed in the callback queue and do not execute until the call stack is clear (i.e., after the entire loop and any remaining synchronous code finishes).
- By the time the callbacks run, the loop has completed and `i` is `3`. All three callbacks reference the same `var i`, so they all print `3`.

---

### Question 5: How does the event loop relate to the setTimeout + closure problem?

**Model Answer:**

The event loop is the mechanism that coordinates the execution of synchronous code, microtasks, and macrotasks in JavaScript.

When `setTimeout` is called, the browser/Node.js registers the callback with the timer. The callback is NOT placed on the call stack immediately. Instead:

1. The synchronous code (the `for` loop) runs to completion on the call stack.
2. After the specified delay, the timer places the callback into the **macrotask queue** (also called the callback queue).
3. The **event loop** checks: "Is the call stack empty?" If yes, it picks the next callback from the queue and pushes it onto the call stack for execution.

This means the setTimeout callbacks can ONLY run after all synchronous code has finished. In the closure problem, the `for` loop is synchronous and runs to completion before any callback gets a chance to execute. By that time, the loop variable `i` has already reached its final value. Since all closures share a reference to the same `i` (when using `var`), they all print the final value.

The key insight is: **asynchronous callbacks are always deferred until the synchronous code (call stack) is clear**, no matter how small the delay.

---

## Key Takeaways

- The classic `setTimeout` + `var` loop question is one of the most asked JavaScript interview questions. Know it inside and out.
- `var` is **function-scoped**. In a `for` loop, there is only ONE `i` variable. All closures reference the same variable. When the callbacks run, they see the final value of `i`.
- `let` is **block-scoped**. Each iteration of the loop creates a new binding of `i`. Each closure captures its own independent copy.
- `setTimeout` callbacks are **asynchronous**. They are placed in the callback queue and only execute after the call stack is cleared. The loop always finishes before any callback runs.
- The IIFE solution works by creating a **new function scope** for each iteration, capturing the current value of `i` as a parameter.
- setTimeout's **third argument** (and beyond) can be used to pass current values to the callback, bypassing the closure issue.
- Even a delay of **0 milliseconds** does not make `setTimeout` synchronous. The callback still waits for the call stack to clear.
- Understanding this question requires knowledge of three concepts: **closures** (Episode 10), **var vs let scoping**, and the **event loop**. Being able to connect all three demonstrates depth of knowledge.
- Always be prepared for **variations** of this question: reversed delays, `const` in loops, mixed synchronous and asynchronous logging, nested setTimeout, and combinations with Promises.
