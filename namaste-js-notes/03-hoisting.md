# 03 - Hoisting in JavaScript

## Concept Summary

**Hoisting** is JavaScript's behavior of making variable and function declarations available in memory **before** any code is executed. It is a direct consequence of the **Memory Creation Phase** (Phase 1) of the Execution Context: the JS engine scans through all the code first and allocates memory for declarations before running a single line. This means you can use functions and variables "before" they appear in the code -- but the behavior varies drastically depending on **how** you declare them (`var`, `let`, `const`, function declaration, function expression, arrow function). Understanding these differences is critical for interviews.

Important clarification: Hoisting does **not** physically move code to the top of the file. The code stays exactly where you wrote it. What happens is that during Phase 1 (Memory Creation), declarations are processed and stored in memory, so they are available when Phase 2 (Code Execution) begins.

---

## Core Concepts

### 1. What Gets Hoisted and How

```
+-------------------------------+-------------------------------+
|        DECLARATION TYPE       | WHAT HAPPENS IN PHASE 1       |
|                               | (MEMORY CREATION)             |
+-------------------------------+-------------------------------+
| var x = 10;                   | x = undefined                 |
|                               | (declaration hoisted,         |
|                               |  assignment stays in place)   |
+-------------------------------+-------------------------------+
| function greet() { ... }      | greet = <entire function>     |
|                               | (fully hoisted -- declaration |
|                               |  AND body are available)      |
+-------------------------------+-------------------------------+
| let y = 20;                   | y = <uninitialized>           |
|                               | (hoisted to TDZ -- accessing  |
|                               |  before declaration throws    |
|                               |  ReferenceError)              |
+-------------------------------+-------------------------------+
| const z = 30;                 | z = <uninitialized>           |
|                               | (same as let -- hoisted to    |
|                               |  TDZ)                         |
+-------------------------------+-------------------------------+
| var fn = function() { ... }   | fn = undefined                |
|                               | (treated as a var variable,   |
|                               |  NOT as a function)           |
+-------------------------------+-------------------------------+
| var fn = () => { ... }        | fn = undefined                |
|                               | (treated as a var variable,   |
|                               |  NOT as a function)           |
+-------------------------------+-------------------------------+
| let fn = function() { ... }   | fn = <uninitialized> (TDZ)    |
+-------------------------------+-------------------------------+
| let fn = () => { ... }        | fn = <uninitialized> (TDZ)    |
+-------------------------------+-------------------------------+
```

### 2. ASCII Diagram: Memory After Phase 1 vs Phase 2

Consider this code:
```javascript
var a = 10;
var b = 20;
function multiply(x, y) {
    var result = x * y;
    return result;
}
var c = multiply(a, b);
```

```
AFTER PHASE 1 (Memory Creation):           AFTER PHASE 2 (Code Execution):
+----------------------------+              +----------------------------+
|   MEMORY (Variable Env)    |              |   MEMORY (Variable Env)    |
+----------------------------+              +----------------------------+
| a        : undefined       |              | a        : 10              |
| b        : undefined       |              | b        : 20              |
| multiply : function(x,y){  |    =====>    | multiply : function(x,y){  |
|              var result =   |              |              var result =   |
|              x * y;         |              |              x * y;         |
|              return result; |              |              return result; |
|            }                |              |            }                |
| c        : undefined       |              | c        : 200             |
+----------------------------+              +----------------------------+

KEY OBSERVATIONS:
- Variables (a, b, c) start as 'undefined' in Phase 1
- Function 'multiply' has its ENTIRE CODE stored in Phase 1
- In Phase 2, variables get their actual values
- 'c' gets 200 after multiply(10, 20) executes and returns
```

### 3. Why Function Declarations Are Fully Hoisted

During Phase 1, the JS engine distinguishes between:
- **Variable declarations** (`var`, `let`, `const`): Only the name is registered, value is `undefined` or uninitialized
- **Function declarations** (`function name() {}`): Both the name AND the entire function body are stored

This is why you can **call a function before its declaration** -- the function was fully stored during Phase 1.

```
                     CODE AS WRITTEN:                 WHAT JS "SEES" IN MEMORY (Phase 1):
                     ===============                  ==================================

                     Line 1: greet();                 greet: function greet() {
                     Line 2:                                    console.log("Hi!");
                     Line 3: function greet() {                }
                     Line 4:   console.log("Hi!");
                     Line 5: }                        When Line 1 executes in Phase 2,
                                                      greet already exists in memory
                                                      with its full code. So it works!
```

### 4. The Temporal Dead Zone (TDZ) -- Brief Overview

Variables declared with `let` and `const` ARE hoisted, but they are placed in a **Temporal Dead Zone (TDZ)** from the start of the block until the declaration is encountered.

```
TEMPORAL DEAD ZONE for 'x':
============================

{
    // <--- TDZ for 'x' starts here (beginning of block)
    //
    // Accessing 'x' anywhere in this zone throws:
    // ReferenceError: Cannot access 'x' before initialization
    //
    console.log(x);   // ReferenceError!
    //
    // <--- TDZ for 'x' ends here
    let x = 10;       // Declaration reached -- 'x' is now initialized
    //
    console.log(x);   // 10 (works fine)
}
```

This will be explored in much greater depth in a later file on `let`, `const`, and the TDZ.

---

## Code Examples

### Example 1: Basic - Function Declaration Hoisting

```javascript
// Calling a function BEFORE its declaration
greet();   // Output: "Hello, World!"

function greet() {
    console.log("Hello, World!");
}

// Why this works:
// Phase 1 (Memory Creation): greet = function greet() { console.log("Hello, World!"); }
// Phase 2 (Code Execution): Line 1 calls greet() --> function exists in memory --> runs it
//
// The function declaration is FULLY hoisted -- both the name and the body.
```

### Example 2: Basic - Variable Hoisting with `var`

```javascript
console.log(x);   // Output: undefined
var x = 7;
console.log(x);   // Output: 7

// Why 'undefined' and not a ReferenceError:
// Phase 1 (Memory Creation): x = undefined
// Phase 2 (Code Execution):
//   Line 1: console.log(x) --> x is in memory as undefined --> prints undefined
//   Line 2: x = 7           --> x is updated from undefined to 7
//   Line 3: console.log(x) --> x is now 7 --> prints 7
//
// The DECLARATION (var x) is hoisted, but the ASSIGNMENT (= 7) is NOT.
// Only the declaration is processed in Phase 1. The assignment happens
// in Phase 2, at the line where it was written.
```

### Example 3: Intermediate - Function Expression is NOT Hoisted Like a Function Declaration

```javascript
greet();   // TypeError: greet is not a function

var greet = function() {
    console.log("Hi there!");
};

// Why TypeError and not "Hi there!":
// Phase 1 (Memory Creation): greet = undefined  (var declaration, treated as variable)
// Phase 2 (Code Execution):
//   Line 1: greet() --> greet is 'undefined' --> trying to call undefined() --> TypeError!
//
// A function EXPRESSION assigned to a var is treated as a VARIABLE, not as a function.
// In Phase 1, it gets 'undefined' just like any other var.
// The function body is only assigned to greet during Phase 2 when that line is reached.
```

### Example 4: Intermediate - Arrow Function is NOT Hoisted Like a Function Declaration

```javascript
sayHello();   // TypeError: sayHello is not a function

var sayHello = () => {
    console.log("Hello from arrow!");
};

// Identical behavior to function expressions.
// Phase 1: sayHello = undefined (it is a var)
// Phase 2: sayHello() tries to invoke undefined --> TypeError
//
// Arrow functions assigned to variables behave EXACTLY like function expressions
// when it comes to hoisting. They are variables, not function declarations.
```

### Example 5: Intermediate - Function Expression with `let`

```javascript
sayHello();   // ReferenceError: Cannot access 'sayHello' before initialization

let sayHello = function() {
    console.log("Hello!");
};

// Note the DIFFERENT error vs var:
// With var:  TypeError (sayHello is not a function) -- because sayHello is undefined
// With let:  ReferenceError (cannot access before initialization) -- because of TDZ
//
// Phase 1: sayHello is hoisted but placed in Temporal Dead Zone
// Phase 2: Line 1 tries to access sayHello while it is in TDZ --> ReferenceError
```

### Example 6: Tricky - Hoisting with Both var and Function Declaration of Same Name

```javascript
console.log(typeof foo);   // "function"

var foo = "hello";

function foo() {
    return "world";
}

console.log(typeof foo);   // "string"

// This is a tricky one! Here is what happens:
//
// Phase 1 (Memory Creation):
//   1. var foo --> foo = undefined
//   2. function foo() {...} --> foo = function foo() { return "world"; }
//   The function declaration OVERWRITES the undefined from var.
//   After Phase 1: foo = function foo() { return "world"; }
//
// Phase 2 (Code Execution):
//   Line 1: console.log(typeof foo) --> foo is a function --> "function"
//   Line 2: foo = "hello"           --> foo is reassigned to the string "hello"
//   Line 3-5: function declaration  --> already processed in Phase 1, SKIPPED
//   Line 7: console.log(typeof foo) --> foo is a string --> "string"
```

### Example 7: Tricky - Multiple Function Declarations with Same Name

```javascript
function a() {
    return 1;
}

function a() {
    return 2;
}

function a() {
    return 3;
}

console.log(a());   // Output: 3

// When there are multiple function declarations with the same name,
// the LAST one wins. During Phase 1, each function declaration
// overwrites the previous one in memory.
//
// Phase 1 progression:
//   a = function a() { return 1; }     (first declaration)
//   a = function a() { return 2; }     (overwritten by second)
//   a = function a() { return 3; }     (overwritten by third -- this is what sticks)
```

### Example 8: Tricky Interview Question - Predict the Output

```javascript
var x = 1;
function x() {
    return 2;
}
console.log(typeof x);

// Output: "number"
//
// Phase 1:
//   var x --> x = undefined
//   function x() --> x = function x() { return 2; }  (overwrites undefined)
//   After Phase 1: x = function
//
// Phase 2:
//   x = 1       --> reassigns x from function to number 1
//   function declaration --> already processed, SKIPPED
//   console.log(typeof x) --> "number"
```

### Example 9: Tricky - Hoisting Inside Functions

```javascript
function outer() {
    console.log(a);   // undefined (var a is hoisted within outer's EC)

    var a = 100;

    console.log(a);   // 100

    inner();           // "Inner function"  (function declaration hoisted in outer's EC)

    function inner() {
        console.log("Inner function");
    }
}

outer();

// Each function has its OWN Execution Context with its OWN Phase 1 and Phase 2.
// When outer() is called:
//   Phase 1 of outer's EC: a = undefined, inner = function inner() {...}
//   Phase 2 of outer's EC: executes line by line within the function body
```

### Example 10: Tricky - The Classic Interview Trap

```javascript
console.log(a);    // undefined
console.log(b);    // ReferenceError: b is not defined

var a = 10;
b = 20;            // Note: no var/let/const

// Why the difference?
// 'var a' is a DECLARATION -- it is processed in Phase 1, so a = undefined.
// 'b = 20' is NOT a declaration -- it is just an assignment to an undeclared variable.
// (In non-strict mode, this creates a global variable, but only when that line executes.)
// Since Phase 2 hasn't reached 'b = 20' yet when console.log(b) runs, b does not exist.
//
// HOWEVER: This code actually crashes on Line 2, so Line 4 never executes.
// The program stops at the ReferenceError.
```

---

## Edge Cases & Gotchas

### Gotcha 1: `var` in a Block (if/for) is Still Hoisted to Function/Global Scope

```javascript
console.log(x);   // undefined  (NOT a ReferenceError!)

if (false) {
    var x = 10;    // This code NEVER runs, but the declaration IS hoisted!
}

console.log(x);   // undefined

// Even though the if block's condition is false and the code inside never executes,
// the 'var x' declaration is still hoisted during Phase 1.
// var does NOT respect block scope -- it is function-scoped (or global-scoped).
// The assignment (= 10) never happens because the block never runs,
// so x remains undefined.
```

### Gotcha 2: Hoisting in Loops

```javascript
for (var i = 0; i < 3; i++) {
    // loop body
}
console.log(i);  // 3

// 'var i' is hoisted to the function/global scope.
// After the loop, i = 3 (the value that caused the loop to exit).
// This is why 'let' is preferred in for loops -- it creates block-scoped variables.

for (let j = 0; j < 3; j++) {
    // loop body
}
console.log(j);  // ReferenceError: j is not defined
// 'let j' is block-scoped to the for loop. It does not exist outside.
```

### Gotcha 3: Function Declarations Inside Blocks (Non-Strict Mode) -- Inconsistent Behavior

```javascript
// WARNING: This behavior varies across browsers!
// In non-strict mode, function declarations inside blocks have
// inconsistent behavior and should be AVOIDED.

console.log(typeof foo);   // May be "undefined" or "function" depending on the engine

if (true) {
    function foo() {
        return "bar";
    }
}

console.log(typeof foo);   // "function" in most browsers, but spec says it depends

// Best practice: NEVER put function declarations inside blocks (if/for/while).
// Use function expressions instead if you need conditional functions.
```

### Gotcha 4: Parameters Act Like Local Variables

```javascript
function test(a) {
    console.log(a);   // 5 (from the argument passed)
    var a = 10;
    console.log(a);   // 10
}

test(5);

// Phase 1 of test's EC: a = undefined (parameter + var declaration)
// Phase 2:
//   a = 5  (argument value assigned to parameter)
//   console.log(a) --> 5
//   a = 10 (var a = 10 reassigns)
//   console.log(a) --> 10
//
// The parameter and the var declaration of the same name refer to the SAME variable.
```

### Gotcha 5: Hoisting Does Not Apply to Class Declarations the Way You Might Think

```javascript
var obj = new MyClass();   // ReferenceError: Cannot access 'MyClass' before initialization

class MyClass {
    constructor() {
        this.name = "test";
    }
}

// Classes ARE hoisted but are placed in the Temporal Dead Zone (like let/const).
// You CANNOT use a class before its declaration.
// This is intentional -- classes must be declared before use.
```

---

## Interview Questions with Model Answers

### Q1: What is hoisting in JavaScript?

**Model Answer:**
Hoisting is JavaScript's default behavior of processing declarations during the **Memory Creation Phase** (Phase 1) of the Execution Context, before any code is executed. This makes declarations available in memory before the code begins running in the Code Execution Phase (Phase 2).

For **`var` declarations**, the variable name is stored with the value `undefined`. This is why accessing a `var` variable before its declaration returns `undefined` rather than throwing an error.

For **function declarations**, the entire function body is stored in memory. This is why you can call a function before its declaration in the code -- the function is already fully available in memory.

For **`let` and `const` declarations**, the variables are hoisted but placed in a **Temporal Dead Zone (TDZ)**. Accessing them before their declaration line throws a `ReferenceError`.

For **function expressions and arrow functions**, they follow the hoisting behavior of whichever keyword they are declared with (`var`, `let`, or `const`) because they are treated as variable assignments, not function declarations.

Important: hoisting does not physically move code. The code stays in place. It is the memory allocation during Phase 1 that creates the effect of "hoisting."

### Q2: What is the output of this code and why?

```javascript
console.log(a);
console.log(b);
console.log(c);
var a = 1;
let b = 2;
const c = 3;
```

**Model Answer:**
The output is:
```
undefined
ReferenceError: Cannot access 'b' before initialization
```

Only the first line executes successfully. Here is why:

- `var a`: Hoisted with value `undefined`. So `console.log(a)` prints `undefined`.
- `let b`: Hoisted but placed in the Temporal Dead Zone. Accessing it before its declaration throws a `ReferenceError: Cannot access 'b' before initialization`. The program crashes here.
- `const c`: Also hoisted to the TDZ, but the program already crashed on the previous line, so this line is never reached.

The key distinction: `var` gives you `undefined` when accessed before declaration, while `let` and `const` throw a `ReferenceError` because of the Temporal Dead Zone.

### Q3: Why does calling a function expression before its definition throw a TypeError, but calling a function declaration works fine?

**Model Answer:**
This comes down to how each is treated during the Memory Creation Phase:

**Function declaration:**
```javascript
greet();  // Works! Prints "Hello"
function greet() { console.log("Hello"); }
```
During Phase 1, the entire function body of `greet` is stored in memory. When Phase 2 encounters `greet()`, the function already exists in memory with its complete code, so it executes normally.

**Function expression with `var`:**
```javascript
greet();  // TypeError: greet is not a function
var greet = function() { console.log("Hello"); };
```
During Phase 1, `greet` is a `var` declaration, so it is stored as `undefined`. The function body is NOT stored -- it is an assignment that only happens in Phase 2. When Phase 2 encounters `greet()`, `greet` is `undefined`, and trying to invoke `undefined()` throws a `TypeError: greet is not a function`.

The error type is important: it is a **TypeError** (not a ReferenceError) because `greet` does exist in memory (it is `undefined`), but `undefined` is not callable. If `greet` was declared with `let` or `const`, it would throw a **ReferenceError** instead (because of TDZ).

### Q4: What is the output of this code?

```javascript
var a = 1;
function b() {
    a = 10;
    return;
    function a() {}
}
b();
console.log(a);
```

**Model Answer:**
The output is `1`.

This is a classic tricky hoisting question. Here is the step-by-step breakdown:

1. **GEC Phase 1**: `a = undefined`, `b = function b() {...}`
2. **GEC Phase 2**: `a = 1`, then `b()` is called

3. **b() EC Phase 1**: The engine scans `b`'s function body. It finds `function a() {}` -- this is a function declaration, so `a` is stored as a function in b's **local** Variable Environment. Even though `function a() {}` appears after `return`, Phase 1 scans the entire function body regardless.

4. **b() EC Phase 2**: `a = 10` -- but which `a`? Since there is a local `a` (from the hoisted function declaration), this assignment modifies the **local** `a`, not the global `a`. The `return` statement exits the function. `function a() {}` is already processed (skip).

5. Back in GEC: `console.log(a)` -- the global `a` was never modified inside `b()`. It is still `1`.

The hidden function declaration `function a() {}` creates a **local variable** `a` inside `b`, which shadows the global `a`. The assignment `a = 10` modifies the local `a`, not the global one.

### Q5: Explain the difference between these three code snippets:

```javascript
// Snippet A
foo();
function foo() { console.log("A"); }

// Snippet B
foo();
var foo = function() { console.log("B"); };

// Snippet C
foo();
let foo = () => console.log("C");
```

**Model Answer:**

**Snippet A -- Function Declaration:**
- Output: `"A"`
- During Phase 1, `foo` is stored with its entire function body.
- When `foo()` runs in Phase 2, the function is fully available. It works perfectly.

**Snippet B -- Function Expression with `var`:**
- Output: `TypeError: foo is not a function`
- During Phase 1, `foo` is stored as `undefined` (because of `var`).
- When `foo()` runs in Phase 2, it tries to call `undefined()`, which throws a TypeError.
- The error is TypeError (not ReferenceError) because `foo` exists in memory but is not a function.

**Snippet C -- Arrow Function with `let`:**
- Output: `ReferenceError: Cannot access 'foo' before initialization`
- During Phase 1, `foo` is hoisted but placed in the Temporal Dead Zone.
- When `foo()` runs in Phase 2, it is accessing `foo` while it is in the TDZ, causing a ReferenceError.
- The error is ReferenceError (not TypeError) because `foo` is in TDZ and cannot be accessed at all.

The progression of errors tells a story:
- Function declaration: No error (fully hoisted)
- `var` + expression: TypeError (variable exists but is `undefined`, not callable)
- `let`/`const` + expression: ReferenceError (variable is in TDZ, cannot even be accessed)

---

## Key Takeaways

- **Hoisting is NOT about moving code** -- it is about **memory allocation during Phase 1** of the Execution Context. Declarations are processed before any code runs.
- **`var` variables are hoisted with the value `undefined`**. Accessing them before their assignment line gives `undefined`, not an error.
- **Function declarations are fully hoisted** -- their entire body is stored in memory during Phase 1. You can call them before they appear in the code.
- **Function expressions and arrow functions are NOT hoisted as functions**. They follow the hoisting rules of their declaration keyword (`var`, `let`, or `const`). They are treated as variable assignments.
- **`let` and `const` are hoisted but placed in the Temporal Dead Zone (TDZ)**. Accessing them before their declaration throws a `ReferenceError`.
- **When `var` and a function declaration share the same name**, the function declaration overwrites `undefined` during Phase 1. But a subsequent `var` assignment in Phase 2 will overwrite the function.
- **Know the error types**: `var` before assignment gives `undefined` (accessible but no value). Function expression with `var` gives `TypeError` (trying to call `undefined`). `let`/`const` in TDZ gives `ReferenceError` (cannot access at all).
- **Hoisting inside functions** follows the same rules but within the function's own Execution Context. Each function's Phase 1 scans only that function's body.
