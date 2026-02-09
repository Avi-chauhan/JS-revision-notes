# 05 - Debouncing in JavaScript

## Concept Summary

**Debouncing** is a programming technique that limits the rate at which a function is executed. A debounced function is only invoked **after a specified period of inactivity** -- that is, after the triggering event has stopped firing for a given delay. If the event fires again before the delay expires, the timer is **reset**, and the countdown starts over.

**Real-World Analogy -- Elevator Doors:**
Think of elevator doors. When someone walks in, the doors wait. If another person walks in right after, the doors reset their closing timer. The doors only close once nobody has entered for a few seconds. Debouncing works exactly the same way: the function (closing doors) only executes after a quiet period (no new passengers).

**One-Liner:** "Don't run this until the user has stopped doing the thing for X milliseconds."

---

## Core Concepts

### How Debouncing Works -- Step by Step

1. An event fires (e.g., user types a character).
2. A timer is started for `delay` milliseconds.
3. If the event fires **again** before the timer expires, the existing timer is **cleared** and a **new** timer is started.
4. The function only executes when the timer finally expires -- meaning the user has been inactive for the full `delay` period.

### ASCII Timeline Diagram

```
User typing "hello":

Keystrokes: h---e---l---l---o-----------------------------
            |   |   |   |   |
Timers:     [xx][xx][xx][xx][-----300ms wait-----]
                                                  |
Function:                                       fn()  <-- API call fires HERE

Each keystroke resets the timer.
fn() only fires AFTER the user stops typing for 300ms.
```

### Another Visualization

```
Time (ms):  0   100  200  300  400  500  600  700  800  900  1000  1100  1200
Events:     E    E    E    E                   E    E
Timer:      [----]                                  [----------]
            reset[----]                             reset[----------]
                 reset[----]                                         |
                      reset[----------]                            fn()
                                      |
                                    fn()

With delay = 300ms:
- Events at 0,100,200,300: each resets timer. fn() fires at 600ms (300ms after last event at 300).
- Events at 600,700: each resets timer. fn() fires at 1000ms (300ms after last event at 700).
```

---

## Use Cases

| Use Case | Why Debounce? |
|---|---|
| **Search box / autocomplete** | Wait until user stops typing before hitting the API |
| **Window resize handler** | Recalculate layout only after user finishes resizing |
| **Save button / form submit** | Prevent accidental double-submit |
| **Form validation** | Validate after user finishes typing, not on every keystroke |
| **Scroll-based search filter** | Wait for user to stop adjusting a range slider |
| **Auto-save in editors** | Save draft after user pauses writing |

---

## Code Examples

### Example 1: Basic Debounce Implementation from Scratch

```js
function debounce(fn, delay) {
  let timer;                          // Holds the timeout ID
  return function (...args) {         // Return a new function (closure)
    clearTimeout(timer);              // Cancel any previously scheduled call
    timer = setTimeout(() => {        // Schedule a new call
      fn.apply(this, args);           // Execute with correct `this` and arguments
    }, delay);
  };
}
```

**Line-by-line breakdown:**

- `let timer;` -- We declare `timer` in the closure scope. This variable persists across multiple invocations of the returned function. It holds the ID returned by `setTimeout`, which we need to cancel the pending call.

- `return function(...args)` -- We return a new function. This is the "debounced" version. `...args` captures all arguments passed to it (rest parameters).

- `clearTimeout(timer);` -- This is the **key line**. Every time the debounced function is called, we cancel the previous timer. This is what causes the "reset" behavior. If the user triggers the event rapidly, each call cancels the last one, and only the final call survives.

- `timer = setTimeout(() => { ... }, delay);` -- We set a new timer. The callback inside will only execute if `clearTimeout` is NOT called before `delay` milliseconds pass.

- `fn.apply(this, args);` -- We call the original function with:
  - `this` -- preserves the calling context (important if the debounced function is a method on an object)
  - `args` -- forwards all arguments the debounced function received

### Example 2: Why `fn.apply(this, args)` Matters

```js
const user = {
  name: "Alice",
  greet: debounce(function (greeting) {
    console.log(`${greeting}, I'm ${this.name}`);
  }, 300),
};

user.greet("Hello");
// After 300ms: "Hello, I'm Alice"

// If we used fn(...args) instead of fn.apply(this, args):
// After 300ms: "Hello, I'm undefined"   <-- `this` would be wrong!
```

**Why?** Inside `setTimeout`, `this` normally refers to `window` (or `undefined` in strict mode). Using `fn.apply(this, args)` ensures that the original `this` context (the `user` object) is preserved because the arrow function inside `setTimeout` captures `this` from the enclosing `function(...args)` scope.

### Example 3: Search Input with Debounced API Call (HTML + JS)

```html
<!DOCTYPE html>
<html>
<head>
  <title>Debounced Search</title>
</head>
<body>
  <input type="text" id="search" placeholder="Search products..." />
  <div id="results"></div>

  <script>
    function debounce(fn, delay) {
      let timer;
      return function (...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
      };
    }

    // Simulated API call
    function searchAPI(query) {
      console.log(`API call for: "${query}"`);
      // In real app: fetch(`/api/search?q=${query}`)
    }

    const debouncedSearch = debounce(searchAPI, 400);

    document.getElementById("search").addEventListener("input", (e) => {
      debouncedSearch(e.target.value);
    });

    // User types "phone" quickly:
    // Keystroke "p" -- timer starts (400ms)
    // Keystroke "h" (50ms later) -- timer RESET
    // Keystroke "o" (50ms later) -- timer RESET
    // Keystroke "n" (50ms later) -- timer RESET
    // Keystroke "e" (50ms later) -- timer RESET
    // ... 400ms of silence ...
    // API call for: "phone"     <-- Only ONE API call!
    //
    // Without debounce: 5 API calls ("p", "ph", "pho", "phon", "phone")
    // With debounce: 1 API call ("phone")
  </script>
</body>
</html>
```

### Example 4: Window Resize with Debounce

```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

function recalculateLayout() {
  console.log(`Window size: ${window.innerWidth} x ${window.innerHeight}`);
  // Expensive layout recalculations here...
}

window.addEventListener("resize", debounce(recalculateLayout, 250));

// User drags window edge to resize for 2 seconds:
// Without debounce: recalculateLayout() called ~100+ times
// With debounce (250ms): recalculateLayout() called ONCE (after user stops resizing)
```

---

## Leading vs Trailing Debounce

### Trailing Debounce (Default)

This is the standard debounce shown above. The function fires **after** the delay -- at the **trailing edge** of the event burst.

```
Events:   E---E---E---E-----------
Timer:    [xxx][xxx][xxx][--delay--]
Calls:                        fn()   <-- fires at the END
```

**Best for:** Search input, auto-save, resize end detection.

### Leading Debounce

The function fires **immediately** on the first call, then ignores all subsequent calls during the delay period. After the delay expires with no new events, the next event will fire immediately again.

```
Events:   E---E---E---E-----------E---E---------
Calls:    fn()                    fn()
Ignored:      x   x   x              x
```

**Best for:** Button clicks (respond immediately, prevent double-click), opening a modal.

### Leading Debounce Implementation

```js
function debounceLeading(fn, delay) {
  let timer;
  let isLeadingInvoked = false;

  return function (...args) {
    // If no timer is running, this is a "leading" call
    if (!isLeadingInvoked) {
      fn.apply(this, args);        // Execute immediately
      isLeadingInvoked = true;
    }

    clearTimeout(timer);           // Reset the cooldown timer
    timer = setTimeout(() => {
      isLeadingInvoked = false;    // Allow next leading call after silence
    }, delay);
  };
}

// Usage: Button that should respond instantly but not fire multiple times
const button = document.getElementById("submit-btn");
button.addEventListener(
  "click",
  debounceLeading(() => {
    console.log("Form submitted!");   // Fires on FIRST click only
  }, 1000)
);

// Rapid clicks: click-click-click-click
// Output: "Form submitted!" (only once, on the FIRST click)
// After 1 second of no clicks, the next click will fire again.
```

### Leading + Trailing Debounce

Fires on both the leading edge (first call) and the trailing edge (after the last call + delay).

```js
function debounceBoth(fn, delay) {
  let timer;
  let isLeadingInvoked = false;

  return function (...args) {
    if (!isLeadingInvoked) {
      fn.apply(this, args);         // Leading call: fire immediately
      isLeadingInvoked = true;
    }

    clearTimeout(timer);
    timer = setTimeout(() => {
      fn.apply(this, args);         // Trailing call: fire after delay
      isLeadingInvoked = false;
    }, delay);
  };
}

// Timeline:
// Events:   E---E---E---E-----------
// Calls:    fn()                fn()
//           ^(leading)         ^(trailing)
```

---

## Cancelling a Debounced Function

Sometimes you need to cancel a pending debounced call (e.g., component unmount in React, user navigates away).

```js
function debounce(fn, delay) {
  let timer;

  function debounced(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  }

  // Attach cancel method to the debounced function
  debounced.cancel = function () {
    clearTimeout(timer);
    timer = null;
  };

  return debounced;
}

// Usage
const debouncedSave = debounce(saveData, 2000);

inputField.addEventListener("input", debouncedSave);

// User navigates away -- cancel the pending save
navigationButton.addEventListener("click", () => {
  debouncedSave.cancel();   // Pending save is cancelled
  console.log("Pending save cancelled.");
});
```

---

## Lodash `_.debounce` Options

Lodash provides a production-ready debounce with additional options:

```js
import { debounce } from "lodash";

const debouncedFn = debounce(myFunction, 300, {
  leading: false,    // (default) Do NOT fire on leading edge
  trailing: true,    // (default) Fire on trailing edge
  maxWait: 1000,     // Maximum time fn can be delayed (guarantees execution)
});

// maxWait is especially useful:
// If user keeps typing non-stop for 10 seconds with delay=300:
//   - Without maxWait: fn() fires ONCE after user finally stops
//   - With maxWait=1000: fn() fires every 1000ms even while user is typing
//     (gives periodic feedback, then final call after user stops)

debouncedFn.cancel();   // Cancel pending invocation
debouncedFn.flush();    // Execute pending invocation immediately
```

### `maxWait` Visualization

```
delay = 300ms, maxWait = 1000ms

Events:   E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E---- (continuous for 3.6s)
          |          |          |          |       |
          0        1000       2000       3000    3600  3900
                    |          |          |             |
Calls:            fn()       fn()       fn()          fn()
                  ^maxWait   ^maxWait   ^maxWait      ^trailing

Without maxWait: fn() fires ONCE at 3900ms (after silence)
With maxWait=1000: fn() fires at 1000, 2000, 3000, AND 3900ms
```

---

## Debounce vs Throttle -- Brief Comparison

(Detailed throttle coverage in 06-throttling.md)

```
+-------------+----------------------------------+----------------------------------+
|             | DEBOUNCE                         | THROTTLE                         |
+-------------+----------------------------------+----------------------------------+
| When fires  | After period of INACTIVITY       | At regular INTERVALS             |
| Behavior    | Resets timer on each event       | Ignores events during cooldown   |
| Guarantees  | Fires once after events stop     | Fires at most once per interval  |
| Best for    | Search input, resize end         | Scroll handler, mousemove        |
+-------------+----------------------------------+----------------------------------+

Visual comparison with delay/limit = 300ms:

Events:     E--E--E--E--E--E--E--E--E-------------------

Debounce:                                   fn()         (ONE call, after silence)

Throttle:   fn()        fn()        fn()    fn()         (MULTIPLE calls, at intervals)
```

---

## Edge Cases & Gotchas

### Gotcha 1: Creating Debounced Functions Inside Event Handlers

```js
// WRONG -- creates a NEW debounced function on every click!
button.addEventListener("click", () => {
  const debouncedFn = debounce(saveData, 300);
  debouncedFn();   // Each click creates its own timer -- debounce is useless
});

// CORRECT -- create debounced function ONCE, outside the handler
const debouncedSave = debounce(saveData, 300);
button.addEventListener("click", () => {
  debouncedSave();   // Same debounced function, timer is properly shared
});
```

### Gotcha 2: Debounce in React Components (Creating New Instance on Re-render)

```jsx
// WRONG -- new debounced function on every render
function SearchComponent() {
  const handleSearch = debounce((query) => {
    fetchResults(query);
  }, 300);
  // handleSearch is recreated on every render!

  return <input onChange={(e) => handleSearch(e.target.value)} />;
}

// CORRECT -- useMemo or useRef to persist across renders
function SearchComponent() {
  const handleSearch = useMemo(
    () =>
      debounce((query) => {
        fetchResults(query);
      }, 300),
    [] // empty deps = created once
  );

  // Cleanup on unmount
  useEffect(() => {
    return () => handleSearch.cancel();
  }, [handleSearch]);

  return <input onChange={(e) => handleSearch(e.target.value)} />;
}
```

### Gotcha 3: `this` Context Loss with Arrow Functions

```js
const obj = {
  value: 42,
  // Using arrow function for debounced handler -- `this` is lexically bound
  // to wherever the arrow function is defined, NOT to `obj`.
  process: debounce(() => {
    console.log(this.value);   // `this` is NOT obj! It's the outer scope.
  }, 300),
};

obj.process();   // undefined (or error in strict mode)

// Fix: use a regular function
const obj2 = {
  value: 42,
  process: debounce(function () {
    console.log(this.value);   // `this` is correctly `obj2`
  }, 300),
};

obj2.process();   // 42
```

### Gotcha 4: Return Values

```js
// Debounced functions do NOT return values synchronously!
function add(a, b) {
  return a + b;
}

const debouncedAdd = debounce(add, 300);
const result = debouncedAdd(2, 3);
console.log(result);   // undefined  (NOT 5!)
// The function hasn't run yet -- it's scheduled for 300ms later.

// Solution: Use callbacks or Promises
function debounceWithPromise(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    return new Promise((resolve) => {
      timer = setTimeout(() => {
        resolve(fn.apply(this, args));
      }, delay);
    });
  };
}

const debouncedAdd2 = debounceWithPromise(add, 300);
debouncedAdd2(2, 3).then((result) => console.log(result));   // 5 (after 300ms)
```

### Gotcha 5: Memory Leaks with `setTimeout`

```js
// If a debounced function is attached to a DOM element that gets removed,
// the timer might still be running and referencing the callback and its closure.
const element = document.getElementById("search");
const debouncedHandler = debounce(heavyComputation, 500);
element.addEventListener("input", debouncedHandler);

// When removing the element:
element.removeEventListener("input", debouncedHandler);
debouncedHandler.cancel();   // IMPORTANT: cancel any pending timer!
```

---

## Interview Questions with Model Answers

### Q1: "Implement a debounce function from scratch."

**This is the #1 most commonly asked JavaScript interview question on debouncing.**

**Model Answer:**

```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  };
}

// How it works:
// 1. We use a closure to persist `timer` across calls.
// 2. On each call, we clear any existing timer (cancels pending execution).
// 3. We set a new timer for `delay` milliseconds.
// 4. fn.apply(this, args) preserves `this` context and forwards arguments.
// 5. The function only executes when `delay` ms pass without a new call.
```

**Follow-up: "Can you add leading edge support?"**

```js
function debounce(fn, delay, { leading = false } = {}) {
  let timer;
  return function (...args) {
    const isFirstCall = !timer;

    clearTimeout(timer);
    timer = setTimeout(() => {
      timer = null;
      if (!leading) fn.apply(this, args);  // trailing call
    }, delay);

    if (leading && isFirstCall) {
      fn.apply(this, args);  // leading call
    }
  };
}
```

---

### Q2: "Explain debouncing with a real-world example."

**Model Answer:**

"Debouncing is like an elevator door. The door waits 3 seconds after the last person enters before closing. If someone else enters during those 3 seconds, the timer resets.

In code, a common example is a search input. Without debouncing, typing 'phone' would trigger 5 API calls -- one for each keystroke ('p', 'ph', 'pho', 'phon', 'phone'). With debouncing at 300ms, the API call only fires once with the complete word 'phone', 300ms after the user stops typing. This dramatically reduces unnecessary API calls and server load."

---

### Q3: "What is the difference between leading and trailing debounce?"

**Model Answer:**

"In **trailing debounce** (the default), the function executes after the delay period -- at the end of the event burst. This is ideal for search inputs where you want the final complete value.

In **leading debounce**, the function executes immediately on the first trigger, then ignores all subsequent triggers during the delay period. After the delay expires with no new events, the next trigger will fire immediately again. This is ideal for button clicks where you want instant feedback but want to prevent double-clicks.

Example: A submit button with leading debounce responds instantly to the first click but ignores rapid follow-up clicks for the next 1 second."

---

### Q4: "Why do we use `fn.apply(this, args)` instead of just `fn()`?"

**Model Answer:**

"We use `fn.apply(this, args)` for two critical reasons:

1. **Preserving `this` context:** If the debounced function is used as a method on an object, we need `this` to correctly point to that object. Without `.apply(this, ...)`, `this` inside `setTimeout` would be `window` (or `undefined` in strict mode).

2. **Forwarding arguments:** The debounced wrapper receives arguments (like event objects, input values, etc.) via `...args`. We need to pass these along to the original function. `fn.apply(this, args)` achieves both -- it calls `fn` with the captured `this` and spreads `args` as individual arguments.

An alternative is `fn.call(this, ...args)` -- both work identically here."

---

### Q5: "Your debounced search input works, but users complain they have to wait too long for results when typing long queries. How do you fix this?"

**Model Answer:**

"This is the exact problem that Lodash's `maxWait` option solves. With a standard debounce of 300ms, if a user types continuously for 5 seconds, they see no results until they stop. With `maxWait`, we guarantee the function executes at least every N milliseconds, even during continuous input.

```js
const debouncedSearch = debounce(searchAPI, 300, { maxWait: 1000 });
```

This means: wait for 300ms of silence before calling, BUT if the user has been typing for 1000ms straight, call the function anyway. The user gets periodic results every second while typing, and a final result 300ms after they stop."

---

## Key Takeaways

- **Debouncing delays function execution** until a period of inactivity. If the event keeps firing, the timer keeps resetting, and the function never runs until the events stop.
- The core mechanism is **`clearTimeout` + `setTimeout`**: clear the old timer, set a new one. Only the last timer survives.
- Always use **`fn.apply(this, args)`** to preserve the calling context and forward arguments correctly.
- **Trailing debounce** (default) fires after the delay -- best for search, auto-save, and resize end detection.
- **Leading debounce** fires immediately on first call -- best for button clicks and preventing double-submit.
- The **`maxWait` option** (from Lodash) is critical for long continuous events: it guarantees periodic execution even while events keep firing.
- In React, **always memoize** your debounced functions (via `useMemo` or `useRef`) to prevent recreation on every render, and **cancel** on unmount.
- **Never create a debounced function inside an event handler** -- it creates a new instance each time, defeating the purpose.
- Debounced functions **do not return values synchronously**. If you need the return value, use a Promise-based wrapper.
- "Implement debounce from scratch" is one of the **most frequently asked JavaScript interview questions**. Know it cold.
