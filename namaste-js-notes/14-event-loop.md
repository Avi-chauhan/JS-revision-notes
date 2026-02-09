# Episode 14: Asynchronous JavaScript & The Event Loop

## Concept Summary

JavaScript is a **single-threaded, synchronous** language. It has one call stack and can execute one thing at a time. Yet, we routinely perform asynchronous operations -- network requests, timers, DOM events -- without blocking the UI. How? The answer lies in the **browser environment** and a mechanism called the **Event Loop**. This is arguably the most important topic in JavaScript interviews because it underpins how every async operation works under the hood.

The key insight is: **JavaScript itself doesn't have timers, HTTP capabilities, or DOM access.** The browser (or Node.js runtime) provides these through **Web APIs**. The Event Loop is the orchestrator that bridges the gap between these external APIs and JavaScript's single-threaded call stack.

---

## Core Concepts

### 1. JavaScript is Single-Threaded

JavaScript has exactly **one call stack**. That means it can do one thing at a time. There is no multithreading in JS itself (Web Workers are a browser feature, not a JS language feature).

```
Single Thread means:

    One Call Stack
         |
         v
   One thing at a time
         |
         v
   Code runs line by line (synchronous by default)
```

### 2. The Browser Environment (Web APIs)

The browser is much more than just a JS engine. It provides a rich set of APIs:

```
 Browser Environment
 ====================

 +------------------+------------------------------------------+
 |   JS Engine      |          Web APIs (Browser)               |
 |  (V8, etc.)      |                                          |
 |                  |   - setTimeout() / setInterval()         |
 |  +----------+   |   - DOM APIs (document.getElementById)   |
 |  |Call Stack|   |   - fetch() / XMLHttpRequest              |
 |  +----------+   |   - console (yes, console is a Web API!) |
 |                  |   - localStorage / sessionStorage         |
 |  +----------+   |   - geolocation API                       |
 |  | Memory   |   |   - Notification API                      |
 |  |  Heap    |   |   - Web Workers                           |
 |  +----------+   |   - Canvas API                            |
 |                  |   - and many more...                      |
 +------------------+------------------------------------------+
```

**Important**: `setTimeout`, `fetch`, `console.log`, DOM manipulation -- none of these are part of the JavaScript language specification (ECMAScript). They are provided by the browser. Node.js provides its own set of APIs (like `fs`, `http`, etc.).

### 3. The Call Stack

The call stack is where JavaScript executes code. Functions are pushed onto the stack when called and popped off when they return.

```
 Call Stack Execution Example:
 =============================

 function a() { b(); }        Step 1:  | main()  |
 function b() { c(); }        Step 2:  | a()     |
 function c() { ... }                  | main()  |
 a();                          Step 3:  | b()     |
                                        | a()     |
                                        | main()  |
                               Step 4:  | c()     |  <-- top of stack
                                        | b()     |
                                        | a()     |
                                        | main()  |
                               Step 5:  c() returns, popped off
                               Step 6:  b() returns, popped off
                               Step 7:  a() returns, popped off
                               Step 8:  main() (GEC) popped off
```

### 4. How Async Actually Works -- The Full Picture

When an asynchronous operation is encountered:

1. The function call (e.g., `setTimeout`) goes onto the **Call Stack**
2. The JS engine recognizes it as a Web API call and **registers the callback** with the browser's Web API environment
3. The function call is **popped off the call stack** (JS continues executing the next line)
4. The Web API handles the async operation independently (e.g., starts a timer, makes an HTTP request)
5. When the async operation completes, the callback is pushed to the appropriate **queue**
6. The **Event Loop** waits for the Call Stack to be empty, then pushes the callback onto the Call Stack for execution

### 5. The Complete Architecture (ASCII Diagram)

```
 +-----------------------------------------------------------------+
 |                         BROWSER                                  |
 |                                                                  |
 |  +------------------+         +-----------------------------+   |
 |  |                  |         |         Web APIs             |   |
 |  |    Call Stack    |  -----> |                             |   |
 |  |                  |  regs   |  setTimeout(cb, 5000)       |   |
 |  |  +------------+ | callback|  --> starts 5s timer         |   |
 |  |  |            | |         |                             |   |
 |  |  |            | |         |  fetch("url")               |   |
 |  |  |            | |         |  --> makes HTTP request      |   |
 |  |  |            | |         |                             |   |
 |  |  |            | |         |  document.addEventListener() |   |
 |  |  +------------+ |         |  --> listens for event       |   |
 |  +------------------+         +-----------------------------+   |
 |         ^                          |                  |         |
 |         |                          | (when done)      |         |
 |         |                          v                  v         |
 |    Event Loop              +-------------+    +--------------+  |
 |   (constantly              | Microtask   |    | Callback     |  |
 |    checking)               | Queue       |    | Queue        |  |
 |         |                  |             |    | (Task Queue) |  |
 |         |   PRIORITY 1     | .then()     |    |              |  |
 |         |<-----------------| .catch()    |    | setTimeout   |  |
 |         |   (ALL of them)  | .finally()  |    | setInterval  |  |
 |         |                  |MutationObs. |    | DOM events   |  |
 |         |   PRIORITY 2     |queueMicro() |    | I/O callbacks|  |
 |         |<----------------------------------->|              |  |
 |         |   (ONE at a time)|             |    |              |  |
 |                            +-------------+    +--------------+  |
 +-----------------------------------------------------------------+
```

### 6. Two Queues -- Microtask Queue vs. Callback Queue

| Feature | Microtask Queue | Callback Queue (Task Queue) |
|---------|----------------|---------------------------|
| **Also called** | Job Queue | Macrotask Queue |
| **Contains** | Promise callbacks (.then, .catch, .finally), MutationObserver, queueMicrotask() | setTimeout, setInterval, DOM events (click, scroll, etc.), I/O operations |
| **Priority** | **HIGHER** -- ALL microtasks are drained before ANY callback queue task | LOWER -- only ONE task is dequeued per event loop iteration |
| **Behavior** | Event Loop empties the ENTIRE microtask queue | Event Loop picks ONE callback, then checks microtask queue again |

### 7. The Event Loop Algorithm

The Event Loop follows this exact algorithm on every iteration (called a "tick"):

```
 Event Loop Algorithm:
 =====================

 LOOP forever:
 |
 |-- 1. Is Call Stack empty?
 |       |
 |       NO  --> wait, keep checking
 |       |
 |       YES --> go to step 2
 |
 |-- 2. Is there anything in the Microtask Queue?
 |       |
 |       YES --> Dequeue the FIRST microtask
 |       |       Push it onto Call Stack
 |       |       Execute it
 |       |       Go back to step 2  <-- KEY: drain ALL microtasks
 |       |
 |       NO  --> go to step 3
 |
 |-- 3. Is there anything in the Callback Queue?
 |       |
 |       YES --> Dequeue the FIRST callback
 |       |       Push it onto Call Stack
 |       |       Execute it
 |       |       Go back to step 1  <-- KEY: only ONE, then re-check
 |       |
 |       NO  --> go back to step 1 (keep looping)
 |
 END LOOP
```

**Critical point**: After executing ONE callback queue task, the event loop goes back to check the microtask queue. This ensures microtasks always have priority.

---

## Code Examples

### Example 1: Basic setTimeout Flow (Step-by-Step Walkthrough)

```js
console.log("Start");

setTimeout(function cb() {
  console.log("CB");
}, 5000);

console.log("End");

// Output:
// Start
// End
// CB  (after ~5 seconds)
```

**Detailed Step-by-Step Execution:**

```
 TIME   | CALL STACK              | WEB API              | CALLBACK QUEUE  | CONSOLE
 -------|-------------------------|----------------------|-----------------|--------
 0ms    | main() (GEC)            |                      |                 |
 0ms    | console.log("Start")    |                      |                 | Start
        | main()                  |                      |                 |
 0ms    | setTimeout(cb, 5000)    |                      |                 | Start
        | main()                  |                      |                 |
 0ms    | main()                  | Timer(cb) - 5000ms   |                 | Start
        | (setTimeout popped off, |  counting down...    |                 |
        |  cb registered with     |                      |                 |
        |  Web API)               |                      |                 |
 0ms    | console.log("End")      | Timer(cb) - 4998ms   |                 | Start
        | main()                  |                      |                 | End
 0ms    | (empty - main() done)   | Timer(cb) - 4995ms   |                 | Start
        |                         |                      |                 | End
 ...    |                         | Timer counting...    |                 |
 5000ms | (empty)                 | Timer DONE!          | cb()            | Start
        |                         |                      |                 | End
 5000ms | cb()                    |                      |                 | Start
        | (Event Loop moved cb    |                      |                 | End
        |  to Call Stack because  |                      |                 | CB
        |  stack was empty)       |                      |                 |
 5000ms | (empty - cb() done)     |                      |                 |
```

### Example 2: Microtask Priority -- Promise vs. setTimeout

```js
console.log("Start");

setTimeout(() => {
  console.log("setTimeout");
}, 0);

Promise.resolve().then(() => {
  console.log("Promise 1");
});

Promise.resolve().then(() => {
  console.log("Promise 2");
});

console.log("End");

// Output:
// Start
// End
// Promise 1
// Promise 2
// setTimeout
```

**Why this order?**

```
 Step 1: console.log("Start")     --> Call Stack executes --> prints "Start"
 Step 2: setTimeout(cb, 0)        --> cb sent to Web API --> timer expires instantly
                                       --> cb goes to CALLBACK QUEUE
 Step 3: Promise.resolve().then() --> .then callback goes to MICROTASK QUEUE
 Step 4: Promise.resolve().then() --> .then callback goes to MICROTASK QUEUE
 Step 5: console.log("End")       --> Call Stack executes --> prints "End"
 Step 6: Call Stack is now empty. Event Loop checks:
         - Microtask Queue: [Promise1, Promise2]
         - Callback Queue:  [setTimeout]
 Step 7: Event Loop drains ALL microtasks FIRST:
         - Promise 1 callback --> Call Stack --> prints "Promise 1"
         - Promise 2 callback --> Call Stack --> prints "Promise 2"
 Step 8: Microtask Queue is empty. Event Loop picks from Callback Queue:
         - setTimeout callback --> Call Stack --> prints "setTimeout"
```

### Example 3: Nested Microtasks and Callbacks

```js
console.log("1");

setTimeout(() => {
  console.log("2");
  Promise.resolve().then(() => {
    console.log("3");
  });
}, 0);

Promise.resolve().then(() => {
  console.log("4");
  setTimeout(() => {
    console.log("5");
  }, 0);
});

console.log("6");

// Output:
// 1
// 6
// 4
// 2
// 3
// 5
```

**Walkthrough:**

```
 1. Synchronous: console.log("1")  -->  prints "1"
 2. setTimeout cb registered with Web API (0ms timer, expires immediately)
    --> callback goes to CALLBACK QUEUE: [cb_setTimeout1]
 3. Promise.resolve().then()
    --> callback goes to MICROTASK QUEUE: [cb_promise1]
 4. Synchronous: console.log("6")  -->  prints "6"
 5. Call Stack empty. Event Loop checks:

    -- MICROTASK QUEUE: [cb_promise1]  (higher priority!)
       Execute cb_promise1:
         - prints "4"
         - setTimeout(() => log("5"), 0) --> new cb to CALLBACK QUEUE
       CALLBACK QUEUE is now: [cb_setTimeout1, cb_setTimeout2]

    -- MICROTASK QUEUE: empty now. Move to Callback Queue.

    -- CALLBACK QUEUE: [cb_setTimeout1, cb_setTimeout2]
       Execute cb_setTimeout1 (ONE at a time):
         - prints "2"
         - Promise.resolve().then(() => log("3"))
           --> new cb to MICROTASK QUEUE: [cb_promise2]

    -- Event Loop checks MICROTASK QUEUE again before next callback!
       MICROTASK QUEUE: [cb_promise2]
       Execute cb_promise2:
         - prints "3"

    -- MICROTASK QUEUE: empty. Back to Callback Queue.

    -- CALLBACK QUEUE: [cb_setTimeout2]
       Execute cb_setTimeout2:
         - prints "5"

 FINAL ORDER: 1, 6, 4, 2, 3, 5
```

### Example 4: The Tricky async/await Example

```js
async function foo() {
  console.log("foo start");
  await bar();
  // Everything after 'await' is like a .then() callback
  // It goes into the MICROTASK QUEUE
  console.log("foo end");
}

async function bar() {
  console.log("bar");
}

console.log("script start");
foo();
console.log("script end");

// Output:
// script start
// foo start
// bar
// script end
// foo end
```

**Key insight**: `await` pauses the function and puts the rest of it into the **microtask queue**. The code after `await bar()` is equivalent to `bar().then(() => console.log("foo end"))`.

```
 1. console.log("script start")     --> prints "script start"
 2. foo() is called:
    - console.log("foo start")      --> prints "foo start"
    - await bar()
      - bar() is called:
        - console.log("bar")        --> prints "bar"
        - bar() returns (implicitly returns resolved Promise)
      - "await" pauses foo()
      - Everything after await --> MICROTASK QUEUE
    - foo() returns to caller
 3. console.log("script end")       --> prints "script end"
 4. Call Stack empty. Event Loop checks Microtask Queue:
    - Continuation of foo() after await:
      - console.log("foo end")      --> prints "foo end"
```

### Example 5: Starvation of the Callback Queue

```js
// WARNING: This will freeze your browser!
// This is a demonstration of starvation

console.log("Start");

setTimeout(() => {
  console.log("setTimeout - will this EVER print?");
}, 0);

// A microtask that keeps creating more microtasks
function infiniteMicrotask() {
  Promise.resolve().then(() => {
    console.log("microtask");
    infiniteMicrotask(); // creates another microtask!
  });
}

infiniteMicrotask();

console.log("End");

// Output:
// Start
// End
// microtask
// microtask
// microtask
// ... (infinite -- setTimeout callback NEVER runs!)
```

**Why starvation happens:**

```
 Event Loop behavior:
 ====================

 1. Call Stack empties after "End" is printed
 2. Event Loop checks Microtask Queue: has one microtask
 3. Executes microtask --> prints "microtask"
    --> but this microtask CREATES another microtask!
 4. Event Loop checks Microtask Queue AGAIN: has one microtask
 5. Executes microtask --> prints "microtask"
    --> creates ANOTHER microtask!
 6. This continues FOREVER
 7. Event Loop NEVER gets to step 3 (Callback Queue)
 8. setTimeout callback is STARVED -- it will never execute

 This is called "Microtask Starvation" or "Callback Queue Starvation"
```

### Example 6: queueMicrotask() API

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

queueMicrotask(() => {
  console.log("C");
});

Promise.resolve().then(() => console.log("D"));

queueMicrotask(() => {
  console.log("E");
});

console.log("F");

// Output:
// A
// F
// C
// D
// E
// B
```

**Explanation**: `queueMicrotask()` places a callback directly into the Microtask Queue, just like `.then()`. All microtasks (C, D, E) execute before the setTimeout callback (B). The order among microtasks is FIFO -- they execute in the order they were queued.

### Example 7: DOM Event + Promise + setTimeout Ordering

```js
// Assume there is a button with id="btn" in the HTML

const btn = document.getElementById("btn");

btn.addEventListener("click", () => {
  console.log("Listener 1");

  Promise.resolve().then(() => console.log("Microtask 1"));

  console.log("Listener 1 End");
});

btn.addEventListener("click", () => {
  console.log("Listener 2");

  Promise.resolve().then(() => console.log("Microtask 2"));

  console.log("Listener 2 End");
});

// If the user CLICKS the button:
// Output:
// Listener 1
// Listener 1 End
// Microtask 1          <-- microtasks drain between event listeners!
// Listener 2
// Listener 2 End
// Microtask 2

// If triggered PROGRAMMATICALLY via btn.click():
// Output:
// Listener 1
// Listener 1 End
// Listener 2
// Listener 2 End
// Microtask 1          <-- both listeners finish first because
// Microtask 2          <-- btn.click() is synchronous
```

**Key insight**: When a user clicks, each listener is a separate task. The event loop drains microtasks between them. When `btn.click()` is called programmatically, it synchronously invokes both listeners before the call stack empties, so microtasks run after both.

---

## Edge Cases & Gotchas

### 1. setTimeout(fn, 0) Does NOT Mean Immediate Execution

Even with a 0ms delay, `setTimeout` callbacks must go through the Web API, then the Callback Queue, then wait for the Call Stack to be empty AND all microtasks to drain. The minimum delay is typically **4ms** in browsers (per the HTML spec) after 5 nested setTimeout calls.

### 2. Microtask Queue Is Drained Completely

After each macrotask (including script execution), the entire microtask queue is drained. This means if microtask A creates microtask B, B will run before the next macrotask.

### 3. The Initial Script Is Itself a Macrotask

The entire `<script>` block execution is treated as a macrotask. So after the script finishes, microtasks run, then the next macrotask (like a setTimeout callback).

### 4. Promise Constructor Executes Synchronously

```js
console.log("1");

new Promise((resolve) => {
  console.log("2"); // This is SYNCHRONOUS! Runs immediately!
  resolve();
}).then(() => {
  console.log("3"); // Only THIS part goes to microtask queue
});

console.log("4");

// Output: 1, 2, 4, 3
// The executor function of new Promise() runs synchronously!
```

### 5. Rendering and the Event Loop

The browser's rendering pipeline (style calculation, layout, paint) happens between macrotasks, specifically after microtasks are drained. If microtasks or long-running synchronous code blocks the event loop, the UI freezes because the browser cannot re-render.

```
 Event Loop with Rendering:
 ==========================

 [Macrotask] --> [Drain ALL Microtasks] --> [Render UI] --> [Next Macrotask]
                                               ^
                                               |
                                     (only if needed,
                                      typically ~60fps
                                      = every ~16.6ms)
```

### 6. Node.js Has Additional Queues

In Node.js, the event loop is more complex with phases: timers, pending callbacks, poll, check (setImmediate), close callbacks. `process.nextTick()` has even higher priority than Promise microtasks in Node.js.

---

## Interview Questions with Model Answers

### Q1: What is the Event Loop? Explain how asynchronous code works in JavaScript.

**Model Answer:**

JavaScript is single-threaded with one call stack. It can only execute one piece of code at a time. However, the browser provides Web APIs (setTimeout, fetch, DOM events, etc.) that handle async operations outside the JS engine.

When an async function like `setTimeout` is called, the callback is registered with the Web API. The browser handles the timer independently. When the timer expires, the callback is pushed to the Callback Queue (also called the Task Queue or Macrotask Queue).

The Event Loop is a continuously running process that monitors the Call Stack and the queues. When the Call Stack is empty, the Event Loop first checks the **Microtask Queue** (which holds Promise callbacks, MutationObserver, and queueMicrotask callbacks) and drains ALL microtasks. Then it picks ONE callback from the **Callback Queue** and pushes it onto the Call Stack. This cycle repeats indefinitely.

The key priority rule is: **Microtask Queue always has higher priority than the Callback Queue**. All microtasks are processed before any callback queue task.

---

### Q2: What is the output of the following code and why?

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
setTimeout(() => console.log("D"), 0);
Promise.resolve().then(() => console.log("E"));
console.log("F");
```

**Model Answer:**

Output: `A, F, C, E, B, D`

Execution flow:
1. `console.log("A")` -- synchronous, prints **A**
2. `setTimeout(() => log("B"), 0)` -- callback goes to Callback Queue
3. `Promise.resolve().then(() => log("C"))` -- callback goes to Microtask Queue
4. `setTimeout(() => log("D"), 0)` -- callback goes to Callback Queue
5. `Promise.resolve().then(() => log("E"))` -- callback goes to Microtask Queue
6. `console.log("F")` -- synchronous, prints **F**
7. Call Stack is empty. Event Loop drains Microtask Queue: prints **C**, then **E**
8. Microtask Queue empty. Event Loop picks from Callback Queue: prints **B**
9. Checks Microtask Queue (empty). Picks next Callback: prints **D**

---

### Q3: What is microtask starvation? How can it happen?

**Model Answer:**

Microtask starvation occurs when the Microtask Queue never empties because microtasks keep creating new microtasks. Since the Event Loop must drain ALL microtasks before picking any task from the Callback Queue, the Callback Queue tasks never get a chance to execute.

Example:
```js
function recurse() {
  Promise.resolve().then(() => {
    recurse(); // creates new microtask every time
  });
}
recurse();
setTimeout(() => console.log("I will never print"), 0);
```

The setTimeout callback will never execute because the microtask queue is never empty. This also means the browser cannot re-render the UI, causing the page to freeze. This is why you should never create unbounded recursive microtasks.

---

### Q4: Explain the difference between the Microtask Queue and the Callback Queue.

**Model Answer:**

| Microtask Queue | Callback Queue |
|---|---|
| Higher priority | Lower priority |
| Contains: Promise `.then`/`.catch`/`.finally`, `MutationObserver`, `queueMicrotask()` | Contains: `setTimeout`, `setInterval`, DOM event callbacks (click, scroll, etc.), I/O operations |
| The Event Loop drains the **entire** queue before moving on | The Event Loop picks **one** task per iteration |
| Processed after each macrotask and before the next macrotask | Processed only after the microtask queue is empty |
| Can cause starvation of the Callback Queue if microtasks keep adding more microtasks | Cannot cause starvation as only one task runs per cycle |

The priority difference means that even if a setTimeout with 0ms delay is in the Callback Queue, any Promise callback in the Microtask Queue will execute first.

---

### Q5: What is the output? Explain the async/await execution order.

```js
async function async1() {
  console.log("async1 start");
  await async2();
  console.log("async1 end");
}

async function async2() {
  console.log("async2");
}

console.log("script start");

setTimeout(() => {
  console.log("setTimeout");
}, 0);

async1();

new Promise((resolve) => {
  console.log("promise1");
  resolve();
}).then(() => {
  console.log("promise2");
});

console.log("script end");
```

**Model Answer:**

Output:
```
script start
async1 start
async2
promise1
script end
async1 end
promise2
setTimeout
```

Explanation:
1. `console.log("script start")` -- synchronous, prints **script start**
2. `setTimeout` callback goes to Callback Queue
3. `async1()` is called:
   - Prints **async1 start** (synchronous)
   - Calls `async2()` which prints **async2** (synchronous)
   - `await` pauses `async1` -- the continuation (`console.log("async1 end")`) goes to the Microtask Queue
4. `new Promise(executor)` -- the executor is synchronous, prints **promise1**, then `resolve()` is called, and `.then` callback goes to Microtask Queue
5. `console.log("script end")` -- synchronous, prints **script end**
6. Call Stack empty. Drain Microtask Queue:
   - `async1` continuation: prints **async1 end**
   - Promise `.then`: prints **promise2**
7. Callback Queue: prints **setTimeout**

---

## Key Takeaways

- **JavaScript is single-threaded and synchronous.** Async behavior comes from the browser/runtime environment, not from JS itself.
- **Web APIs** (setTimeout, fetch, DOM events, etc.) are provided by the browser, not by the JavaScript engine. They handle async operations outside the call stack.
- **The Event Loop** is the mechanism that continuously monitors the Call Stack and queues, moving callbacks to the Call Stack when it is empty.
- **Two queues exist**: the **Microtask Queue** (Promises, MutationObserver, queueMicrotask) and the **Callback Queue** (setTimeout, setInterval, DOM events, I/O).
- **Microtask Queue has HIGHER priority** than the Callback Queue. The Event Loop drains ALL microtasks before picking even ONE callback from the Callback Queue.
- **Starvation** can occur when microtasks recursively create new microtasks, preventing the Callback Queue (and UI rendering) from ever executing.
- **`setTimeout(fn, 0)` does NOT mean immediate execution.** The callback must go through the Web API, the Callback Queue, and wait for the Call Stack and Microtask Queue to be empty.
- **`await` in async functions** puts the continuation (code after await) into the Microtask Queue, similar to `.then()`.
- **The Promise constructor's executor function runs synchronously.** Only `.then()`, `.catch()`, and `.finally()` callbacks are asynchronous (microtasks).
- **Blocking the main thread** (long-running synchronous code) prevents the Event Loop from processing any queued callbacks, freezing the UI.
- **Understanding the Event Loop is critical** for debugging timing issues, race conditions, and performance problems in JavaScript applications.
