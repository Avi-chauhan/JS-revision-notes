# 07 - Event Bubbling, Capturing (Trickling) in JavaScript

## Concept Summary

When an event occurs on a DOM element, it does **not** simply fire on that element and stop. Instead, the event travels through the entire DOM tree in **three distinct phases**:

1. **Capturing Phase** (also called "trickling down"): The event travels **downward** from `window` through the DOM hierarchy to the target element.
2. **Target Phase**: The event reaches the **actual element** that was interacted with.
3. **Bubbling Phase**: The event travels **upward** from the target element back to `window`.

This three-phase propagation model is defined by the **W3C DOM Event specification** and is fundamental to how all DOM events work in modern browsers.

**One-Liner:** "Events travel down (capturing), reach the target, then travel back up (bubbling). Handlers fire during the phase they are registered for."

---

## Core Concepts

### The Three Phases of Event Propagation

```
PHASE 1: CAPTURING (top-down)          PHASE 3: BUBBLING (bottom-up)
=========================              =========================

    window       (1)                       window       (9)
      |                                      ^
    document     (2)                       document     (8)
      |                                      ^
    <html>       (3)                       <html>       (7)
      |                                      ^
    <body>       (4)                       <body>       (6)
      |                                      ^
    <div>        (5) --- TARGET PHASE ---  <div>        (5)

         CAPTURING                    BUBBLING
         Goes DOWN                    Goes UP
         (window to target)           (target to window)
```

### Detailed ASCII Diagram

```
                         window
                           |
                    +--------------+
                    |   document   |
                    |  +--------+  |
                    |  |  html  |  |
                    |  | +----+ |  |
                    |  | |body| |  |
                    |  | |+--+| |  |
                    |  | ||  || |  |
   Capturing ----  |  | ||  || |  |  ---- Bubbling
   (goes DOWN)     |  | ||  || |  |       (goes UP)
        |          |  | |+--+| |  |          ^
        |          |  | +----+ |  |          |
        v          |  +--------+  |          |
                    +--------------+

  Phase 1: CAPTURING         Phase 2: TARGET        Phase 3: BUBBLING
  window --> document -->     Event arrives at       target --> body -->
  html --> body --> target    the clicked element    html --> document --> window
```

### Real-World Analogy

Think of it like a package delivery to an apartment:
- **Capturing**: The delivery person goes FROM the street INTO the building, UP the elevator, DOWN the hallway TO the apartment door (top-down).
- **Target**: The package arrives AT the apartment door.
- **Bubbling**: A notification goes back OUT from the apartment TO the hallway, DOWN the elevator, OUT the building TO the street (bottom-up).

---

## The `addEventListener` Third Parameter

By default, event handlers are registered for the **bubbling phase**. You can control this with the third parameter of `addEventListener`:

```js
// BUBBLING (default) -- handler fires as event travels UP
element.addEventListener("click", handler);                 // No 3rd param = bubbling
element.addEventListener("click", handler, false);          // false = bubbling
element.addEventListener("click", handler, { capture: false }); // Same thing

// CAPTURING -- handler fires as event travels DOWN
element.addEventListener("click", handler, true);           // true = capturing
element.addEventListener("click", handler, { capture: true });  // Same thing
```

### Options Object (Third Parameter)

The third parameter can be an options object with these properties:

```js
element.addEventListener("click", handler, {
  capture: false,    // Use capturing phase? Default: false (bubbling)
  once: true,        // Automatically remove after first invocation? Default: false
  passive: true,     // Handler will never call preventDefault()? Default: false
                     // (Improves scroll performance)
});
```

---

## Code Examples

### Example 1: Demonstrating Bubbling (Default Behavior)

```html
<div id="grandparent" style="padding: 30px; background: #ff6b6b;">
  GRANDPARENT
  <div id="parent" style="padding: 30px; background: #ffd93d;">
    PARENT
    <div id="child" style="padding: 30px; background: #6bcb77;">
      CHILD -- Click Me!
    </div>
  </div>
</div>

<script>
  const grandparent = document.getElementById("grandparent");
  const parent = document.getElementById("parent");
  const child = document.getElementById("child");

  grandparent.addEventListener("click", () => {
    console.log("Grandparent clicked (bubbling)");
  });

  parent.addEventListener("click", () => {
    console.log("Parent clicked (bubbling)");
  });

  child.addEventListener("click", () => {
    console.log("Child clicked (bubbling)");
  });

  // Click on CHILD element:
  // Output:
  //   "Child clicked (bubbling)"          <-- target first
  //   "Parent clicked (bubbling)"         <-- bubbles up
  //   "Grandparent clicked (bubbling)"    <-- bubbles up further

  // Click on PARENT element:
  // Output:
  //   "Parent clicked (bubbling)"
  //   "Grandparent clicked (bubbling)"
  // (Child handler does NOT fire -- event does not travel DOWN in bubbling)

  // Click on GRANDPARENT element:
  // Output:
  //   "Grandparent clicked (bubbling)"
  // (Only grandparent's handler fires)
</script>
```

### Example 2: Demonstrating Capturing

```html
<div id="grandparent">
  <div id="parent">
    <div id="child">Click Me!</div>
  </div>
</div>

<script>
  const grandparent = document.getElementById("grandparent");
  const parent = document.getElementById("parent");
  const child = document.getElementById("child");

  // All handlers registered for CAPTURING phase (third param = true)
  grandparent.addEventListener("click", () => {
    console.log("Grandparent (capturing)");
  }, true);   // true = capturing

  parent.addEventListener("click", () => {
    console.log("Parent (capturing)");
  }, true);

  child.addEventListener("click", () => {
    console.log("Child (capturing)");
  }, true);

  // Click on CHILD:
  // Output:
  //   "Grandparent (capturing)"    <-- fires FIRST (top-down)
  //   "Parent (capturing)"         <-- fires second
  //   "Child (capturing)"          <-- fires last (target)

  // ORDER IS REVERSED compared to bubbling!
  // Capturing: grandparent -> parent -> child  (top-down)
  // Bubbling:  child -> parent -> grandparent  (bottom-up)
</script>
```

### Example 3: Mixing Capturing and Bubbling

```html
<div id="grandparent">
  <div id="parent">
    <div id="child">Click Me!</div>
  </div>
</div>

<script>
  const gp = document.getElementById("grandparent");
  const p = document.getElementById("parent");
  const c = document.getElementById("child");

  // Grandparent: CAPTURING
  gp.addEventListener("click", () => {
    console.log("1. Grandparent (capturing)");
  }, true);

  // Parent: CAPTURING
  p.addEventListener("click", () => {
    console.log("2. Parent (capturing)");
  }, true);

  // Child: BUBBLING (default)
  c.addEventListener("click", () => {
    console.log("3. Child (bubbling/target)");
  });

  // Parent: BUBBLING
  p.addEventListener("click", () => {
    console.log("4. Parent (bubbling)");
  });

  // Grandparent: BUBBLING
  gp.addEventListener("click", () => {
    console.log("5. Grandparent (bubbling)");
  });

  // Click on CHILD:
  // Output (in exact order):
  //   "1. Grandparent (capturing)"     <-- Phase 1: Capturing down
  //   "2. Parent (capturing)"          <-- Phase 1: Capturing down
  //   "3. Child (bubbling/target)"     <-- Phase 2: Target
  //   "4. Parent (bubbling)"           <-- Phase 3: Bubbling up
  //   "5. Grandparent (bubbling)"      <-- Phase 3: Bubbling up

  // The event travels: DOWN (capturing) -> TARGET -> UP (bubbling)
  // Handlers fire in the phase they are registered for.
</script>
```

### Example 4: Multiple Handlers on the Same Element

```js
const button = document.getElementById("btn");

// Two handlers on the same element, same phase
button.addEventListener("click", () => {
  console.log("Handler A");
});

button.addEventListener("click", () => {
  console.log("Handler B");
});

// Click on button:
// Output:
//   "Handler A"
//   "Handler B"
// Handlers on the same element fire in the ORDER they were registered.
```

---

## `e.target` vs `e.currentTarget`

This is a **critically important distinction** and a frequent interview question.

```
+-------------------+--------------------------------------------------+
| Property          | Description                                      |
+-------------------+--------------------------------------------------+
| e.target          | The element that ORIGINATED the event             |
|                   | (the one the user actually clicked/interacted     |
|                   | with). Does NOT change as the event propagates.   |
+-------------------+--------------------------------------------------+
| e.currentTarget   | The element whose handler is CURRENTLY running.   |
|                   | Changes as the event bubbles/captures through     |
|                   | different elements. Always equals `this` inside   |
|                   | a regular (non-arrow) event handler.              |
+-------------------+--------------------------------------------------+
```

### Example

```html
<div id="outer">
  <button id="inner">Click Me</button>
</div>

<script>
  document.getElementById("outer").addEventListener("click", function (e) {
    console.log("e.target:", e.target.id);           // "inner"  (what was clicked)
    console.log("e.currentTarget:", e.currentTarget.id);  // "outer"  (where handler is)
    console.log("this:", this.id);                   // "outer"  (same as currentTarget)
  });

  // User clicks the BUTTON:
  // e.target       = button#inner   (the element user actually clicked)
  // e.currentTarget = div#outer     (the element the handler is attached to)
  // this            = div#outer     (same as currentTarget, with regular function)
</script>
```

### With Arrow Functions

```js
document.getElementById("outer").addEventListener("click", (e) => {
  console.log("e.target:", e.target.id);           // "inner"
  console.log("e.currentTarget:", e.currentTarget.id);  // "outer"
  console.log("this:", this);                      // window (or undefined in strict mode)
  // Arrow functions do NOT bind their own `this` -- so `this` is NOT currentTarget!
  // Always use e.currentTarget instead of `this` in arrow function handlers.
});
```

---

## Stopping Event Propagation

### `e.stopPropagation()`

Stops the event from traveling to the next element in the propagation chain. Works in **both** capturing and bubbling phases.

```html
<div id="grandparent">
  <div id="parent">
    <div id="child">Click Me!</div>
  </div>
</div>

<script>
  document.getElementById("grandparent").addEventListener("click", () => {
    console.log("Grandparent");
  });

  document.getElementById("parent").addEventListener("click", (e) => {
    console.log("Parent");
    e.stopPropagation();   // STOP! Event does not bubble past this element.
  });

  document.getElementById("child").addEventListener("click", () => {
    console.log("Child");
  });

  // Click on CHILD:
  // Output:
  //   "Child"
  //   "Parent"
  //   (Grandparent does NOT fire -- propagation was stopped at Parent)
</script>
```

### `e.stopImmediatePropagation()`

Stops propagation AND prevents any **remaining handlers on the same element** from firing.

```js
const button = document.getElementById("btn");

button.addEventListener("click", (e) => {
  console.log("Handler 1");
  e.stopImmediatePropagation();   // Stop everything
});

button.addEventListener("click", () => {
  console.log("Handler 2");      // This will NOT fire
});

document.body.addEventListener("click", () => {
  console.log("Body");           // This will NOT fire either
});

// Click on button:
// Output:
//   "Handler 1"
//   (Handler 2 and Body handler do NOT fire)
```

### Comparison Table

```
+-------------------------------+---------------------------+-----------------------------+
|                               | stopPropagation()         | stopImmediatePropagation()  |
+-------------------------------+---------------------------+-----------------------------+
| Stops event from moving to    | YES                       | YES                         |
| next element (parent/child)?  |                           |                             |
+-------------------------------+---------------------------+-----------------------------+
| Stops OTHER handlers on the   | NO (they still fire)      | YES (they are skipped)      |
| SAME element?                 |                           |                             |
+-------------------------------+---------------------------+-----------------------------+
```

### Visual Example of the Difference

```
Elements:  [BODY] > [DIV] > [BUTTON] (with handler A and handler B)

Click on BUTTON:

Without any stop:
  BUTTON handler A  -->  BUTTON handler B  -->  DIV handler  -->  BODY handler

With stopPropagation() in handler A:
  BUTTON handler A  -->  BUTTON handler B  (stops here, DIV and BODY do NOT fire)

With stopImmediatePropagation() in handler A:
  BUTTON handler A  (stops here, handler B, DIV, and BODY do NOT fire)
```

---

## Events That Do NOT Bubble

Most events bubble, but some important ones do **not**:

```
+------------------+----------------------+------------------------------------+
| Non-Bubbling     | Bubbling Alternative | Notes                              |
| Event            |                      |                                    |
+------------------+----------------------+------------------------------------+
| focus            | focusin              | Use focusin for event delegation    |
| blur             | focusout             | Use focusout for event delegation   |
| mouseenter       | mouseover            | mouseover bubbles, mouseenter not  |
| mouseleave       | mouseout             | mouseout bubbles, mouseleave not   |
| load             | (none)               | Does not bubble                    |
| unload           | (none)               | Does not bubble                    |
| scroll           | (none)               | Only bubbles on document, not      |
|                  |                      | individual elements                |
| resize           | (none)               | Only fires on window               |
+------------------+----------------------+------------------------------------+
```

### Practical Implication

```js
// This WILL NOT work with event delegation:
parentList.addEventListener("focus", (e) => {
  console.log("Focus on:", e.target);   // Never fires for child focus events!
});

// Use focusin instead (it bubbles):
parentList.addEventListener("focusin", (e) => {
  console.log("Focus on:", e.target);   // Works! focusin bubbles.
});
```

---

## Why Bubbling Is the Default

Bubbling is the default behavior (third parameter `false`) for several practical reasons:

1. **Event delegation**: The most common pattern -- attach one handler to a parent, listen for events from children. This requires bubbling. (See 08-event-delegation.md)
2. **Most common use case**: Developers typically want to handle events after they fire (bottom-up), not intercept them before they reach the target (top-down).
3. **Historical**: Early browsers implemented bubbling first (IE), and it became the standard pattern.
4. **Capturing is for interception**: Capturing is rarely needed -- it is mainly used when you need to intercept an event before it reaches the target (e.g., global click handler that conditionally prevents certain interactions).

---

## `e.preventDefault()` vs `e.stopPropagation()`

These are often confused but are **completely different**:

```
+---------------------------+--------------------------------------------------+
| Method                    | What it does                                     |
+---------------------------+--------------------------------------------------+
| e.preventDefault()        | Prevents the DEFAULT BROWSER ACTION for the      |
|                           | event (e.g., following a link, submitting a form,|
|                           | checking a checkbox). Does NOT stop propagation. |
+---------------------------+--------------------------------------------------+
| e.stopPropagation()       | Stops the event from PROPAGATING to other         |
|                           | elements. Does NOT prevent default browser action.|
+---------------------------+--------------------------------------------------+
```

```js
// Example: link click
document.getElementById("my-link").addEventListener("click", (e) => {
  e.preventDefault();      // Link will NOT navigate (default action prevented)
  // But the event STILL bubbles to parent elements!
});

document.getElementById("my-link").addEventListener("click", (e) => {
  e.stopPropagation();     // Event will NOT reach parent elements
  // But the link WILL still navigate (default action NOT prevented)
});

// To do BOTH:
document.getElementById("my-link").addEventListener("click", (e) => {
  e.preventDefault();       // No navigation
  e.stopPropagation();      // No bubbling
});
```

---

## Edge Cases & Gotchas

### Gotcha 1: Target Phase Handler Order

```js
const child = document.getElementById("child");

// Register capturing handler
child.addEventListener("click", () => console.log("Capturing"), true);

// Register bubbling handler
child.addEventListener("click", () => console.log("Bubbling"), false);

// Click on child (child IS the target element):
// Output:
//   "Capturing"
//   "Bubbling"

// At the TARGET element, handlers fire in REGISTRATION ORDER,
// regardless of capture/bubble setting. The capture/bubble distinction
// only matters for ANCESTOR elements (non-target elements).
```

### Gotcha 2: Removing Event Listeners Requires Matching Phase

```js
function handler() {
  console.log("Clicked");
}

// Added with capturing (true)
element.addEventListener("click", handler, true);

// This does NOT remove it (mismatched phase):
element.removeEventListener("click", handler, false);   // No effect!
element.removeEventListener("click", handler);           // No effect! (default is false)

// This removes it (matching phase):
element.removeEventListener("click", handler, true);     // Correctly removed
```

### Gotcha 3: `return false` Does NOT Stop Propagation in `addEventListener`

```js
// In addEventListener, `return false` does NOTHING special:
element.addEventListener("click", () => {
  return false;   // Does NOT prevent default, does NOT stop propagation
});

// It only works in inline HTML handlers (old style):
// <button onclick="return false;">Click</button>   <-- prevents default

// And in jQuery:
// $("button").on("click", () => false);   <-- prevents default AND stops propagation

// In modern JS, always use e.preventDefault() and e.stopPropagation() explicitly.
```

### Gotcha 4: Event Propagation with `e.target` in Nested Elements

```html
<div id="parent">
  <button id="btn">
    <span class="icon">X</span>
    <span class="label">Delete</span>
  </button>
</div>

<script>
  document.getElementById("parent").addEventListener("click", (e) => {
    console.log("target:", e.target);
    // If user clicks on the icon span: e.target = span.icon  (NOT button!)
    // If user clicks on the label span: e.target = span.label
    // If user clicks on button padding: e.target = button

    // PROBLEM: Checking e.target.id === "btn" may fail
    // because the user might click a CHILD of the button.

    // SOLUTION: Use .closest()
    if (e.target.closest("#btn")) {
      console.log("Button was clicked (or something inside it)");
    }
  });
</script>
```

### Gotcha 5: `stopPropagation` Can Break Third-Party Libraries

```js
// Be cautious with stopPropagation! It can silently break:
// - Analytics libraries that listen on document
// - Dropdown/modal close handlers that listen on body
// - React event system (uses delegation on root)
// - Any library that relies on event bubbling

element.addEventListener("click", (e) => {
  e.stopPropagation();   // This may break other click handlers further up!
});

// Prefer a more targeted approach:
element.addEventListener("click", (e) => {
  // Check if we should handle this, rather than blocking all propagation
  if (shouldHandle(e)) {
    doSomething();
  }
  // Let the event continue to propagate normally
});
```

---

## Interview Questions with Model Answers

### Q1: "Explain event bubbling and event capturing."

**Model Answer:**

"When a DOM event occurs, it goes through three phases:

**Capturing phase (Phase 1):** The event starts at `window` and travels down through the DOM tree -- `window`, `document`, `html`, `body`, and so on -- until it reaches the target element. Handlers registered with `addEventListener(event, handler, true)` fire during this phase.

**Target phase (Phase 2):** The event arrives at the element that was actually clicked or interacted with. All handlers on this element fire (in registration order).

**Bubbling phase (Phase 3):** The event travels back up from the target to `window`, through all ancestor elements. Handlers registered with `addEventListener(event, handler)` (or `false`) fire during this phase. This is the default.

Most developers only use bubbling because it enables event delegation -- attaching a single handler to a parent and detecting child events via `e.target`."

---

### Q2: "What is the difference between `e.target` and `e.currentTarget`?"

**Model Answer:**

"`e.target` is the element that **triggered** the event -- the actual element the user clicked on. It stays the **same** throughout the entire propagation chain.

`e.currentTarget` is the element whose **event handler is currently executing**. It **changes** as the event propagates through different elements.

For example, if I have a `div` containing a `button`, and I attach a click handler to the `div`, clicking the button gives me:
- `e.target` = the `button` (what was clicked)
- `e.currentTarget` = the `div` (where the handler lives)

In a regular (non-arrow) function handler, `this` equals `e.currentTarget`."

---

### Q3: "How do you stop an event from propagating? What is the difference between `stopPropagation` and `stopImmediatePropagation`?"

**Model Answer:**

"`e.stopPropagation()` stops the event from moving to the next element in the propagation chain. However, if there are **multiple handlers on the same element**, they will all still fire.

`e.stopImmediatePropagation()` is stronger -- it stops propagation to other elements AND prevents any **remaining handlers on the same element** from executing.

For example, if a button has two click handlers and the first calls `stopPropagation()`, both handlers fire but parent handlers do not. If the first calls `stopImmediatePropagation()`, only that first handler fires -- the second handler and all parent handlers are skipped.

A word of caution: use `stopPropagation` sparingly. It can break analytics libraries, dropdown close handlers, and framework event systems that rely on bubbling."

---

### Q4: "Which events do NOT bubble? How does this affect event delegation?"

**Model Answer:**

"Several important events do not bubble: `focus`, `blur`, `mouseenter`, `mouseleave`, `load`, `unload`, and `scroll` (on individual elements).

This affects event delegation because delegation relies on bubbling -- attaching a handler to a parent and detecting child events. If an event does not bubble, it never reaches the parent handler.

The solution is to use the **bubbling alternatives**:
- Instead of `focus`, use `focusin` (it bubbles)
- Instead of `blur`, use `focusout` (it bubbles)
- Instead of `mouseenter`, use `mouseover` (it bubbles)
- Instead of `mouseleave`, use `mouseout` (it bubbles)

These alternatives fire in the bubbling phase and work correctly with event delegation."

---

### Q5: "What is the difference between `e.preventDefault()` and `e.stopPropagation()`?"

**Model Answer:**

"They are completely different and address different concerns:

`e.preventDefault()` prevents the **browser's default action** for the event. For a link click, it prevents navigation. For a form submit, it prevents the page reload. For a checkbox click, it prevents the check/uncheck. It does NOT affect event propagation -- the event still bubbles normally.

`e.stopPropagation()` prevents the event from **traveling to other elements** in the DOM tree. It does NOT prevent the browser's default action.

You can use both together when you want to prevent the default action AND stop bubbling. For example, a custom dropdown might call both: `preventDefault()` to stop a link from navigating, and `stopPropagation()` to prevent the document-level click handler from closing the dropdown."

---

## Key Takeaways

- DOM events propagate in **three phases**: Capturing (top-down), Target, and Bubbling (bottom-up).
- **Bubbling is the default** (`addEventListener` third parameter `false` or omitted). Use `true` or `{ capture: true }` for capturing.
- **`e.target`** = the element that triggered the event (stays constant). **`e.currentTarget`** = the element whose handler is running (changes during propagation).
- **`e.stopPropagation()`** stops the event from going to the next element. **`e.stopImmediatePropagation()`** additionally stops other handlers on the same element.
- **`e.preventDefault()`** and **`e.stopPropagation()`** are unrelated: one stops the browser default action, the other stops event travel. Do not confuse them.
- Some events (**focus, blur, mouseenter, mouseleave**) do NOT bubble. Use their bubbling alternatives (**focusin, focusout, mouseover, mouseout**) for event delegation.
- At the **target element**, handlers fire in **registration order**, regardless of capturing/bubbling setting.
- Use `stopPropagation` with caution -- it can **silently break** third-party libraries, analytics, and framework event systems.
- To **remove an event listener**, the capture/bubble phase must **match** what was used when adding it.
- When using **arrow functions** as event handlers, `this` is NOT `currentTarget`. Always use **`e.currentTarget`** explicitly.
- Understanding event propagation is the **foundation** for event delegation (see 08-event-delegation.md), which is one of the most important DOM patterns.
