# Episode 6: `undefined` vs `not defined` in JavaScript

## Concept Summary

One of the most common sources of confusion for JavaScript developers is the difference between
**`undefined`** and **`not defined`**. They sound similar but are fundamentally different concepts.
`undefined` is a **real, legitimate value** that JavaScript assigns to variables during the Memory
Creation Phase of the Execution Context. It means "a variable exists but has not yet been given a
meaningful value." On the other hand, `not defined` is **not a value at all** -- it is an error
condition (`ReferenceError`) that occurs when the engine cannot find a variable declaration
anywhere in any accessible scope. Mastering this distinction is critical for understanding
hoisting, the temporal dead zone, type checking, and defensive programming in JavaScript.

---

## Core Concepts

### 1. `undefined` -- A Placeholder Value

During the **Memory Creation Phase** (the first pass of the Execution Context), the JavaScript
engine allocates memory for all variable and function declarations. Variables declared with `var`
are initialized with the special value `undefined`. This is not "nothing" or "empty" -- it is an
actual primitive value of type `"undefined"` that occupies memory.

```
  Memory Creation Phase for:   var a = 10;

  +-------------------------------+
  |   Memory (Variable Env)       |
  |-------------------------------|
  |   a : undefined               |  <-- Phase 1: allocated with `undefined`
  +-------------------------------+

  Code Execution Phase:

  +-------------------------------+
  |   Memory (Variable Env)       |
  |-------------------------------|
  |   a : 10                      |  <-- Phase 2: value assigned
  +-------------------------------+
```

### 2. `not defined` -- Variable Does Not Exist

`not defined` (or more precisely, a **ReferenceError: x is not defined**) occurs when the
JavaScript engine searches through the entire scope chain and **cannot find any declaration**
for the variable you are trying to access. The variable was never created with `var`, `let`,
`const`, `function`, or any other declaration keyword.

```
  Scope Chain Lookup for variable `z`:

  +---------------------+
  | Local Scope         |  z found?  NO
  | (current function)  |------+
  +---------------------+      |
                               v
  +---------------------+
  | Parent Scope        |  z found?  NO
  | (outer function)    |------+
  +---------------------+      |
                               v
  +---------------------+
  | Global Scope (GEC)  |  z found?  NO
  +---------------------+      |
                               v
                          ReferenceError:
                          z is not defined
```

### 3. `undefined` vs `null`

Both represent "no meaningful value", but they serve different purposes:

| Feature              | `undefined`                          | `null`                             |
|----------------------|--------------------------------------|------------------------------------|
| **Type**             | `"undefined"`                        | `"object"` (historical JS bug)     |
| **Meaning**          | Variable exists, no value assigned   | Intentional absence of value       |
| **Set by**           | JS engine (automatic)                | Developer (manual)                 |
| **Loose equality**   | `undefined == null` --> `true`       | `null == undefined` --> `true`     |
| **Strict equality**  | `undefined === null` --> `false`     | `null === undefined` --> `false`   |
| **In JSON**          | Not valid (stripped out)             | Valid (`null`)                     |
| **Default params**   | Triggers default                     | Does NOT trigger default           |
| **Arithmetic**       | `undefined + 1` --> `NaN`            | `null + 1` --> `1`                 |

### 4. The `typeof` Quirks

```
typeof undefined    -->  "undefined"     (correct and expected)
typeof null         -->  "object"        (FAMOUS BUG -- null is NOT an object)
typeof undeclared   -->  "undefined"     (does NOT throw ReferenceError!)
```

> **Why is `typeof null` equal to `"object"`?**
> This is a bug from the very first implementation of JavaScript in 1995. Internally, values
> were represented with a type tag, and the tag for objects was `0`. `null` was represented as
> the NULL pointer (`0x00`), so its type tag was also `0`, making `typeof null` return `"object"`.
> This bug was never fixed because too much existing code depends on it.

---

## ASCII Diagram: `undefined` in the Execution Context Lifecycle

```
  SOURCE CODE:
  ============
      console.log(a);   // Line 1
      var a = 7;        // Line 2
      console.log(a);   // Line 3

  ================================================================

  PHASE 1: MEMORY CREATION
  +----------------------------------------------+
  |  Global Execution Context                    |
  |  Memory Component:                           |
  |  +----------------------------------------+  |
  |  |  a  :  undefined                        |  |   <-- `var a` found,
  |  +----------------------------------------+  |       initialized with
  |                                              |       `undefined`
  +----------------------------------------------+

  PHASE 2: CODE EXECUTION
  +----------------------------------------------+
  |  Line 1: console.log(a)                      |
  |           Engine looks up `a` in memory       |
  |           Finds: a = undefined                |
  |           Output:  undefined                  |
  |----------------------------------------------|
  |  Line 2: var a = 7                            |
  |           Engine updates memory:              |
  |           a : undefined  --->  a : 7          |
  |----------------------------------------------|
  |  Line 3: console.log(a)                      |
  |           Engine looks up `a` in memory       |
  |           Finds: a = 7                        |
  |           Output:  7                          |
  +----------------------------------------------+
```

---

## ASCII Diagram: `undefined` vs `not defined` vs `null`

```
  +================================================================+
  |                   THE THREE "NOTHINGS" OF JS                   |
  +================================================================+
  |                                                                |
  |   undefined              not defined              null         |
  |   ----------             -----------              ----         |
  |                                                                |
  |   +------------+         +--------------+    +------------+    |
  |   | a: undefined|        | b: ???        |    | c: null    |    |
  |   | (exists in  |        | (DOES NOT     |    | (exists in |    |
  |   |  memory)    |        |  EXIST in     |    |  memory,   |    |
  |   |             |        |  memory at    |    |  explicitly|    |
  |   | Set by JS   |        |  all)         |    |  set by    |    |
  |   | engine      |        |               |    |  developer)|    |
  |   | automatically|       | Accessing it  |    |            |    |
  |   +------------+         | throws        |    +------------+    |
  |                          | ReferenceError|                     |
  |   typeof a               +--------------+    typeof c          |
  |   --> "undefined"                             --> "object"      |
  |                          typeof b             (famous bug!)     |
  |   a == null              --> "undefined"                        |
  |   --> true               (safe! no error)     c == undefined    |
  |                                               --> true          |
  |   a === null                                                    |
  |   --> false              c === undefined                        |
  |                          --> false                              |
  +================================================================+
```

---

## Code Examples

### Example 1 -- Basic: `undefined` During Hoisting

```javascript
// The variable `x` is hoisted and initialized with `undefined`
// during the Memory Creation Phase.

console.log(x);  // undefined  (NOT an error!)
var x = 25;
console.log(x);  // 25

// Explanation:
// Phase 1 (Memory): x = undefined
// Phase 2 (Execution):
//   Line 1 -> x is undefined -> logs undefined
//   Line 2 -> x = 25
//   Line 3 -> x is 25 -> logs 25
```

### Example 2 -- Basic: `not defined` (ReferenceError)

```javascript
// The variable `y` is never declared anywhere in the program.

console.log(y);  // ReferenceError: y is not defined

// The engine searched the entire scope chain and found NO declaration
// for `y`. This is a ReferenceError, NOT the value `undefined`.
// The program CRASHES here -- code below this line will not execute.
```

### Example 3 -- `undefined` Is a Real Value

```javascript
var a;
console.log(a);          // undefined
console.log(typeof a);   // "undefined"

// Proof that `undefined` takes up memory and is a real value:
if (a === undefined) {
  console.log("a exists in memory but has no assigned value");
  // This WILL execute
}

// You can even (though you SHOULD NOT) assign undefined explicitly:
var b = undefined;  // BAD PRACTICE -- use null instead
console.log(b);     // undefined
```

### Example 4 -- `typeof` on Undeclared Variables (Safe Check)

```javascript
// Normally, accessing an undeclared variable throws a ReferenceError.
// But `typeof` is special -- it NEVER throws for undeclared variables.

console.log(typeof neverDeclared);  // "undefined"  (no error!)

// This is useful for feature detection:
if (typeof jQuery !== "undefined") {
  // jQuery is loaded, safe to use
  console.log("jQuery version:", jQuery.fn.jquery);
}

// Alternative safe check (modern):
if (typeof window !== "undefined" && window.jQuery) {
  console.log("jQuery is available in the browser");
}
```

### Example 5 -- `undefined` vs `null` Equality

```javascript
console.log(undefined == null);    // true  (loose equality)
console.log(undefined === null);   // false (strict equality)

// Why?
// Loose equality (==) performs type coercion.
// The spec says undefined and null are "loosely equal" to each other
// and to NOTHING else.

console.log(undefined == 0);      // false
console.log(undefined == "");     // false
console.log(undefined == false);  // false
console.log(null == 0);           // false
console.log(null == "");          // false
console.log(null == false);       // false

// Only these are true:
console.log(undefined == undefined);  // true
console.log(undefined == null);       // true
console.log(null == null);            // true
```

### Example 6 -- Arithmetic with `undefined` vs `null`

```javascript
// undefined in arithmetic produces NaN:
console.log(undefined + 1);    // NaN
console.log(undefined * 5);    // NaN
console.log(undefined - 3);    // NaN
console.log(Number(undefined)); // NaN

// null in arithmetic is treated as 0:
console.log(null + 1);         // 1
console.log(null * 5);         // 0
console.log(null - 3);         // -3
console.log(Number(null));     // 0

// This is why using undefined in calculations silently corrupts data.
```

### Example 7 -- Default Parameters: `undefined` vs `null`

```javascript
function greet(name = "Guest") {
  console.log(`Hello, ${name}!`);
}

greet();            // "Hello, Guest!"       -- no argument = undefined = triggers default
greet(undefined);   // "Hello, Guest!"       -- undefined triggers default
greet(null);        // "Hello, null!"        -- null does NOT trigger default!
greet("");          // "Hello, !"            -- empty string does NOT trigger default

// KEY INSIGHT: Default parameters only activate when the value is `undefined`,
// not when it is `null`, `0`, `""`, or any other falsy value.
```

### Example 8 -- Tricky: Never Manually Assign `undefined`

```javascript
// BAD PRACTICE:
var player = { name: "Avi", score: 100 };
player.score = undefined;  // Don't do this!

// Problem 1: Hard to tell if the engine set it or you did
console.log(player.score);  // undefined -- was it intentional or a bug?

// Problem 2: JSON serialization strips undefined
console.log(JSON.stringify(player));  // {"name":"Avi"}  -- score is GONE

// GOOD PRACTICE: Use null to indicate intentional absence
player.score = null;
console.log(JSON.stringify(player));  // {"name":"Avi","score":null}  -- preserved
```

### Example 9 -- Tricky: Checking for `undefined` Safely

```javascript
// Method 1: Strict equality (preferred when variable is declared)
let config;
if (config === undefined) {
  console.log("config has no value yet");
}

// Method 2: typeof (safe for potentially undeclared variables)
if (typeof maybeExists === "undefined") {
  console.log("maybeExists is either undefined or not declared");
}

// Method 3: void operator (always produces undefined)
// `void 0` is guaranteed to return `undefined`, even if someone
// has shadowed the `undefined` identifier (possible in old JS engines)
if (config === void 0) {
  console.log("config is undefined");
}

// Method 4: Optional chaining & nullish coalescing (modern)
const value = config ?? "default";  // Uses default for null OR undefined
console.log(value);  // "default"
```

### Example 10 -- Tricky: `let`/`const` and the Temporal Dead Zone

```javascript
// `let` and `const` are hoisted but NOT initialized with `undefined`.
// They enter the "Temporal Dead Zone" (TDZ) until the declaration is reached.

console.log(a);  // undefined (var is hoisted with undefined)
// console.log(b);  // ReferenceError: Cannot access 'b' before initialization
// console.log(c);  // ReferenceError: Cannot access 'c' before initialization

var a = 1;
let b = 2;
const c = 3;

// NOTE: The error message for TDZ is different from "not defined":
//   - TDZ:         "Cannot access 'b' before initialization"
//   - Not defined: "b is not defined"
// This tells you: the engine KNOWS `b` exists (it was hoisted),
// but it won't let you access it until the declaration line.
```

---

## Edge Cases & Gotchas

### Gotcha 1: `undefined` Can Be Shadowed (Pre-ES5)

```javascript
// In older JavaScript engines (before ES5 strict mode), `undefined`
// was a writable property of the global object:

// DANGER (old engines only):
// var undefined = "oops";  // This was allowed!
// console.log(undefined);  // "oops"

// In modern engines (ES5+), `undefined` is read-only at the global scope.
// But inside a function scope you can STILL shadow it:
(function () {
  var undefined = "hacked";  // This works even in modern JS!
  console.log(undefined);    // "hacked"
})();

// This is why some libraries use `void 0` instead of `undefined` for safety.
```

### Gotcha 2: Array Holes vs `undefined`

```javascript
// Sparse arrays have "holes" -- these are NOT the same as `undefined`
const sparse = [1, , , 4];       // Two holes at index 1 and 2
const explicit = [1, undefined, undefined, 4];

console.log(sparse[1]);          // undefined (looks the same!)
console.log(explicit[1]);        // undefined

// But they behave differently with array methods:
sparse.forEach((val, i) => console.log(i, val));
// Output: 0 1, 3 4  -- SKIPS holes!

explicit.forEach((val, i) => console.log(i, val));
// Output: 0 1, 1 undefined, 2 undefined, 3 4  -- iterates all

// Check with `in` operator:
console.log(1 in sparse);        // false (hole)
console.log(1 in explicit);      // true  (has explicit undefined)
```

### Gotcha 3: Function With No Return Statement

```javascript
function doSomething() {
  // No return statement
  let x = 10 + 20;
}

const result = doSomething();
console.log(result);       // undefined
console.log(typeof result); // "undefined"

// A function without an explicit return statement returns `undefined`.
// Same as `return;` or `return undefined;`
```

### Gotcha 4: Destructuring Defaults and `undefined`

```javascript
// Destructuring defaults activate for `undefined`, not for `null`:
const { a = 10, b = 20 } = { a: undefined, b: null };

console.log(a);  // 10   -- undefined triggers the default
console.log(b);  // null -- null does NOT trigger the default

// Same rules as function default parameters.
```

### Gotcha 5: `undefined` in Boolean Context

```javascript
// `undefined` is falsy:
console.log(Boolean(undefined));  // false
console.log(!undefined);          // true
console.log(!!undefined);         // false

// `null` is also falsy:
console.log(Boolean(null));       // false

// Common pattern (but has pitfalls):
function processValue(val) {
  if (!val) {
    console.log("No value provided");
    return;
  }
  console.log("Processing:", val);
}

processValue(undefined);  // "No value provided"  (correct)
processValue(null);        // "No value provided"  (maybe correct)
processValue(0);           // "No value provided"  (BUG! 0 is a valid value)
processValue("");          // "No value provided"  (BUG! "" might be valid)

// Better: Use nullish coalescing or explicit checks
function processValueSafe(val) {
  if (val === undefined || val === null) {
    console.log("No value provided");
    return;
  }
  // OR simply: if (val == null) -- covers both undefined and null
  console.log("Processing:", val);
}
```

---

## Interview Questions & Model Answers

### Q1: What is the difference between `undefined` and `not defined` in JavaScript?

**Model Answer:**
`undefined` and `not defined` are completely different concepts:

- **`undefined`** is a primitive value and a valid JavaScript type. When the JS engine creates
  an Execution Context, during the Memory Creation Phase, all variables declared with `var` are
  allocated memory and initialized with the value `undefined`. It means "this variable exists in
  memory but has not been assigned a meaningful value yet." Accessing such a variable does NOT
  cause an error -- it simply evaluates to `undefined`.

- **`not defined`** (or more precisely, `ReferenceError: x is not defined`) is an error that
  occurs when you try to access a variable that has never been declared in any accessible scope.
  The JS engine traverses the entire scope chain and finds no declaration for the variable,
  so it throws a `ReferenceError`. This typically crashes the program unless caught in a
  try-catch block.

```javascript
var a;
console.log(a);  // undefined -- exists but no value assigned
console.log(b);  // ReferenceError: b is not defined -- never declared
```

---

### Q2: Why should you never assign `undefined` to a variable manually? What should you use instead?

**Model Answer:**
You should avoid assigning `undefined` manually because `undefined` is a value that the
JavaScript engine uses to indicate "this variable has been declared but not yet assigned."
If you manually set a variable to `undefined`, it becomes ambiguous -- you cannot tell whether
the engine set it (because no value was assigned yet) or whether the developer intentionally
set it to indicate "no value."

**Use `null` instead.** `null` is the conventional way to explicitly indicate "this variable
intentionally has no value." This makes your intent clear to other developers and to tools.
Additionally, `JSON.stringify` strips `undefined` properties from objects but preserves `null`,
which can cause data loss during serialization.

```javascript
// Bad:
let user = { name: "Avi", age: undefined };
JSON.stringify(user);  // '{"name":"Avi"}'  -- age is lost!

// Good:
let user2 = { name: "Avi", age: null };
JSON.stringify(user2); // '{"name":"Avi","age":null}'  -- age is preserved
```

---

### Q3: Explain `typeof undefined` and `typeof null`. Why does `typeof null` return `"object"`?

**Model Answer:**
`typeof undefined` returns the string `"undefined"`, which is correct and expected. The value
`undefined` is of type `"undefined"`.

`typeof null` returns the string `"object"`, which is a **well-known bug** in JavaScript that
dates back to its very first implementation in 1995. In the original implementation by Brendan
Eich, JavaScript values were stored with a type tag. Objects had a type tag of `0`. The `null`
value was represented as the null pointer (`0x00`), which also had a type tag of `0`. So when
`typeof` checked the tag, it saw `0` and returned `"object"`. This bug was proposed for a fix
in ECMAScript, but the proposal was rejected because fixing it would break an enormous amount
of existing code on the web that relied on `typeof null === "object"`.

To properly check for `null`, use strict equality instead of `typeof`:
```javascript
if (value === null) { /* value is null */ }
```

---

### Q4: What is the output of this code and why?

```javascript
console.log(a);
console.log(b);
var a = 5;
let b = 10;
```

**Model Answer:**
The output is:
- Line 1: `undefined`
- Line 2: `ReferenceError: Cannot access 'b' before initialization`

Explanation:
- `var a` is hoisted during the Memory Creation Phase and initialized with `undefined`. So when
  `console.log(a)` executes on line 1, `a` exists in memory with the value `undefined`.
- `let b` is also hoisted, but it enters the **Temporal Dead Zone (TDZ)**. Unlike `var`, `let`
  and `const` variables are NOT initialized with `undefined`. They exist in memory but are in
  an uninitialized state. Accessing them before the declaration line throws a `ReferenceError`
  with the specific message "Cannot access 'b' before initialization" (different from "b is not
  defined"). This error halts execution, so line 3 and 4 never run.

---

### Q5: What is the difference between `==` and `===` when comparing `undefined` and `null`?

**Model Answer:**
- **`undefined == null`** evaluates to **`true`**. The loose equality operator (`==`) performs
  type coercion, and according to the ECMAScript specification, `undefined` and `null` are
  defined to be "abstractly equal" to each other and to nothing else. So `undefined == null` is
  `true`, but `undefined == 0`, `undefined == ""`, and `undefined == false` are all `false`.

- **`undefined === null`** evaluates to **`false`**. The strict equality operator (`===`) does
  NOT perform type coercion. Since `undefined` (type: "undefined") and `null` (type: "object")
  are different types, strict equality returns `false`.

This distinction is practically useful. Many developers use `value == null` as a shorthand to
check for both `undefined` and `null` simultaneously:

```javascript
if (value == null) {
  // This catches BOTH undefined and null, and NOTHING else
  console.log("value is either undefined or null");
}
```

---

## Key Takeaways

1. **`undefined` is a real value** that takes up memory. The JS engine assigns it to variables
   during the Memory Creation Phase. It is NOT the same as "not defined."

2. **`not defined` means the variable was never declared** in any accessible scope. Accessing
   it throws a `ReferenceError` and crashes the program.

3. **Never assign `undefined` manually** -- use `null` instead to indicate intentional absence
   of a value. This avoids ambiguity and JSON serialization issues.

4. **`typeof null` returning `"object"` is a famous JavaScript bug** from 1995 that will never
   be fixed. Always use `=== null` to check for null.

5. **`undefined == null` is `true`** (loose), but **`undefined === null` is `false`** (strict).
   Use `value == null` as a convenient shorthand to check for both.

6. **`typeof` is safe for undeclared variables** -- it returns `"undefined"` instead of throwing
   a `ReferenceError`. Use it for feature detection.

7. **`let` and `const` in the Temporal Dead Zone** throw a different error (`Cannot access
   before initialization`) than a truly undeclared variable (`is not defined`). The engine
   knows they exist, but they are in an uninitialized state until the declaration line.
