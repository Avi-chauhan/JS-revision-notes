# 06 - Throttling in JavaScript

## Concept Summary

**Throttling** is a technique that ensures a function is called **at most once** in a specified time period, regardless of how many times the triggering event fires. Unlike debouncing (which waits for inactivity), throttling **guarantees regular, spaced-out execution** during continuous events.

**Real-World Analogy -- Machine Gun with a Rate Limiter:**
Imagine a machine gun that can only fire one bullet every 500ms, no matter how fast you pull the trigger. You pull the trigger 20 times in 2 seconds, but only 4 bullets fire (one every 500ms). Throttling works the same way: it lets the function fire at a steady, controlled rate.

**Another Analogy -- Bus Stop:**
A bus arrives every 15 minutes. It does not matter if 1 person or 50 people are waiting -- the bus runs on a fixed schedule. Throttling runs your function on a fixed schedule during continuous events.

**One-Liner:** "Run this function at most once every X milliseconds, even if the event fires 1000 times."

---

## Core Concepts

### How Throttling Works -- Step by Step

1. An event fires. Check: has enough time passed since the function last ran?
2. **YES** -- execute the function immediately and record the timestamp.
3. **NO** -- ignore this event (or queue the latest call for later).
4. Repeat for every event. The function fires at a regulated, steady pace.

### ASCII Timeline Diagram

```
Continuous scroll events (every ~50ms):

Events:   E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E-E
          |         |         |         |         |
Time:     0   100  200  300  400  500  600  700  800  900  1000

Throttle limit = 200ms:

Calls:    fn()      fn()      fn()      fn()      fn()
          ^         ^         ^         ^         ^
          |         |         |         |         |
          0        200       400       600       800

Result: From ~24 events, only 5 function calls (one every 200ms)
```

### Compared to Debounce

```
Events:     E--E--E--E--E--E--E--E--E-------------------

Debounce:                                    fn()         (ONE call after silence)

Throttle:   fn()     fn()     fn()     fn()               (Regular calls at intervals)
                                                          (possibly a trailing fn() too)
```

---

## Use Cases

| Use Case | Why Throttle? |
|---|---|
| **Scroll event handling** | Infinite scroll / lazy loading -- check position at regular intervals, not 100x/sec |
| **Mouse move tracking** | Drag-and-drop, drawing apps -- smooth but controlled updates |
| **Window resize (ongoing)** | Update UI continuously as user resizes, but at controlled rate |
| **API rate limiting** | Ensure client does not exceed server rate limits |
| **Game input handling** | Character actions fire at most once per frame/interval |
| **Analytics tracking** | Send scroll depth or engagement events at controlled intervals |
| **Button mashing** | Fire action on first click, ignore rapid subsequent clicks |

---

## Code Examples

### Example 1: Basic Throttle Implementation (Flag-Based)

```js
function throttle(fn, limit) {
  let inThrottle = false;              // Flag: are we in the cooldown period?

  return function (...args) {
    if (!inThrottle) {                 // If NOT in cooldown:
      fn.apply(this, args);            //   Execute the function
      inThrottle = true;              //   Enter cooldown
      setTimeout(() => {
        inThrottle = false;            //   Exit cooldown after `limit` ms
      }, limit);
    }
    // If inThrottle is true, we simply do nothing (ignore the event)
  };
}
```

**How it works:**
1. `inThrottle` starts as `false`.
2. First event: `inThrottle` is `false`, so `fn()` executes. `inThrottle` becomes `true`.
3. For the next `limit` milliseconds, all events are ignored because `inThrottle` is `true`.
4. After `limit` ms, `inThrottle` resets to `false`, allowing the next event to trigger `fn()`.

**Caveat:** This approach always fires on the **leading edge** (first event) but may miss the **last event**. See the trailing throttle section below.

### Example 2: Throttle Implementation (Timestamp-Based)

```js
function throttle(fn, limit) {
  let lastCall = 0;                    // Timestamp of last execution

  return function (...args) {
    const now = Date.now();            // Current timestamp
    if (now - lastCall >= limit) {     // Has enough time passed?
      lastCall = now;                  //   Update last call time
      fn.apply(this, args);            //   Execute function
    }
  };
}
```

**How it works:**
1. `lastCall` starts at `0` (epoch), so the first call always passes the check.
2. `Date.now()` gives current time in milliseconds.
3. `now - lastCall >= limit` checks if enough time has passed.
4. If yes, update `lastCall` and execute. If no, ignore.

**Advantage over flag-based:** Does not rely on `setTimeout`, uses timestamps for more precise timing. Multiple throttled functions do not stack timers.

```js
// Example usage:
const throttledFn = throttle((x) => console.log("Fired!", x), 1000);

throttledFn("a");   // t=0:    "Fired! a"   (first call, always fires)
throttledFn("b");   // t=100:  (ignored, only 100ms since last call)
throttledFn("c");   // t=500:  (ignored, only 500ms)
throttledFn("d");   // t=1000: "Fired! d"   (1000ms passed, fires!)
throttledFn("e");   // t=1100: (ignored, only 100ms since last call)
throttledFn("f");   // t=2000: "Fired! f"   (1000ms passed, fires!)
```

### Example 3: Advanced Throttle with Trailing Call

The basic throttle miss the **last event** in a burst. This version ensures the final event is captured:

```js
function throttle(fn, limit) {
  let lastCall = 0;
  let lastArgs = null;
  let lastThis = null;
  let timer = null;

  return function (...args) {
    const now = Date.now();
    const remaining = limit - (now - lastCall);

    lastArgs = args;
    lastThis = this;

    if (remaining <= 0) {
      // Enough time has passed -- execute immediately
      if (timer) {
        clearTimeout(timer);
        timer = null;
      }
      lastCall = now;
      fn.apply(this, args);
      lastArgs = null;
      lastThis = null;
    } else if (!timer) {
      // Schedule a trailing call with the remaining time
      timer = setTimeout(() => {
        lastCall = Date.now();
        timer = null;
        fn.apply(lastThis, lastArgs);
        lastArgs = null;
        lastThis = null;
      }, remaining);
    }
  };
}
```

**Why trailing matters:**

```
Events:   E---E---E---E---E
Limit:    |-----200ms-----|

Without trailing:
Calls:    fn()                    (only leading, MISSES the last event at E5)

With trailing:
Calls:    fn()              fn()  (leading + trailing, captures last event)
```

This is critical for use cases like scroll position tracking -- you want to know the **final** scroll position, not just intermediate ones.

### Example 4: Scroll Event with Throttled Handler (HTML + JS)

```html
<!DOCTYPE html>
<html>
<head>
  <title>Throttled Scroll</title>
  <style>
    body { height: 5000px; font-family: sans-serif; }
    #stats {
      position: fixed;
      top: 10px;
      right: 10px;
      background: #333;
      color: #fff;
      padding: 15px;
      border-radius: 8px;
    }
  </style>
</head>
<body>
  <h1>Scroll down to see throttle in action</h1>
  <div id="stats">
    <div>Raw events: <span id="raw-count">0</span></div>
    <div>Throttled calls: <span id="throttled-count">0</span></div>
    <div>Reduction: <span id="reduction">0</span>%</div>
  </div>

  <script>
    function throttle(fn, limit) {
      let lastCall = 0;
      return function (...args) {
        const now = Date.now();
        if (now - lastCall >= limit) {
          lastCall = now;
          fn.apply(this, args);
        }
      };
    }

    let rawCount = 0;
    let throttledCount = 0;

    // Raw handler (fires on EVERY scroll event)
    window.addEventListener("scroll", () => {
      rawCount++;
      document.getElementById("raw-count").textContent = rawCount;
      const reduction = rawCount > 0
        ? Math.round((1 - throttledCount / rawCount) * 100)
        : 0;
      document.getElementById("reduction").textContent = reduction;
    });

    // Throttled handler (fires at most once per 200ms)
    window.addEventListener(
      "scroll",
      throttle(() => {
        throttledCount++;
        document.getElementById("throttled-count").textContent = throttledCount;
        console.log(`Scroll Y: ${window.scrollY}`);
      }, 200)
    );

    // Typical result after scrolling:
    // Raw events:      350
    // Throttled calls:  18
    // Reduction:        95%
  </script>
</body>
</html>
```

### Example 5: Mousemove Tracking with Throttle

```js
function throttle(fn, limit) {
  let lastCall = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastCall >= limit) {
      lastCall = now;
      fn.apply(this, args);
    }
  };
}

const canvas = document.getElementById("drawing-canvas");

// Without throttle: mousemove fires ~60 times/sec = 60 redraws/sec
// With throttle (100ms): max 10 redraws/sec (still smooth, far less work)
canvas.addEventListener(
  "mousemove",
  throttle((e) => {
    const x = e.offsetX;
    const y = e.offsetY;
    drawCircle(x, y);
    sendCoordinatesToServer(x, y);   // Rate-limited API call
  }, 100)
);
```

---

## Debounce vs Throttle -- Comprehensive Comparison

### Comparison Table

```
+-------------+----------------------------------+----------------------------------+
|             | DEBOUNCE                         | THROTTLE                         |
+-------------+----------------------------------+----------------------------------+
| Definition  | Delays execution until after a   | Limits execution to at most once |
|             | period of INACTIVITY             | per time INTERVAL                |
+-------------+----------------------------------+----------------------------------+
| When fires  | After events STOP + delay passes | At REGULAR intervals during      |
|             |                                  | continuous events                |
+-------------+----------------------------------+----------------------------------+
| Timer       | RESETS on each new event         | Does NOT reset; runs on schedule |
| behavior    |                                  |                                  |
+-------------+----------------------------------+----------------------------------+
| Guarantees  | Function fires ONCE after the    | Function fires at a STEADY rate  |
|             | event storm ends                 | throughout the event storm       |
+-------------+----------------------------------+----------------------------------+
| # of calls  | Fewer (often just 1)             | More (regular intervals)         |
| in a burst  |                                  |                                  |
+-------------+----------------------------------+----------------------------------+
| Use cases   | - Search input / autocomplete    | - Scroll event handling          |
|             | - Window resize (end)            | - Mousemove / drag-and-drop      |
|             | - Auto-save after typing         | - API rate limiting              |
|             | - Form validation                | - Game loop input                |
|             | - Prevent double-submit          | - Analytics event tracking       |
+-------------+----------------------------------+----------------------------------+
| Analogy     | Elevator doors wait for people   | Bus arrives every 15 min         |
|             | to stop entering                 | regardless of passengers         |
+-------------+----------------------------------+----------------------------------+
```

### Visual Side-by-Side

```
Events (every 50ms for 1 second, then silence):

E E E E E E E E E E E E E E E E E E E E . . . . . . . .
|                                       |               |
0ms                                   1000ms          1300ms

DEBOUNCE (300ms delay):
Calls:                                              fn()
                                                     ^
                                            Fires ONCE, 300ms after last event

THROTTLE (300ms limit):
Calls: fn()      fn()      fn()      fn()
       ^         ^         ^         ^
       0        300       600       900
                                    Fires 4 TIMES, once every 300ms
```

### Decision Framework: When to Use Which?

```
Ask yourself: "Do I need the function to run DURING the events, or only AFTER?"

DURING the events? --> THROTTLE
  - User needs continuous feedback (scroll position, mouse coordinates)
  - You need periodic updates (progress bar, live preview)
  - Example: "Show scroll percentage as user scrolls"

AFTER the events stop? --> DEBOUNCE
  - You only care about the FINAL value (search query, form input)
  - Execution during events would be wasted work
  - Example: "Search after user stops typing"

Still unsure? Use this flowchart:

  Does the action need to happen       YES --> DEBOUNCE
  only ONCE after the user stops? ----/
       |
       NO
       |
  Does the action need to happen       YES --> THROTTLE
  at REGULAR intervals? -------------/
       |
       NO
       |
  Does the event fire excessively?     YES --> Consider either; probably THROTTLE
       |
       NO --> No optimization needed
```

---

## Edge Cases & Gotchas

### Gotcha 1: Dropping the Last Event (Basic Throttle)

```js
// Basic throttle WITHOUT trailing:
function throttle(fn, limit) {
  let inThrottle = false;
  return function (...args) {
    if (!inThrottle) {
      fn.apply(this, args);
      inThrottle = true;
      setTimeout(() => (inThrottle = false), limit);
    }
  };
}

// Problem scenario:
const throttledLog = throttle((val) => console.log(val), 1000);

throttledLog("first");    // t=0:    "first"  (fires)
throttledLog("second");   // t=200:  (ignored)
throttledLog("third");    // t=500:  (ignored)
throttledLog("LAST");     // t=800:  (ignored!)  <-- THE LAST VALUE IS LOST

// This is a problem for scroll handlers:
// The FINAL scroll position is often the most important one!
// Solution: Use a throttle with trailing call (see Example 3 above).
```

### Gotcha 2: `requestAnimationFrame` as a Throttle

```js
// For visual/UI updates, rAF is a natural throttle (~16ms = 60fps)
let ticking = false;

window.addEventListener("scroll", () => {
  if (!ticking) {
    requestAnimationFrame(() => {
      updateScrollProgress(window.scrollY);
      ticking = false;
    });
    ticking = true;
  }
});

// This is effectively a throttle synced to the browser's paint cycle.
// Advantage: Always fires before the next repaint, ensuring smooth visuals.
// Caveat: Interval is not configurable (always ~16ms for a 60fps display).
```

### Gotcha 3: Throttle in React -- Same Pitfall as Debounce

```jsx
// WRONG -- new throttled function on every render
function InfiniteScroll() {
  const handleScroll = throttle(() => {
    checkIfNearBottom();
  }, 300);
  // handleScroll is recreated on every render!

  useEffect(() => {
    window.addEventListener("scroll", handleScroll);
    return () => window.removeEventListener("scroll", handleScroll);
  });   // No deps array = runs every render!

  return <div>...</div>;
}

// CORRECT:
function InfiniteScroll() {
  const handleScroll = useMemo(
    () => throttle(() => checkIfNearBottom(), 300),
    []
  );

  useEffect(() => {
    window.addEventListener("scroll", handleScroll);
    return () => {
      window.removeEventListener("scroll", handleScroll);
      handleScroll.cancel?.();   // If using lodash throttle
    };
  }, [handleScroll]);

  return <div>...</div>;
}
```

### Gotcha 4: Throttle Limit Too Aggressive

```js
// Too aggressive -- function barely fires
const throttledHandler = throttle(updateUI, 5000);   // 5 seconds!
// User scrolls for 3 seconds: only 1 call. UI feels frozen.

// Too lenient -- no real benefit
const throttledHandler2 = throttle(updateUI, 10);    // 10ms
// Basically no throttling. Still fires ~100 times/sec.

// Sweet spots:
// Scroll events:    100-300ms
// Mousemove:         50-100ms
// Resize:           100-250ms
// API calls:        500-2000ms
// Analytics:       1000-5000ms
```

### Gotcha 5: Throttle Does Not Batch

```js
// Throttle does NOT aggregate or batch events. It picks ONE and drops the rest.

let clicks = 0;
const throttledCount = throttle(() => {
  clicks++;
  console.log(`Click count: ${clicks}`);
}, 1000);

// User clicks 10 times in 1 second:
// Output: "Click count: 1"    (just ONE call, not 10)
//
// If you need to COUNT all events, do NOT use throttle.
// Instead, count in the raw handler and throttle only the DISPLAY update.

let totalClicks = 0;

button.addEventListener("click", () => {
  totalClicks++;                   // Always count
  throttledDisplayUpdate();        // Throttle only the UI update
});

const throttledDisplayUpdate = throttle(() => {
  display.textContent = `Clicks: ${totalClicks}`;
}, 200);
```

---

## Implementing Cancel on Throttle

```js
function throttle(fn, limit) {
  let lastCall = 0;
  let timer = null;

  function throttled(...args) {
    const now = Date.now();
    const remaining = limit - (now - lastCall);

    if (remaining <= 0) {
      if (timer) {
        clearTimeout(timer);
        timer = null;
      }
      lastCall = now;
      fn.apply(this, args);
    } else if (!timer) {
      timer = setTimeout(() => {
        lastCall = Date.now();
        timer = null;
        fn.apply(this, args);
      }, remaining);
    }
  }

  throttled.cancel = function () {
    clearTimeout(timer);
    timer = null;
    lastCall = 0;
  };

  return throttled;
}

// Usage:
const throttledScroll = throttle(handleScroll, 200);
window.addEventListener("scroll", throttledScroll);

// On cleanup (e.g., component unmount or page navigation):
window.removeEventListener("scroll", throttledScroll);
throttledScroll.cancel();
```

---

## Lodash `_.throttle`

```js
import { throttle } from "lodash";

const throttledFn = throttle(myFunction, 300, {
  leading: true,     // (default) Fire on leading edge
  trailing: true,    // (default) Fire on trailing edge
});

// Options:
// { leading: true, trailing: true }   -- Default. Fires at start AND end.
// { leading: true, trailing: false }  -- Fire only at start. Miss last event.
// { leading: false, trailing: true }  -- Fire only at end. First event delayed.

throttledFn.cancel();   // Cancel any pending trailing call
throttledFn.flush();    // Execute pending trailing call immediately
```

---

## Interview Questions with Model Answers

### Q1: "Implement a throttle function from scratch."

**Model Answer:**

```js
function throttle(fn, limit) {
  let lastCall = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastCall >= limit) {
      lastCall = now;
      fn.apply(this, args);
    }
  };
}

// Explanation:
// 1. `lastCall` tracks when the function was last executed (starts at 0).
// 2. On each call, we check if `limit` ms have passed since `lastCall`.
// 3. If yes: execute and update `lastCall`.
// 4. If no: ignore the call entirely.
// 5. fn.apply(this, args) preserves context and forwards arguments.
//
// This is the timestamp-based approach. An alternative uses a boolean flag
// and setTimeout (see flag-based approach above). Both are acceptable
// interview answers, but the timestamp approach is more precise.
```

**Follow-up: "Your throttle drops the last event. How do you fix that?"**

```js
function throttle(fn, limit) {
  let lastCall = 0;
  let timer = null;

  return function (...args) {
    const now = Date.now();
    const remaining = limit - (now - lastCall);

    if (remaining <= 0) {
      clearTimeout(timer);
      timer = null;
      lastCall = now;
      fn.apply(this, args);
    } else if (!timer) {
      // Schedule a trailing call to capture the last event
      timer = setTimeout(() => {
        lastCall = Date.now();
        timer = null;
        fn.apply(this, args);
      }, remaining);
    }
  };
}
```

---

### Q2: "What's the difference between debounce and throttle?"

**Model Answer:**

"Both are techniques to control how often a function executes in response to frequent events, but they work differently:

**Debounce** waits for a period of **inactivity**. Every time the event fires, the timer resets. The function only runs after the events stop for the full delay. It is like an elevator door that resets its closing timer every time someone enters.

**Throttle** runs the function at **regular intervals** during continuous events. It does not reset -- it fires on a fixed schedule. It is like a bus that arrives every 15 minutes regardless of how many passengers are waiting.

Use **debounce** when you care about the final value after the events stop (search input, form validation). Use **throttle** when you need periodic updates during the events (scroll position, mouse tracking, game input)."

---

### Q3: "You are building an infinite scroll feature. Would you use debounce or throttle? Why?"

**Model Answer:**

"I would use **throttle** for infinite scroll. Here is why:

With debounce, the scroll handler would only fire **after the user stops scrolling**. If the user scrolls slowly and continuously, the function would never fire, and new content would never load. The user would see a blank space and think the page is broken.

With throttle (say, 200ms), the function fires every 200ms while the user is scrolling. This means we regularly check the scroll position and can trigger loading new content when the user is near the bottom -- even while they are still scrolling. The experience feels smooth and responsive.

I would use throttle with trailing enabled to ensure we also capture the final scroll position when the user stops."

---

### Q4: "Can you throttle using `requestAnimationFrame`? When would you?"

**Model Answer:**

"Yes. `requestAnimationFrame` (rAF) is a built-in way to throttle to the browser's refresh rate (usually 60fps, or ~16.7ms per frame). It is ideal for **visual updates** because it synchronizes with the browser's paint cycle.

```js
let ticking = false;
element.addEventListener('scroll', () => {
  if (!ticking) {
    requestAnimationFrame(() => {
      updateVisuals();
      ticking = false;
    });
    ticking = true;
  }
});
```

I would use rAF throttling for animations, scroll-linked visual effects, and canvas drawing. For non-visual work like API calls or analytics, I would use a standard throttle with a configurable interval."

---

### Q5: "Why might a throttled function still cause performance issues?"

**Model Answer:**

"A throttled function can still cause issues if:

1. **The throttled function itself is too expensive.** If a single execution takes 200ms and you throttle to 100ms intervals, you are spending more time executing than you are saving. Solution: optimize the function itself or increase the throttle interval.

2. **The throttle interval is too short.** Throttling at 10ms is essentially no throttling -- the function still fires 100 times per second. Choose appropriate intervals for the use case.

3. **Layout thrashing inside the throttled function.** If the function reads and writes DOM properties alternately, the browser cannot batch operations. Solution: batch all reads first, then all writes, or use `requestAnimationFrame`.

4. **Synchronous heavy computation.** The main thread is still blocked during each throttled execution. Solution: move heavy work to a Web Worker."

---

## Key Takeaways

- **Throttling ensures a function fires at most once per interval**, guaranteeing regular, spaced-out execution during continuous events.
- Two common implementations: **flag-based** (using `setTimeout` + boolean) and **timestamp-based** (using `Date.now()`). Both are valid interview answers; timestamps are more precise.
- The **basic throttle drops the last event** in a burst. Use a **trailing call** (schedule the remainder with `setTimeout`) to capture the final event -- this is critical for scroll and resize handlers.
- **Debounce waits for inactivity; throttle runs on a schedule.** Use debounce for "fire after done" (search input) and throttle for "fire regularly during" (scroll, mousemove).
- For **visual/UI updates**, `requestAnimationFrame` is a natural throttle synced to the browser's paint cycle (~60fps).
- In React, **memoize** throttled functions with `useMemo` or `useRef` and **cancel** them on unmount.
- **Choose appropriate intervals:** scroll/mousemove: 100-300ms, API calls: 500-2000ms, analytics: 1000-5000ms.  Too short = no benefit; too long = laggy UX.
- Throttle does **not batch or count** events. If you need to count all events, count in the raw handler and throttle only the processing/display.
- Lodash `_.throttle` offers `leading`, `trailing`, `.cancel()`, and `.flush()` for production use.
- "Implement throttle from scratch" and "explain debounce vs throttle" are **top-tier interview questions**. Practice both implementations until you can write them from memory.
