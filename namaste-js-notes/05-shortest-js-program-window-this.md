# Episode 5: Shortest JS Program, `window` & `this` Keyword

## Concept Summary

The shortest JavaScript program is an **empty file** -- literally zero lines of code. Yet even
for this empty file, the JavaScript engine does a remarkable amount of work behind the scenes.
It creates a **Global Execution Context (GEC)**, sets up the **global object** (`window` in
browsers, `global` in Node.js), and binds the **`this`** keyword to point at that global object.
Understanding this foundational behavior is essential because it explains how global variables
work, why `var` behaves differently from `let`/`const` at the global level, and what `this`
actually refers to in various contexts.

---

## Core Concepts

### 1. The Empty File Is a Valid Program

When the JS engine receives an empty file it still goes through its full startup sequence:

1. A **Global Execution Context** is created and pushed onto the Call Stack.
2. The **Memory Creation Phase** runs (nothing to allocate, but the phase still executes).
3. The **Code Execution Phase** runs (nothing to execute, but the phase still executes).
4. The GEC is popped off the Call Stack and the program ends.

### 2. The Global Object (`window`)

The JS engine creates a global object **before any code runs**. In a browser environment this
object is called `window`. It is a huge object containing hundreds of built-in functions and
properties such as `setTimeout`, `console`, `localStorage`, `Math`, `parseInt`, `alert`,
`fetch`, `document`, and many more.

```
+--------------------------------------------------+
|               window  (Global Object)            |
|--------------------------------------------------|
|  alert()          |  setTimeout()                |
|  console          |  setInterval()               |
|  document         |  fetch()                     |
|  localStorage     |  parseInt()                  |
|  Math             |  JSON                        |
|  navigator        |  Promise                     |
|  location         |  ... hundreds more ...       |
+--------------------------------------------------+
```

> **Key insight:** You can call `window.alert("hi")` or just `alert("hi")` -- the JS engine
> implicitly looks up properties on the global object when you omit `window.`.

### 3. `this` at the Global Level

At the global level (outside any function), `this` is bound to the global object:

```
Browser:    this === window    // true
Node.js:    this === global    // true (in CommonJS modules)
```

### 4. How `var`, `let`, and `const` Differ at Global Scope

| Declaration | Attached to `window`? | Hoisted? | Initial value during hoisting |
|-------------|----------------------|----------|-------------------------------|
| `var`       | YES                  | YES      | `undefined`                   |
| `let`       | NO                   | YES      | Temporal Dead Zone (TDZ)      |
| `const`     | NO                   | YES      | Temporal Dead Zone (TDZ)      |
| (no keyword)| YES (implicit global)| NO       | N/A -- created at assignment  |

---

## ASCII Diagram: GEC Creation for an Empty File

```
  SOURCE CODE: (empty file)
  ===========================

  STEP 1 - JS Engine starts
  +----------------------------------------------------------+
  |                   CALL STACK                              |
  |                                                          |
  |  +----------------------------------------------------+  |
  |  |        Global Execution Context (GEC)               |  |
  |  |                                                     |  |
  |  |   Memory Component        Code Component            |  |
  |  |  +------------------+   +---------------------+     |  |
  |  |  |  (nothing to     |   |  (nothing to        |     |  |
  |  |  |   allocate)      |   |   execute)          |     |  |
  |  |  +------------------+   +---------------------+     |  |
  |  +----------------------------------------------------+  |
  +----------------------------------------------------------+

  SIMULTANEOUSLY CREATED:
  +-------------------------------+
  |  Global Object  (window)      |     this ----> window
  |  - alert()                    |
  |  - console                    |
  |  - setTimeout()               |
  |  - ... built-ins ...          |
  +-------------------------------+

  STEP 2 - Memory Creation Phase
      -> Nothing to do (no variables or functions declared)

  STEP 3 - Code Execution Phase
      -> Nothing to do (no code to execute)

  STEP 4 - GEC is popped off the Call Stack. Program ends.
```

---

## ASCII Diagram: `var` vs `let` at Global Level

```
  SOURCE CODE:
      var a = 10;
      let b = 20;
      const c = 30;

  After execution:
  +-------------------------------------+
  |  Global Object  (window)            |
  |-------------------------------------|
  |  a : 10            <-- var          |
  |  alert : f()                        |
  |  console : {...}                    |
  |  ... built-ins ...                  |
  +-------------------------------------+

  +-------------------------------------+
  |  Script Scope  (separate area)      |
  |-------------------------------------|
  |  b : 20            <-- let          |
  |  c : 30            <-- const        |
  +-------------------------------------+

  window.a  --> 10       (accessible)
  window.b  --> undefined (NOT on window)
  window.c  --> undefined (NOT on window)
```

---

## Code Examples

### Example 1 -- Basic: Global Object and `this`

```javascript
// Even with no code, the engine creates `window` and binds `this`.
// But let's verify it explicitly:

console.log(window);       // Logs the massive global object
console.log(this);         // In browser global scope: same as window
console.log(this === window); // true
```

### Example 2 -- `var` Attaches to `window`

```javascript
var username = "Akshay";

// `var` at global scope becomes a property of `window`
console.log(window.username);  // "Akshay"
console.log(this.username);    // "Akshay"  (because this === window)
console.log(username);         // "Akshay"  (shorthand -- engine checks window)
```

### Example 3 -- `let` and `const` Do NOT Attach to `window`

```javascript
let framework = "React";
const language = "JavaScript";

console.log(window.framework);  // undefined  <-- NOT on window
console.log(window.language);   // undefined  <-- NOT on window

// But they ARE accessible by their names because they live
// in the Script scope (a separate memory space):
console.log(framework);         // "React"
console.log(language);          // "JavaScript"
```

### Example 4 -- Implicit Globals (No Keyword)

```javascript
function setCity() {
  // No var/let/const -- this creates an IMPLICIT global variable
  // (In strict mode this would throw a ReferenceError)
  city = "Mumbai";
}

setCity();

console.log(window.city);  // "Mumbai"  -- attached to window!
console.log(city);          // "Mumbai"
```

### Example 5 -- `this` Inside a Regular Function vs Arrow Function

```javascript
// ----- Regular function -----
function showThis() {
  console.log(this);
}
showThis();
// Non-strict mode: logs `window` (global object)
// Strict mode:     logs `undefined`

// ----- Arrow function -----
const showThisArrow = () => {
  console.log(this);
};
showThisArrow();
// Arrow functions do NOT have their own `this`.
// They inherit `this` from their enclosing lexical scope.
// At the global level, that is `window`.

// ----- Method in an object -----
const user = {
  name: "Avi",
  greet() {
    console.log(this);       // `this` refers to `user` object
    console.log(this.name);  // "Avi"
  },
  greetArrow: () => {
    console.log(this);       // `this` is `window` (inherited from global scope)
    console.log(this.name);  // undefined (window.name is usually "")
  }
};

user.greet();       // { name: "Avi", greet: f, greetArrow: f }
user.greetArrow();  // Window { ... }
```

### Example 6 -- Tricky: Overwriting `window` Properties

```javascript
// `window` already has some properties. Watch out for collisions!

var name = "Akshay";
// `window.name` is a built-in property (used for window targeting).
// Setting `var name` at global scope OVERWRITES it.

console.log(window.name);  // "Akshay"
console.log(typeof window.name); // "string"

// `window.name` always coerces values to string:
var name = 42;
console.log(window.name);  // "42"  (string, not number!)
console.log(typeof window.name); // "string" -- surprise!
```

### Example 7 -- Tricky: `this` with `setTimeout`

```javascript
const person = {
  name: "Avi",
  greet() {
    console.log("1:", this.name);  // "Avi" -- `this` is `person`

    setTimeout(function () {
      console.log("2:", this.name);
      // "" or undefined
      // Inside setTimeout callback (regular function), `this` is `window`
      // because setTimeout calls the function without any binding.
    }, 1000);

    setTimeout(() => {
      console.log("3:", this.name);
      // "Avi"
      // Arrow function inherits `this` from `greet`, which is `person`.
    }, 1000);
  }
};

person.greet();
```

---

## Edge Cases & Gotchas

### Gotcha 1: `window.name` Is Always a String

```javascript
// `window.name` is a special built-in property used for window/frame targeting.
// It automatically coerces any value to a string.

var name = 100;
console.log(name);              // "100" (string!)
console.log(typeof name);       // "string"

// Using let avoids this because it doesn't attach to window:
let name2 = 100;
console.log(name2);             // 100 (number, as expected)
console.log(typeof name2);      // "number"
```

### Gotcha 2: `this` in Strict Mode

```javascript
"use strict";

function whoAmI() {
  console.log(this);  // undefined (NOT window)
}
whoAmI();

// In strict mode, `this` inside a regular function that is called
// without an explicit context is `undefined`, not `window`.
```

### Gotcha 3: `var` Re-declaration Does Not Reset

```javascript
var x = 10;
var x;           // Re-declaration with var is allowed but does NOT reset x
console.log(x);  // 10, NOT undefined

// With let/const, re-declaration throws a SyntaxError:
// let y = 10;
// let y;  // SyntaxError: Identifier 'y' has already been declared
```

### Gotcha 4: Global `this` in Node.js Modules

```javascript
// In a Node.js module (CommonJS), the top-level `this` is NOT `global`.
// It is `module.exports` (which defaults to {}).

console.log(this === global);         // false
console.log(this === module.exports); // true

// To access the global object reliably across environments:
console.log(globalThis);  // Works in browsers, Node.js, workers, etc.
```

### Gotcha 5: `globalThis` -- The Universal Global

```javascript
// ES2020 introduced `globalThis` as a universal way to access the global object:
//   Browser  -->  globalThis === window
//   Node.js  -->  globalThis === global
//   Workers  -->  globalThis === self

console.log(globalThis);  // Works everywhere
```

---

## Interview Questions & Model Answers

### Q1: What happens when the JS engine runs an empty JavaScript file?

**Model Answer:**
Even for an empty file, the JS engine performs several steps. First, it creates a **Global
Execution Context (GEC)** and pushes it onto the Call Stack. As part of creating the GEC, the
engine also creates the **global object** -- in the browser this is `window`. The `this` keyword
is then bound to point at this global object (`this === window`). Then the Memory Creation Phase
runs (allocating nothing since there are no declarations) and the Code Execution Phase runs
(executing nothing since there is no code). Finally the GEC is popped off the Call Stack and
the program terminates. So even an empty file triggers the creation of the execution context,
the global object, and the `this` binding.

---

### Q2: Why does `var a = 10` make `a` accessible on `window`, but `let b = 20` does not?

**Model Answer:**
This is because of where the JS engine stores these variables. Variables declared with `var` at
the global scope are stored directly on the **global object** (`window`). This is a legacy
behavior from early JavaScript. Variables declared with `let` and `const`, however, are stored
in a separate memory space called the **Script scope** (visible in Chrome DevTools as "Script"
under Scope). They are still global in the sense that they are accessible anywhere in the
global scope, but they are NOT properties of the `window` object. This was an intentional design
decision in ES6 to avoid polluting the global object and to prevent accidental overwrites of
built-in `window` properties.

---

### Q3: What is the value of `this` at the global level, inside a regular function, and inside an arrow function?

**Model Answer:**
- **Global level (browser):** `this === window`. The engine binds `this` to the global object.
- **Inside a regular function (non-strict):** `this` is `window` when the function is called
  without any explicit context (e.g., `foo()`). This is called **default binding**.
- **Inside a regular function (strict mode):** `this` is `undefined`. Strict mode prevents the
  default binding to `window`.
- **Inside an arrow function:** Arrow functions do NOT have their own `this`. They **lexically
  inherit** `this` from the enclosing scope where they were defined. So if an arrow function is
  defined at the global level, `this` is `window`. If it is defined inside a method, it inherits
  `this` from that method's context.

---

### Q4: What is `globalThis` and why was it introduced?

**Model Answer:**
`globalThis` was introduced in ES2020 (ES11) as a **universal, standardized way** to access the
global object across all JavaScript environments. Before `globalThis`, accessing the global
object required environment-specific code: `window` in browsers, `global` in Node.js, and `self`
in Web Workers. This inconsistency made it hard to write truly portable JavaScript. `globalThis`
resolves this by providing a single identifier that always refers to the global object regardless
of the environment.

```javascript
console.log(globalThis === window); // true  (in browser)
console.log(globalThis === global); // true  (in Node.js REPL)
```

---

### Q5: What is the difference between `window.x`, `this.x`, and just `x` at global scope?

**Model Answer:**
At the global scope in a browser (non-strict mode), all three are essentially equivalent **if
`x` was declared with `var`:**

```javascript
var x = 42;
console.log(window.x); // 42
console.log(this.x);   // 42  (because this === window at global scope)
console.log(x);        // 42
```

However, there are subtle differences:
1. **`window.x`** -- Explicitly accesses the property `x` on the `window` object. If `x` is
   not a property of `window`, returns `undefined` (no error).
2. **`this.x`** -- Accesses `x` on whatever `this` points to. At global scope, `this === window`,
   so the effect is the same. But inside a function, `this` might point somewhere else.
3. **`x`** -- The engine uses **scope chain resolution**. It searches the current scope, then
   parent scopes, up to the global scope. If `x` was declared with `let`/`const`, the engine
   finds it in the Script scope (not on `window`). If `x` was never declared at all, it throws
   a `ReferenceError`, whereas `window.x` would just return `undefined`.

---

## Key Takeaways

1. **The shortest JS program is an empty file**, but the engine still creates a Global Execution
   Context, a global object (`window`), and binds `this` to it.

2. **`window` is the global object** in browsers, automatically created by the engine. It
   contains hundreds of built-in functions and properties. In Node.js, the equivalent is `global`.

3. **At the global level, `this === window`** in browsers (non-strict mode). Inside regular
   functions, `this` depends on how the function is called. Arrow functions inherit `this`
   lexically.

4. **`var` declarations at global scope become properties of `window`**, but `let` and `const`
   do NOT. They live in a separate Script scope.

5. **Use `globalThis`** (ES2020) for cross-environment compatibility instead of relying on
   `window` or `global` directly.

6. **Be cautious with global `var` declarations** -- they can accidentally overwrite built-in
   `window` properties like `window.name`, `window.length`, etc.

7. **Strict mode changes `this` behavior** -- inside a regular function called without context,
   `this` becomes `undefined` instead of `window`.
