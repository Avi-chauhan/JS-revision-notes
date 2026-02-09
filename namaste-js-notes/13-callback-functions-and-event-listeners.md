# Episode 13: Callback Functions in JS ft. Event Listeners

## Concept Summary

A **callback function** is a function that is passed as an argument to another function and is invoked ("called back") at a later point in time. Callbacks are the backbone of **asynchronous programming** in JavaScript. Because JS is a **synchronous, single-threaded** language, callbacks allow us to defer execution and handle events, timers, network requests, and more without blocking the main thread. This episode also covers **event listeners**, how they form **closures**, and why removing event listeners matters for **garbage collection** and **memory management**.

---

## Core Concepts

### 1. What is a Callback Function?

A callback function is simply a function passed as an argument to another function, to be executed later -- either synchronously or asynchronously.

```js
// 'callback' is a function passed as an argument
function greet(name, callback) {
  console.log("Hello, " + name);
  callback(); // calling the function back
}

function sayBye() {
  console.log("Goodbye!");
}

greet("Avi", sayBye);
// Output:
// "Hello, Avi"
// "Goodbye!"

// 'sayBye' is the callback function here.
// It is passed as an argument and called back inside 'greet'.
```

**Why "callback"?** Because we are telling another function: "Here, take this function, and *call it back* when you are ready."

---

### 2. JavaScript is Synchronous and Single-Threaded

JavaScript has **one call stack** and executes code **one line at a time**, in order. It is synchronous by default.

```
+---------------------------------------------------+
|          JS ENGINE: SINGLE-THREADED                |
+---------------------------------------------------+
|                                                   |
|  Call Stack (only ONE):                           |
|  +-----------+                                    |
|  |           |  <-- Only one piece of code        |
|  |  func()   |      executes at a time            |
|  |           |                                    |
|  +-----------+                                    |
|                                                   |
|  JS executes code LINE BY LINE, TOP to BOTTOM.    |
|  It CANNOT move to the next line until the         |
|  current line finishes executing.                 |
|                                                   |
+---------------------------------------------------+
```

But the real world needs async operations -- network requests, file reads, timers, user interactions. **Callbacks** are how JavaScript handles these.

---

### 3. Callbacks Enable Asynchronous Operations

Even though JS itself is synchronous, the **browser** (or Node.js runtime) provides Web APIs (like `setTimeout`, `fetch`, `DOM APIs`) that handle async operations. When these operations complete, the callback function is placed in the **callback queue**, and the **event loop** pushes it to the call stack when the stack is empty.

```
+-------------------------------------------------------------------+
|                     ASYNC FLOW WITH CALLBACKS                      |
+-------------------------------------------------------------------+
|                                                                   |
|  YOUR CODE                  BROWSER/WEB APIs     CALLBACK QUEUE   |
|  +----------+               +------------+       +------------+  |
|  | console  | ----1----->   |            |       |            |  |
|  | .log()   |               |            |       |            |  |
|  +----------+               |            |       |            |  |
|  | setTimeout|----2----->   | Timer API  |       |            |  |
|  | (cb, 5000)|              | starts 5s  |       |            |  |
|  +----------+               | countdown  |       |            |  |
|  | console  | ----3----->   |            |       |            |  |
|  | .log()   |               |            |       |            |  |
|  +----------+               |     |      |       |            |  |
|                              |     | 5s   |       |            |  |
|  CALL STACK                  |     v      |       |            |  |
|  +----------+               | Timer done!|--4--->| cb()       |  |
|  |  empty   |<---------6---|            |       |   waiting   |  |
|  |  cb()    |               +------------+       +-----5------+  |
|  | executes |                                     Event Loop     |
|  +----------+                                     checks: is    |
|                                                   call stack    |
|                                                   empty? YES    |
|                                                   --> push cb() |
+-------------------------------------------------------------------+
|                                                                   |
|  FLOW:                                                            |
|  1. console.log() executes immediately                            |
|  2. setTimeout registers cb with Timer API, moves on immediately  |
|  3. console.log() executes immediately                            |
|  4. After 5 seconds, Timer API pushes cb to Callback Queue        |
|  5. Event Loop checks: is Call Stack empty?                       |
|  6. YES --> Event Loop pushes cb() onto Call Stack, it executes   |
|                                                                   |
+-------------------------------------------------------------------+
```

---

### 4. setTimeout -- Classic Callback Example

```js
console.log("Start");

setTimeout(function () {
  console.log("Timer callback executed");
}, 2000);

console.log("End");

// Output:
// "Start"
// "End"
// "Timer callback executed"   (after ~2 seconds)

// Explanation:
// 1. "Start" is logged immediately.
// 2. setTimeout registers the callback with the browser's Timer API.
//    It does NOT block. JS moves to the next line immediately.
// 3. "End" is logged immediately.
// 4. After ~2000ms, the timer completes, and the callback is placed
//    in the callback queue.
// 5. The event loop sees the call stack is empty and pushes the
//    callback onto the stack.
// 6. "Timer callback executed" is logged.
```

**The callback gives us access to asynchronous behavior in a synchronous language.** Without callbacks, JavaScript would freeze for 2 seconds waiting for the timer -- which would be terrible for user experience.

---

### 5. Event Listeners

Event listeners are one of the most common uses of callback functions in JavaScript. You attach a callback to a DOM element, and it gets called whenever the specified event occurs.

```js
// Basic event listener
document.getElementById("btn").addEventListener("click", function () {
  console.log("Button clicked!");
});

// The anonymous function is the CALLBACK.
// It will be "called back" by the browser whenever the "click" event fires.
// We don't call it ourselves -- the browser does.
```

```
+--------------------------------------------------------------+
|                  EVENT LISTENER FLOW                          |
+--------------------------------------------------------------+
|                                                              |
|  addEventListener("click", callback)                         |
|        |                                                     |
|        v                                                     |
|  Browser registers the callback in its internal event table  |
|        |                                                     |
|        v                                                     |
|  User clicks the button                                      |
|        |                                                     |
|        v                                                     |
|  Browser creates a Click Event object                        |
|        |                                                     |
|        v                                                     |
|  Callback is placed in the Callback Queue                    |
|        |                                                     |
|        v                                                     |
|  Event Loop pushes callback to Call Stack (when empty)       |
|        |                                                     |
|        v                                                     |
|  Callback executes: console.log("Button clicked!")           |
|                                                              |
+--------------------------------------------------------------+
```

---

### 6. Closures in Event Listeners -- Maintaining State

One of the most powerful patterns in JavaScript is using **closures** with event listeners. The callback function "closes over" variables from its surrounding scope, allowing you to maintain state.

#### Example: Counting Button Clicks with Closure

```js
function attachClickCounter() {
  var count = 0; // This variable is in the closure

  document.getElementById("btn").addEventListener("click", function () {
    count++; // The callback closes over 'count'
    console.log("Button clicked " + count + " times");
  });
}

attachClickCounter();

// Click button: "Button clicked 1 times"
// Click button: "Button clicked 2 times"
// Click button: "Button clicked 3 times"

// HOW DOES THIS WORK?
// The callback function forms a CLOSURE over the variable 'count'.
// Even after attachClickCounter() finishes executing and is removed
// from the call stack, the callback still has access to 'count'
// because of the closure.
// Each click increments the same 'count' variable.
```

```
+--------------------------------------------------------------+
|             CLOSURE IN EVENT LISTENER                         |
+--------------------------------------------------------------+
|                                                              |
|  attachClickCounter() executes:                              |
|  +--------------------------------------------------------+  |
|  |  var count = 0;                                        |  |
|  |                                                        |  |
|  |  addEventListener("click", function callback() {       |  |
|  |    count++;   // <-- references 'count' from outer fn  |  |
|  |    console.log(count);                                 |  |
|  |  });                                                   |  |
|  |                                                        |  |
|  +--------------------------------------------------------+  |
|              |                                               |
|              v                                               |
|  attachClickCounter() finishes and is popped off the stack.  |
|  But the callback still exists (registered as event handler).|
|  The closure keeps 'count' ALIVE in memory.                  |
|                                                              |
|  Click 1: count becomes 1 --> logs "1"                       |
|  Click 2: count becomes 2 --> logs "2"                       |
|  Click 3: count becomes 3 --> logs "3"                       |
|                                                              |
|  'count' persists because the closure prevents GC from       |
|  collecting it as long as the callback exists.               |
|                                                              |
+--------------------------------------------------------------+
```

#### Alternative Without Closure (Global Variable -- Not Recommended)

```js
// BAD APPROACH: Using a global variable
var count = 0;

document.getElementById("btn").addEventListener("click", function () {
  count++;
  console.log("Button clicked " + count + " times");
});

// This works but pollutes the global scope.
// Anyone can modify 'count' from anywhere.
// The closure approach above is cleaner and more encapsulated.
```

---

### 7. Garbage Collection and Event Listeners -- Why Removal Matters

Event listeners are **heavy**. When you attach an event listener, the callback function forms a closure and holds references to all variables in its scope chain. These variables **cannot be garbage collected** as long as the event listener exists.

```
+--------------------------------------------------------------+
|          MEMORY LEAK FROM EVENT LISTENERS                     |
+--------------------------------------------------------------+
|                                                              |
|  function setup() {                                          |
|    var hugeData = new Array(1000000).fill("data");           |
|    var count = 0;                                            |
|                                                              |
|    document.getElementById("btn")                            |
|      .addEventListener("click", function() {                 |
|         count++;                                             |
|         console.log(count);                                  |
|         // This closure holds references to:                 |
|         // - count (used)                                    |
|         // - hugeData (NOT used, but still referenced!)      |
|      });                                                     |
|  }                                                           |
|                                                              |
|  setup();                                                    |
|                                                              |
|  PROBLEM:                                                    |
|  Even though 'hugeData' is never used in the callback,       |
|  the closure may keep a reference to the entire scope.       |
|  This means that massive array stays in memory               |
|  for as long as the event listener is registered.            |
|                                                              |
|  If you have many such listeners, memory adds up quickly!    |
|                                                              |
+--------------------------------------------------------------+
```

**Note on modern engines:** V8 and other modern engines are smart about this and may optimize away unreferenced variables in closures. However, it is still best practice to be explicit and remove event listeners when they are no longer needed.

#### Removing Event Listeners

```js
function handleClick() {
  console.log("Clicked!");
}

var btn = document.getElementById("btn");

// Add the event listener
btn.addEventListener("click", handleClick);

// Later, when you no longer need it:
btn.removeEventListener("click", handleClick);

// IMPORTANT: You MUST pass the same function reference.
// This will NOT work:
// btn.addEventListener("click", function() { console.log("Clicked!"); });
// btn.removeEventListener("click", function() { console.log("Clicked!"); });
// These are two DIFFERENT function objects, so removeEventListener does nothing.
```

```js
// CORRECT pattern for removable event listeners:

function setupRemovableListener() {
  var count = 0;

  function onClick() {
    count++;
    console.log("Clicked " + count + " times");

    if (count >= 5) {
      // Remove listener after 5 clicks
      document.getElementById("btn").removeEventListener("click", onClick);
      console.log("Event listener removed! No more counting.");
      // Now 'count' and 'onClick' can be garbage collected
    }
  }

  document.getElementById("btn").addEventListener("click", onClick);
}

setupRemovableListener();
// After 5 clicks, the listener is removed and memory is freed.
```

```
+--------------------------------------------------------------+
|       EVENT LISTENER LIFECYCLE & GARBAGE COLLECTION           |
+--------------------------------------------------------------+
|                                                              |
|  addEventListener()                                          |
|        |                                                     |
|        v                                                     |
|  Callback registered --> Closure created --> Variables held   |
|        |                                                     |
|        |  (listener is active, closure keeps vars in memory)  |
|        |                                                     |
|        v                                                     |
|  removeEventListener()                                       |
|        |                                                     |
|        v                                                     |
|  Callback deregistered --> Closure released --> GC can run    |
|        |                                                     |
|        v                                                     |
|  Memory freed! Variables no longer held.                     |
|                                                              |
+--------------------------------------------------------------+
```

---

### 8. Why Callbacks Can Lead to Problems (Preview of Callback Hell)

While callbacks are powerful, they have limitations. When you have many nested asynchronous operations that depend on each other, callbacks lead to deeply nested, hard-to-read code known as **"callback hell"** or the **"pyramid of doom."**

```js
// Callback Hell Example (preview -- covered in detail in Episode 19)
getUser(userId, function (user) {
  getOrders(user.id, function (orders) {
    getOrderDetails(orders[0].id, function (details) {
      getShippingInfo(details.shippingId, function (shipping) {
        console.log("Shipping info:", shipping);
        // ... and it keeps going deeper ...
      });
    });
  });
});

// Problems:
// 1. Hard to read (horizontal growth / pyramid shape)
// 2. Hard to maintain and debug
// 3. Error handling is messy (each level needs its own error handling)
// 4. Inversion of control -- you trust the outer function to call your callback
//    correctly (the right number of times, with the right arguments, etc.)
```

```
+--------------------------------------------------------------+
|                   CALLBACK HELL STRUCTURE                     |
+--------------------------------------------------------------+
|                                                              |
|  asyncOp1(function(result1) {                                |
|    asyncOp2(result1, function(result2) {                     |
|      asyncOp3(result2, function(result3) {                   |
|        asyncOp4(result3, function(result4) {                 |
|          asyncOp5(result4, function(result5) {               |
|            // We are 5 levels deep!                          |
|            // This is the "pyramid of doom"                  |
|          });                                                 |
|        });                                                   |
|      });                                                     |
|    });                                                       |
|  });                                                         |
|                                                              |
|  Solution: Promises & async/await (covered later)            |
|                                                              |
+--------------------------------------------------------------+
```

This will be covered in detail in **Episode 19** on callback hell and inversion of control.

---

## Detailed Code Examples (Basic to Tricky)

### Example 1: Basic Synchronous Callback

```js
function processArray(arr, callback) {
  var result = [];
  for (var i = 0; i < arr.length; i++) {
    result.push(callback(arr[i]));
  }
  return result;
}

var numbers = [1, 2, 3, 4, 5];

var doubled = processArray(numbers, function (num) {
  return num * 2;
});
console.log(doubled); // [2, 4, 6, 8, 10]

var squared = processArray(numbers, function (num) {
  return num * num;
});
console.log(squared); // [1, 4, 9, 16, 25]

// The callback function is synchronous here -- it executes immediately
// inside the loop, not deferred to a later time.
```

### Example 2: Asynchronous Callback with setTimeout

```js
console.log("1 - Start");

setTimeout(function () {
  console.log("2 - Inside setTimeout (0ms)");
}, 0);

console.log("3 - End");

// Output:
// "1 - Start"
// "3 - End"
// "2 - Inside setTimeout (0ms)"

// Even with 0ms delay, setTimeout is ASYNCHRONOUS.
// The callback goes through the Web API -> Callback Queue -> Event Loop.
// It only executes AFTER all synchronous code has finished.
// This is a very common interview question!
```

### Example 3: Multiple setTimeout Callbacks -- Execution Order

```js
console.log("A");

setTimeout(function () {
  console.log("B");
}, 3000);

setTimeout(function () {
  console.log("C");
}, 1000);

setTimeout(function () {
  console.log("D");
}, 0);

console.log("E");

// Output:
// "A"          (synchronous -- runs first)
// "E"          (synchronous -- runs second)
// "D"          (0ms timer -- first to complete, enters queue first)
// "C"          (1000ms timer -- enters queue next)
// "B"          (3000ms timer -- enters queue last)

// All synchronous code runs first, then callbacks in order of completion.
```

### Example 4: Event Listener with Closure -- Click Counter

```js
// HTML: <button id="clickMe">Click Me</button>

function setupCounter() {
  var count = 0;

  document.getElementById("clickMe").addEventListener("click", function () {
    count++;
    console.log("Clicked " + count + " time(s)");
  });

  // 'count' lives in the closure and persists across clicks
}

setupCounter();

// First click:  "Clicked 1 time(s)"
// Second click: "Clicked 2 time(s)"
// Third click:  "Clicked 3 time(s)"
// ...and so on

// The variable 'count' is not global. It is encapsulated inside
// the closure formed by the callback function. This is clean and safe.
```

### Example 5: Multiple Event Listeners Sharing Closure Scope

```js
// HTML:
// <button id="increment">+</button>
// <button id="decrement">-</button>
// <button id="reset">Reset</button>
// <span id="display">0</span>

function setupCounterUI() {
  var count = 0;

  function updateDisplay() {
    document.getElementById("display").textContent = count;
  }

  document.getElementById("increment").addEventListener("click", function () {
    count++;
    updateDisplay();
    console.log("Count:", count);
  });

  document.getElementById("decrement").addEventListener("click", function () {
    count--;
    updateDisplay();
    console.log("Count:", count);
  });

  document.getElementById("reset").addEventListener("click", function () {
    count = 0;
    updateDisplay();
    console.log("Count reset to:", count);
  });
}

setupCounterUI();

// All three callbacks close over the SAME 'count' variable.
// Clicking + increments, clicking - decrements, clicking Reset resets.
// This is a clean state management pattern using closures.
```

### Example 6: Tricky -- Callback Execution Context (`this`)

```js
var user = {
  name: "Avi",
  greet: function () {
    console.log("Hello, " + this.name);
  },
};

user.greet(); // "Hello, Avi" -- 'this' is 'user'

// Passing the method as a callback
setTimeout(user.greet, 1000);
// After 1s: "Hello, undefined" -- 'this' is the global object (or undefined in strict mode)!

// WHY? When you pass user.greet to setTimeout, you're passing just the function.
// The connection to the 'user' object is lost.
// setTimeout calls the function without a context, so 'this' defaults to global/undefined.

// FIX 1: Use bind
setTimeout(user.greet.bind(user), 1000); // "Hello, Avi"

// FIX 2: Wrap in an anonymous function
setTimeout(function () {
  user.greet(); // 'this' is 'user' because we call it as user.greet()
}, 1000);

// FIX 3: Use an arrow function (inherits 'this' from surrounding scope)
setTimeout(() => user.greet(), 1000); // "Hello, Avi"
```

### Example 7: Tricky -- The Classic `var` in Loop Problem with Callbacks

```js
// Classic interview question
for (var i = 1; i <= 5; i++) {
  setTimeout(function () {
    console.log(i);
  }, i * 1000);
}

// Output (one per second):
// 6
// 6
// 6
// 6
// 6

// WHY? Because 'var' is function-scoped (not block-scoped).
// By the time the callbacks execute, the loop has finished and i = 6.
// All 5 callbacks share the SAME 'i' variable, which is 6.

// FIX 1: Use 'let' (block-scoped -- creates a new 'i' for each iteration)
for (let i = 1; i <= 5; i++) {
  setTimeout(function () {
    console.log(i);
  }, i * 1000);
}
// Output: 1, 2, 3, 4, 5 (one per second)

// FIX 2: Use a closure (IIFE) to capture 'i'
for (var i = 1; i <= 5; i++) {
  (function (j) {
    setTimeout(function () {
      console.log(j);
    }, j * 1000);
  })(i);
}
// Output: 1, 2, 3, 4, 5 (one per second)
// The IIFE creates a new scope for each iteration, capturing the current value of 'i' as 'j'.
```

### Example 8: Removing Event Listeners Properly

```js
// WRONG way (common mistake):
var btn = document.getElementById("btn");

btn.addEventListener("click", function () {
  console.log("Clicked");
});

btn.removeEventListener("click", function () {
  console.log("Clicked");
});

// removeEventListener does NOTHING here!
// The two anonymous functions are different objects in memory.
// They have the same code, but they are NOT the same reference.

// RIGHT way:
function handleClick() {
  console.log("Clicked");
}

btn.addEventListener("click", handleClick);
btn.removeEventListener("click", handleClick);
// Works! Same function reference used for both add and remove.
```

### Example 9: Once-Only Event Listener

```js
// Modern approach using { once: true }
document.getElementById("btn").addEventListener(
  "click",
  function () {
    console.log("This will only fire once!");
  },
  { once: true }
);

// First click:  "This will only fire once!"
// Second click: (nothing -- listener was auto-removed)

// Manual approach (for older browsers or more control):
function onceListener(element, event, callback) {
  function handler() {
    callback();
    element.removeEventListener(event, handler);
  }
  element.addEventListener(event, handler);
}

onceListener(document.getElementById("btn"), "click", function () {
  console.log("Manual once -- fires only once!");
});
```

### Example 10: Callback with Error Handling (Node.js Convention)

```js
// Node.js convention: error-first callbacks
// The first argument of the callback is always an error (or null if no error)

function fetchData(url, callback) {
  // Simulating an async operation
  setTimeout(function () {
    var success = Math.random() > 0.3; // 70% chance of success

    if (success) {
      callback(null, { data: "Some fetched data from " + url });
    } else {
      callback(new Error("Failed to fetch data from " + url), null);
    }
  }, 1000);
}

fetchData("https://api.example.com/users", function (error, result) {
  if (error) {
    console.error("Error:", error.message);
    return;
  }
  console.log("Success:", result.data);
});

// This pattern is called "error-first callback" and is the standard
// convention in Node.js. It ensures errors are always handled first.
```

---

## Edge Cases & Gotchas

### Gotcha 1: setTimeout with 0ms is NOT Instantaneous

```js
console.log("First");

setTimeout(function () {
  console.log("Second");
}, 0);

console.log("Third");

// Output:
// "First"
// "Third"
// "Second"

// Even 0ms setTimeout goes through the Web API -> Callback Queue -> Event Loop.
// It will ALWAYS execute after all synchronous code finishes.
```

### Gotcha 2: Anonymous Functions Cannot Be Removed

```js
var btn = document.getElementById("btn");

// You CANNOT remove this later because you have no reference to it
btn.addEventListener("click", function () {
  console.log("I can never be removed!");
});

// Always use named functions if you plan to remove them later.
```

### Gotcha 3: Event Listener Callbacks Fire Asynchronously

```js
console.log("Before adding listener");

document.getElementById("btn").addEventListener("click", function () {
  console.log("Button was clicked");
});

console.log("After adding listener");

// Output (immediately):
// "Before adding listener"
// "After adding listener"

// "Button was clicked" only appears when the user actually clicks.
// Adding an event listener does NOT execute the callback immediately.
// It just registers the callback for future use.
```

### Gotcha 4: Closures Can Lead to Stale Data

```js
function createDelayedLogger() {
  var message = "Hello";

  setTimeout(function () {
    console.log(message); // Closes over 'message'
  }, 3000);

  message = "Goodbye"; // Changed BEFORE the callback fires
}

createDelayedLogger();

// Output (after 3 seconds): "Goodbye"
// NOT "Hello"!

// The closure captures the REFERENCE to the variable, not the VALUE.
// By the time the callback runs, 'message' has been changed to "Goodbye".
```

### Gotcha 5: Memory Leaks from Unremoved Event Listeners in SPAs

```js
// In Single Page Applications (SPAs), components mount and unmount.
// If you add event listeners when a component mounts but never remove
// them when it unmounts, you get memory leaks.

// BAD (memory leak in SPA):
function initComponent() {
  window.addEventListener("resize", function () {
    console.log("Resized!");
  });
}
// If initComponent runs every time a component mounts, you get
// duplicate listeners piling up!

// GOOD (cleanup on unmount):
function initComponent() {
  function onResize() {
    console.log("Resized!");
  }

  window.addEventListener("resize", onResize);

  // Return a cleanup function
  return function cleanup() {
    window.removeEventListener("resize", onResize);
  };
}

var cleanup = initComponent();
// ... later, when component unmounts:
cleanup(); // Removes the listener, prevents memory leak
```

### Gotcha 6: The `this` Keyword in Event Listeners

```js
var btn = document.getElementById("btn");

// Regular function: 'this' refers to the element the listener is attached to
btn.addEventListener("click", function () {
  console.log(this);         // <button id="btn">...</button>
  console.log(this.id);      // "btn"
  console.log(this === btn); // true
});

// Arrow function: 'this' is inherited from the enclosing scope (NOT the element)
btn.addEventListener("click", () => {
  console.log(this);         // Window object (or undefined in strict mode)
  console.log(this === btn); // false
});

// If you need 'this' to refer to the element, use a regular function.
// If you need 'this' from the surrounding scope, use an arrow function.
```

---

## Interview Questions with Model Answers

### Q1: What are Callback Functions in JavaScript?

**Model Answer:**

A callback function is a function that is passed as an argument to another function, to be executed (called back) at a later time -- either synchronously or asynchronously.

JavaScript is a synchronous, single-threaded language, meaning it executes one line of code at a time. Callbacks are the mechanism that allows JavaScript to perform **asynchronous operations** like timers, network requests, and event handling.

When we pass a function as a callback, we are saying: "Here is a function. Do your work, and when you are ready, call this function back." For example:

```js
setTimeout(function () {
  console.log("This runs after 2 seconds");
}, 2000);
```

The anonymous function is the callback. It is registered with the Timer Web API and called back after 2 seconds. Meanwhile, JavaScript continues executing other code -- it does not block.

Callbacks are the **foundation of asynchronous programming** in JS. Patterns like event listeners, AJAX calls, and Node.js I/O all rely on callbacks.

---

### Q2: How Do Event Listeners Work with Closures?

**Model Answer:**

When you attach an event listener, the callback function forms a **closure** with its surrounding scope. This means the callback retains access to variables from the outer function even after the outer function has finished executing.

This is extremely powerful because it allows us to maintain **persistent state** without using global variables. A classic example is a click counter:

```js
function attachCounter() {
  var count = 0; // This variable is enclosed in the closure

  document.getElementById("btn").addEventListener("click", function () {
    count++;
    console.log("Clicked " + count + " times");
  });
}

attachCounter();
```

After `attachCounter()` finishes, `count` would normally be garbage collected. But the event listener's callback still references `count` through its closure, so `count` stays alive in memory. Each time the button is clicked, the same `count` variable is incremented.

This is why closures and event listeners together are so powerful -- they allow **encapsulated, persistent state** without polluting the global scope.

---

### Q3: Why Should We Remove Event Listeners? What Happens If We Don't?

**Model Answer:**

Event listeners should be removed when they are no longer needed for two primary reasons:

1. **Memory leaks:** Event listener callbacks form closures, which hold references to all variables in their scope chain. As long as the listener exists, those variables **cannot be garbage collected**, even if they hold large amounts of data. Over time, especially in long-running applications like SPAs, this leads to significant memory consumption and degraded performance.

2. **Duplicate listeners:** In applications where components mount and unmount (like React or Angular), failing to remove listeners during unmount means new listeners are added each time the component remounts, leading to the callback firing multiple times per event.

To remove an event listener, use `removeEventListener` with the **same function reference**:

```js
function handleClick() { console.log("Clicked"); }

btn.addEventListener("click", handleClick);
// Later:
btn.removeEventListener("click", handleClick);
```

You cannot remove anonymous functions because there is no reference to pass to `removeEventListener`. This is why it is best practice to use named functions for event listeners you intend to remove.

---

### Q4: What is the Output of This Code and Why?

```js
console.log("A");

setTimeout(function () {
  console.log("B");
}, 0);

Promise.resolve().then(function () {
  console.log("C");
});

console.log("D");
```

**Model Answer:**

Output:
```
A
D
C
B
```

**Explanation:**

1. `"A"` is logged -- synchronous code, executes immediately.
2. `setTimeout` registers its callback with the Timer Web API (even with 0ms delay). The callback goes to the **macrotask queue** (callback queue).
3. `Promise.resolve().then(...)` registers its callback in the **microtask queue**. Microtasks have higher priority than macrotasks.
4. `"D"` is logged -- synchronous code, executes immediately.
5. The call stack is now empty. The event loop first checks the **microtask queue** -- it finds the Promise callback and executes it: `"C"` is logged.
6. The microtask queue is empty. The event loop then checks the **macrotask queue** -- it finds the setTimeout callback and executes it: `"B"` is logged.

**Key insight:** Microtasks (Promises, MutationObserver) always execute before macrotasks (setTimeout, setInterval, event callbacks) when the call stack is empty.

---

### Q5: Explain the Difference Between Synchronous and Asynchronous Callbacks.

**Model Answer:**

A **synchronous callback** is executed immediately within the function that receives it. The calling function waits for the callback to complete before moving on.

```js
var result = [1, 2, 3].map(function (x) {
  return x * 2;
});
// The callback runs synchronously for each element.
// map() does not return until all callbacks have executed.
console.log(result); // [2, 4, 6]
```

An **asynchronous callback** is not executed immediately. It is registered and called at a later time, typically when an event occurs, a timer completes, or data arrives.

```js
setTimeout(function () {
  console.log("I run later");
}, 1000);
console.log("I run first");

// Output:
// "I run first"
// "I run later" (after 1 second)
```

The key difference is **timing and blocking**:
- **Synchronous:** Blocks execution until complete. Code after it waits.
- **Asynchronous:** Does not block. Code after it runs immediately. The callback is deferred and executed via the event loop when its trigger condition is met.

Examples of synchronous callbacks: `Array.map()`, `Array.filter()`, `Array.forEach()`, `Array.reduce()`.

Examples of asynchronous callbacks: `setTimeout`, `addEventListener`, `fetch().then()`, Node.js file system operations.

---

## Key Takeaways

- A **callback function** is a function passed as an argument to another function, to be invoked later. It is the most fundamental pattern for async programming in JavaScript.
- JavaScript is **synchronous and single-threaded** -- it has one call stack and executes one thing at a time. Callbacks, combined with the **event loop** and **callback queue**, are what allow async behavior.
- **setTimeout with 0ms** does NOT execute immediately -- it still goes through the Web API, callback queue, and event loop. It always runs after all synchronous code.
- **Event listeners** use callbacks that are called by the browser when a specific event fires. The callback does NOT execute when `addEventListener` is called -- it only registers the callback.
- Event listener callbacks form **closures** with their surrounding scope, allowing persistent state management (like click counters) without global variables.
- **Event listeners are heavy on memory** because closures hold references to outer scope variables, preventing garbage collection. Always **remove event listeners** when they are no longer needed using `removeEventListener`.
- You **cannot remove anonymous functions** from event listeners. Always use **named function references** if you plan to remove the listener later.
- **Microtasks** (Promises) have higher priority than **macrotasks** (setTimeout, event callbacks) in the event loop.
- Callbacks can lead to **callback hell** (deeply nested, hard-to-read code) when multiple async operations depend on each other. This problem is addressed by **Promises** and **async/await** (covered in later episodes).
- In event listeners, `this` refers to the DOM element when using regular functions, but inherits from the enclosing scope when using arrow functions.
