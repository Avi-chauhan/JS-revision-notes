# Episode 9: Block Scope and Shadowing in JavaScript

## Concept Summary

A **block** in JavaScript is a compound statement defined by curly braces `{}`. It groups multiple statements into one unit so they can be used where JavaScript expects a single statement (like after `if`, `for`, `while`, etc.). **Block scope** refers to the accessibility of variables declared inside a block -- `let` and `const` variables are confined to their block, while `var` ignores block boundaries entirely. **Shadowing** occurs when a variable declared in an inner scope has the same name as a variable in an outer scope, effectively "hiding" the outer variable within that inner scope. JavaScript has rules about which combinations of shadowing are legal and which are not.

---

## Core Concepts

### 1. What Is a Block?

A block is simply a pair of curly braces `{}` with zero or more statements inside. Blocks are used everywhere in JavaScript:

```javascript
// Standalone block (rarely used, but valid)
{
    // statements
}

// Block with if
if (true) {
    // this is a block
}

// Block with for
for (let i = 0; i < 5; i++) {
    // this is a block
}

// Block with while
while (condition) {
    // this is a block
}

// Function body is also a block (but it creates function scope, not just block scope)
function greet() {
    // this is a block AND a function scope
}
```

**Why do we need blocks?** JavaScript syntax sometimes requires a single statement. For example, `if (condition) statement;` expects one statement. A block allows us to group multiple statements into one:

```javascript
// Without block -- only the first statement is part of the if
if (true)
    console.log("This runs if true");
    console.log("This ALWAYS runs -- it's not part of the if!");

// With block -- both statements are part of the if
if (true) {
    console.log("This runs if true");
    console.log("This also runs only if true");
}
```

### 2. Block Scope: How `let`, `const`, and `var` Behave Inside Blocks

When the JavaScript engine encounters a block, it creates a **new scope** for `let` and `const` variables declared inside that block. `var` variables, however, are **not** block-scoped -- they belong to the nearest function scope (or global scope).

```
+------------------------------------------------------------------+
|                       GLOBAL SCOPE                               |
|                                                                  |
|  var a = 10;   // Stored in Global scope                        |
|  let b = 20;   // Stored in Script scope                        |
|  const c = 30; // Stored in Script scope                        |
|                                                                  |
|  +------------------------------------------------------------+  |
|  |                    BLOCK SCOPE { }                          |  |
|  |                                                            |  |
|  |  var x = 100;   // NOT block-scoped!                       |  |
|  |                  // Goes to Global scope (leaks out)       |  |
|  |                                                            |  |
|  |  let y = 200;   // Block-scoped                            |  |
|  |                  // Stored in this Block's scope            |  |
|  |                  // NOT accessible outside this block       |  |
|  |                                                            |  |
|  |  const z = 300; // Block-scoped                            |  |
|  |                  // Stored in this Block's scope            |  |
|  |                  // NOT accessible outside this block       |  |
|  +------------------------------------------------------------+  |
|                                                                  |
|  console.log(x);  // 100  (var leaked out of the block)         |
|  console.log(y);  // ReferenceError (y is block-scoped)         |
|  console.log(z);  // ReferenceError (z is block-scoped)         |
|                                                                  |
+------------------------------------------------------------------+
```

### 3. Memory Allocation Visualization

When the engine enters a block, here is what happens in memory (visible in browser DevTools):

```
BEFORE entering the block:
===========================

  Global Scope:         Script Scope:
  +-----------+         +-----------+
  | a = 10    |         | b = 20    |
  +-----------+         | c = 30    |
                        +-----------+


INSIDE the block { var x = 100; let y = 200; const z = 300; }:
===============================================================

  Global Scope:         Script Scope:         Block Scope:
  +-----------+         +-----------+         +-----------+
  | a = 10    |         | b = 20    |         | y = 200   |
  | x = 100   | <--+    | c = 30    |         | z = 300   |
  +-----------+    |    +-----------+         +-----------+
                   |
                   +--- var x gets stored in Global, NOT in Block!


AFTER the block ends:
======================

  Global Scope:         Script Scope:         Block Scope:
  +-----------+         +-----------+         (DESTROYED)
  | a = 10    |         | b = 20    |         y and z are
  | x = 100   |         | c = 30    |         no longer
  +-----------+         +-----------+         accessible
```

When the block finishes executing, the Block Scope is destroyed. Any `let` and `const` variables in that scope become inaccessible. But `var x` was never in the Block Scope to begin with -- it was always in the Global Scope, so it persists.

### 4. What Is Shadowing?

**Shadowing** occurs when a variable declared in an inner scope has the **same name** as a variable in an outer scope. The inner variable "shadows" (hides) the outer one within the inner scope.

```
+----------------------------------------------+
|  OUTER SCOPE                                 |
|                                              |
|  let x = "outer";                            |
|                                              |
|  +----------------------------------------+  |
|  |  INNER BLOCK                           |  |
|  |                                        |  |
|  |  let x = "inner";   <-- shadows the   |  |
|  |                          outer x       |  |
|  |                                        |  |
|  |  console.log(x);    // "inner"         |  |
|  |  (the outer x is hidden/shadowed)      |  |
|  +----------------------------------------+  |
|                                              |
|  console.log(x);  // "outer"                |
|  (the outer x is untouched)                  |
|                                              |
+----------------------------------------------+
```

The key insight: with `let` and `const`, shadowing creates a **completely separate variable** in the inner scope. The outer variable is untouched. This is because `let`/`const` are block-scoped, so the inner declaration lives in its own Block Scope.

### 5. Shadowing with `var` -- A Dangerous Difference

When you shadow a `var` with another `var`, something different (and potentially surprising) happens. Because `var` is not block-scoped, both the outer and inner `var` declarations refer to the **same variable** in the same scope (global or function scope). So the inner "shadow" actually **modifies** the outer variable.

```
+----------------------------------------------+
|  GLOBAL SCOPE                                |
|                                              |
|  var x = "outer";                            |
|  (x lives in Global scope)                   |
|                                              |
|  +----------------------------------------+  |
|  |  BLOCK { }                             |  |
|  |                                        |  |
|  |  var x = "inner";                      |  |
|  |  (var is NOT block-scoped, so this     |  |
|  |   is the SAME x as the outer one!)     |  |
|  |                                        |  |
|  |  Both point to the same memory:        |  |
|  |  Global scope: x = "inner"             |  |
|  +----------------------------------------+  |
|                                              |
|  console.log(x);  // "inner"                |
|  (the outer x was MODIFIED, not shadowed!)   |
|                                              |
+----------------------------------------------+
```

### 6. Illegal Shadowing

JavaScript does **not** allow all combinations of shadowing. There is one specific rule:

> **You cannot shadow a `let` (or `const`) variable with a `var` declaration in an inner block.**

This is because `var` would "leak out" of the block and clash with the `let`/`const` variable in the outer scope, which cannot be re-declared.

```
LEGAL vs ILLEGAL SHADOWING
============================

  LEGAL: let shadows var          ILLEGAL: var shadows let
  +---------------------+        +---------------------+
  | var x = 10;         |        | let x = 10;         |
  | {                   |        | {                   |
  |   let x = 20; // OK |        |   var x = 20; // !! |
  | }                   |        | }    SyntaxError     |
  +---------------------+        +---------------------+

  LEGAL: let shadows let          LEGAL: var shadows var
  +---------------------+        +---------------------+
  | let x = 10;         |        | var x = 10;         |
  | {                   |        | {                   |
  |   let x = 20; // OK |        |   var x = 20; // OK |
  | }                   |        | }  (same variable)  |
  +---------------------+        +---------------------+

  LEGAL: const shadows let        LEGAL: let shadows const
  +---------------------+        +---------------------+
  | let x = 10;         |        | const x = 10;       |
  | {                   |        | {                   |
  |   const x = 20; //OK|        |   let x = 20; // OK |
  | }                   |        | }                   |
  +---------------------+        +---------------------+
```

**However**, using `var` to shadow `let` inside a **function** is legal, because the function creates its own scope boundary:

```javascript
let x = 10;
function foo() {
    var x = 20; // LEGAL -- function scope is a separate boundary
    console.log(x); // 20
}
foo();
console.log(x); // 10
```

The `var` inside the function does not leak out of the function, so it does not conflict with the outer `let`.

---

## Code Examples

### Example 1: `var` Leaks Out of Blocks

```javascript
{
    var a = 10;
    let b = 20;
    const c = 30;

    console.log(a); // 10
    console.log(b); // 20
    console.log(c); // 30
}

console.log(a); // 10  (var leaked out of the block)
console.log(b); // ReferenceError: b is not defined
console.log(c); // ReferenceError: c is not defined (but this line never runs due to the error above)
```

**Explanation**: `var a` is not block-scoped, so it exists in the global scope even after the block ends. `let b` and `const c` are block-scoped, so they are destroyed when the block ends.

### Example 2: Block Scope with `if` Statements

```javascript
let x = "global";

if (true) {
    let x = "inside if";
    console.log(x); // "inside if"
}

console.log(x); // "global"
```

**Explanation**: The `let x = "inside if"` creates a new block-scoped variable inside the `if` block. It shadows the outer `x` within the block, but the outer `x` remains unchanged.

### Example 3: `var` Shadowing Modifies the Outer Variable

```javascript
var x = "outer";
console.log(x); // "outer"

{
    var x = "inner"; // This is the SAME variable as the outer x
    console.log(x);  // "inner"
}

console.log(x); // "inner"  (the outer x was modified!)
```

**Explanation**: Since `var` is not block-scoped, the `var x = "inner"` inside the block is not creating a new variable. It is reassigning the same `x` that was declared outside the block. Both `var x` declarations refer to the same variable in the global scope.

### Example 4: `let` Shadowing Creates a Separate Variable

```javascript
let x = "outer";
console.log(x); // "outer"

{
    let x = "inner"; // This is a DIFFERENT variable (block-scoped)
    console.log(x);  // "inner"
}

console.log(x); // "outer"  (the outer x is untouched)
```

**Explanation**: The `let x = "inner"` inside the block creates a completely new variable in the block's scope. The outer `x` is shadowed inside the block, but once the block ends, the inner `x` is destroyed and the outer `x` is accessible again with its original value.

### Example 5: Illegal Shadowing -- `var` Cannot Shadow `let`

```javascript
let a = 10;

{
    var a = 20; // SyntaxError: Identifier 'a' has already been declared
}
```

**Explanation**: `var a = 20` inside the block tries to declare `a` in the global/function scope (because `var` ignores block boundaries). But `let a = 10` already exists in the Script scope at the same level. Since `let` does not allow re-declaration, this is a `SyntaxError`. The `var` effectively tries to "cross the boundary" into a scope where `a` is already declared with `let`.

### Example 6: Legal -- `let` Can Shadow `var`

```javascript
var a = 10;

{
    let a = 20; // Perfectly fine
    console.log(a); // 20
}

console.log(a); // 10
```

**Explanation**: `let a = 20` creates a new block-scoped variable that shadows the outer `var a`. This is legal because `let` stays within its block and does not interfere with the `var` in the outer scope.

### Example 7: Illegal Shadowing Does Not Apply Inside Functions

```javascript
let x = 100;

function foo() {
    var x = 200; // LEGAL -- function creates a new scope boundary
    console.log(x); // 200
}

foo();
console.log(x); // 100
```

**Explanation**: Even though we are using `var` to shadow a `let`, this is legal because the `var` is inside a **function**. A function creates its own scope boundary, and `var` is function-scoped, so `var x` is confined to the function and does not conflict with the outer `let x`.

### Example 8: Nested Blocks and Multiple Levels of Shadowing

```javascript
let x = "level 0";

{
    let x = "level 1";
    console.log(x); // "level 1"

    {
        let x = "level 2";
        console.log(x); // "level 2"

        {
            let x = "level 3";
            console.log(x); // "level 3"
        }

        console.log(x); // "level 2"
    }

    console.log(x); // "level 1"
}

console.log(x); // "level 0"
```

**Explanation**: Each block creates its own scope with its own `x`. The innermost scope's `x` shadows all outer scopes' `x` variables. As blocks close, the inner `x` is destroyed and the next outer `x` becomes visible again. Each `x` is a completely independent variable.

### Example 9: Shadowing with `const`

```javascript
const x = 10;
console.log(x); // 10

{
    const x = 20; // Legal -- new block-scoped variable
    console.log(x); // 20

    // x = 30; // TypeError: Assignment to constant variable (inner x)
}

console.log(x); // 10  (outer x is untouched)
// x = 40;     // TypeError: Assignment to constant variable (outer x)
```

**Explanation**: `const` follows the same block-scoping and shadowing rules as `let`. The inner `const x = 20` creates a new variable in the block scope, leaving the outer `const x = 10` untouched.

### Example 10: `var` in `for` Loop Leaks

```javascript
for (var i = 0; i < 3; i++) {
    // i is NOT scoped to this block
}
console.log(i); // 3  (i leaked out of the for loop block)

for (let j = 0; j < 3; j++) {
    // j IS scoped to this block
}
console.log(j); // ReferenceError: j is not defined
```

**Explanation**: `var i` is function/globally scoped, so it exists after the loop ends. `let j` is block-scoped to the `for` loop, so it is destroyed after the loop finishes.

### Example 11: Shadowing in a Real-World Scenario

```javascript
let count = 0; // Global counter

function processItems(items) {
    let count = 0; // Local counter -- shadows the global one

    for (const item of items) {
        count++; // Increments the LOCAL count, not the global one
        console.log(`Processing item ${count}: ${item}`);
    }

    return count;
}

processItems(["a", "b", "c"]);
// Processing item 1: a
// Processing item 2: b
// Processing item 3: c

console.log(count); // 0  (global count is untouched)
```

**Explanation**: The function's `let count = 0` shadows the global `count`. Inside the function, all operations on `count` affect only the local variable. The global `count` remains `0`.

### Example 12: Tricky -- Shadowing + Closures

```javascript
let x = "global";

function outer() {
    let x = "outer";

    function inner() {
        // No x declared here -- uses the closest x from outer scope (closure)
        console.log(x); // "outer"
    }

    inner();
    console.log(x); // "outer"
}

outer();
console.log(x); // "global"
```

```javascript
let x = "global";

function outer() {
    let x = "outer";

    function inner() {
        let x = "inner"; // Shadows outer's x
        console.log(x);  // "inner"
    }

    inner();
    console.log(x); // "outer"  (unaffected by inner's x)
}

outer();
console.log(x); // "global"  (unaffected by outer's x)
```

**Explanation**: In the first version, `inner()` does not declare its own `x`, so it accesses `x` from `outer()`'s scope through closure. In the second version, `inner()` declares its own `x`, which shadows `outer()`'s `x`. Each scope level is independent.

### Example 13: All Illegal Shadowing Combinations

```javascript
// ILLEGAL: var shadowing let
let a = 1;
{
    var a = 2; // SyntaxError: Identifier 'a' has already been declared
}

// ILLEGAL: var shadowing const
const b = 1;
{
    var b = 2; // SyntaxError: Identifier 'b' has already been declared
}

// LEGAL: let shadowing var
var c = 1;
{
    let c = 2; // OK
}

// LEGAL: let shadowing let
let d = 1;
{
    let d = 2; // OK
}

// LEGAL: const shadowing var
var e = 1;
{
    const e = 2; // OK
}

// LEGAL: const shadowing let
let f = 1;
{
    const f = 2; // OK
}

// LEGAL: const shadowing const
const g = 1;
{
    const g = 2; // OK
}
```

**The Rule Simplified**: The only illegal shadowing is when `var` tries to shadow `let` or `const` in an enclosing scope (within the same function boundary). This is because `var` would escape the block and clash with the `let`/`const` declaration in the outer scope.

---

## Edge Cases & Gotchas

### Gotcha 1: `catch` Block Creates Its Own Scope

```javascript
try {
    throw new Error("oops");
} catch (err) {
    let localVar = "only in catch";
    console.log(err.message); // "oops"
    console.log(localVar);    // "only in catch"
}

console.log(err);      // ReferenceError: err is not defined
console.log(localVar); // ReferenceError: localVar is not defined
```

The `catch` block creates its own scope. Both the error parameter (`err`) and any `let`/`const` variables inside it are block-scoped.

### Gotcha 2: `var` in an `if` Block Leaks, But `let` Does Not

```javascript
if (true) {
    var x = "leaked";
    let y = "contained";
}

console.log(x); // "leaked"
console.log(y); // ReferenceError: y is not defined
```

People transitioning from other languages to JavaScript often expect `var` to be scoped to the `if` block. It is not. Only `let` and `const` provide that behavior.

### Gotcha 3: Shadowing Only Affects the Immediate Scope

```javascript
let x = "global";

{
    let x = "block 1";
    {
        // No x declared here. It does NOT see "global" -- it sees "block 1"
        // because block 1's x is the closest in the scope chain.
        console.log(x); // "block 1"
    }
}
```

When resolving a variable, JavaScript walks up the scope chain and uses the **first** match it finds. It does not skip over intermediate scopes.

### Gotcha 4: Arrow Functions and Block Scope

```javascript
let callbacks = [];

for (let i = 0; i < 3; i++) {
    callbacks.push(() => i); // Each arrow function captures its OWN i
}

console.log(callbacks[0]()); // 0
console.log(callbacks[1]()); // 1
console.log(callbacks[2]()); // 2

// Compare with var:
let callbacks2 = [];

for (var j = 0; j < 3; j++) {
    callbacks2.push(() => j); // All arrow functions share the SAME j
}

console.log(callbacks2[0]()); // 3
console.log(callbacks2[1]()); // 3
console.log(callbacks2[2]()); // 3
```

With `let`, each iteration of the `for` loop creates a new block scope with its own `i`. Each arrow function closes over its own unique `i`. With `var`, there is only one `j`, and all arrow functions share it.

### Gotcha 5: Block Scope Does Not Apply to Function Declarations in Non-Strict Mode

```javascript
// Non-strict mode
{
    function greet() {
        return "hello";
    }
}
console.log(greet()); // "hello" -- function leaked out! (in non-strict mode)

// Strict mode
"use strict";
{
    function greet() {
        return "hello";
    }
}
console.log(greet()); // ReferenceError: greet is not defined
```

In sloppy (non-strict) mode, function declarations inside blocks behave inconsistently across browsers and may leak out of the block. In strict mode, they are properly block-scoped. This is another reason to always use strict mode (or modules, which are strict by default).

---

## Interview Questions & Model Answers

### Q1: What is a block in JavaScript, and what is block scope?

**Model Answer:**

A **block** is a compound statement defined by curly braces `{}`. It groups zero or more statements together so they can be used where JavaScript syntax expects a single statement -- for example, after `if`, `for`, or `while`.

**Block scope** means that variables declared with `let` or `const` inside a block are only accessible within that block. Once the block finishes executing, those variables are destroyed and become inaccessible. This is in contrast to `var`, which is function-scoped and ignores block boundaries entirely.

```javascript
{
    var a = 1;   // function/global scoped -- accessible outside
    let b = 2;   // block scoped -- NOT accessible outside
    const c = 3; // block scoped -- NOT accessible outside
}
console.log(a); // 1
console.log(b); // ReferenceError
```

Block scope helps contain variables to where they are actually needed, reducing the risk of unintended interactions between different parts of the code.

---

### Q2: What is shadowing in JavaScript? How does it differ between `var` and `let`?

**Model Answer:**

**Shadowing** occurs when a variable declared in an inner scope has the same name as a variable in an outer scope. The inner variable "shadows" the outer one, meaning that within the inner scope, all references to that name resolve to the inner variable.

The critical difference between `var` and `let` shadowing:

- **`let` shadowing** creates a genuinely separate variable in the block scope. The outer variable is completely untouched:

  ```javascript
  let x = 10;
  {
      let x = 20;       // New variable in block scope
      console.log(x);   // 20
  }
  console.log(x);       // 10 (outer x unchanged)
  ```

- **`var` shadowing** does NOT create a separate variable. Because `var` is not block-scoped, both the inner and outer `var` refer to the same variable in the function/global scope. The inner assignment directly modifies the outer variable:

  ```javascript
  var x = 10;
  {
      var x = 20;       // Same variable as outer x!
      console.log(x);   // 20
  }
  console.log(x);       // 20 (outer x was modified!)
  ```

This is why `let` and `const` are preferred in modern JavaScript -- they provide predictable, contained shadowing behavior.

---

### Q3: What is illegal shadowing? Can you give examples?

**Model Answer:**

**Illegal shadowing** occurs when you try to use `var` to shadow a variable that was declared with `let` or `const` in an enclosing scope (within the same function boundary). This results in a `SyntaxError`.

```javascript
let x = 10;
{
    var x = 20; // SyntaxError: Identifier 'x' has already been declared
}
```

This is illegal because `var x` would escape the block (since `var` is not block-scoped) and attempt to exist in the same scope as `let x`, which would be equivalent to re-declaring a `let` variable -- something JavaScript does not allow.

**The reverse is perfectly legal** -- you can shadow a `var` with `let`:

```javascript
var x = 10;
{
    let x = 20; // Legal -- let stays within the block
    console.log(x); // 20
}
console.log(x); // 10
```

**Also important**: Illegal shadowing does NOT apply across function boundaries:

```javascript
let x = 10;
function foo() {
    var x = 20; // Legal -- function creates a separate scope boundary
}
```

The function boundary contains the `var`, so it cannot conflict with the `let` in the outer scope.

---

### Q4: Why does `var` leak out of blocks but `let` and `const` do not?

**Model Answer:**

This comes down to the fundamental scoping rules of each keyword:

- **`var`** is **function-scoped**. It is only contained by function boundaries (or the global scope if not inside any function). Block-level constructs like `if`, `for`, `while`, and standalone `{}` are **not** scope boundaries for `var`. When you write `var x` inside a block, the variable is actually created in the nearest enclosing function scope (or global scope).

- **`let` and `const`** are **block-scoped**. They respect any `{}` as a scope boundary. When you write `let x` inside a block, the variable is created in that block's scope and is destroyed when the block ends.

```javascript
function example() {
    if (true) {
        var a = 1;   // Scoped to the function, not the if-block
        let b = 2;   // Scoped to the if-block
    }
    console.log(a);  // 1  (var lives in the function scope)
    console.log(b);  // ReferenceError (let was in the if-block scope, now destroyed)
}
```

This is a design decision from the early days of JavaScript. When the language was created in 1995, `var` was the only option, and it was designed with function-level scoping. Block scoping was added later with `let` and `const` in ES6 (2015) to align JavaScript with the behavior most programmers expect from other languages like C, Java, and Python.

---

### Q5: Explain what happens in memory when JavaScript encounters a block with `var`, `let`, and `const` declarations.

**Model Answer:**

When the JavaScript engine encounters a block, here is the step-by-step memory behavior:

1. **Before the block**: The engine has the existing execution context with its Global scope and Script scope.

2. **Entering the block**: The engine creates a new **Block scope** in memory (also called "lexical environment" for the block). All `let` and `const` declarations within the block are hoisted into this Block scope but placed in the Temporal Dead Zone. Any `var` declarations are associated with the nearest function scope or global scope -- they are NOT placed in the Block scope.

3. **During execution**: As the engine executes the code line by line:
   - When it reaches a `let` or `const` declaration, the variable exits the TDZ and is initialized in the Block scope.
   - When it reaches a `var` assignment, it modifies the variable in the function/global scope.
   - Variable lookups follow the scope chain: Block scope -> outer Block scopes -> Script scope -> Global scope.

4. **Exiting the block**: The Block scope is destroyed. All `let` and `const` variables in that scope become garbage-collectible. `var` variables persist because they were never in the Block scope.

```
Entering block:
  Global: { var_x: undefined }    Block: { let_y: <TDZ>, const_z: <TDZ> }

After declarations execute:
  Global: { var_x: 100 }          Block: { let_y: 200, const_z: 300 }

After block exits:
  Global: { var_x: 100 }          Block: (destroyed)
```

This is why `let` and `const` are more memory-efficient in certain scenarios -- their memory can be reclaimed as soon as the block finishes, rather than persisting for the entire function or program lifetime.

---

## Key Takeaways

- A **block** `{}` groups statements together and creates a new scope for `let` and `const` variables.
- **`var` is NOT block-scoped** -- it leaks out of blocks because it is function-scoped. This is one of the most common sources of bugs in JavaScript.
- **`let` and `const` are block-scoped** -- they are confined to the block where they are declared and destroyed when the block exits.
- **Shadowing** is when an inner-scope variable has the same name as an outer-scope variable, hiding the outer one within the inner scope.
- **`var` shadowing** inside a block actually **modifies** the outer variable because both declarations point to the same variable in the function/global scope.
- **`let`/`const` shadowing** creates a completely **separate** variable in the block scope, leaving the outer variable untouched.
- **Illegal shadowing**: You **cannot** use `var` to shadow a `let` or `const` in an enclosing scope (it throws `SyntaxError`), but you **can** shadow a `var` with `let` or `const`.
- **Function boundaries** are special -- illegal shadowing rules do not apply across function boundaries because functions create their own scope.
- **Nested blocks** each create their own scope, and shadowing can occur at every level. Variable resolution walks up the scope chain and uses the first match.
- **Best practice**: Always use `const` by default, `let` when reassignment is needed, and avoid `var` entirely. This gives you predictable block scoping, prevents accidental leaks, and avoids the confusing `var` shadowing behavior.
