# 02 - How JavaScript Code Is Executed & The Call Stack

## Concept Summary

When you run a JavaScript program, the JS engine does not simply read and execute code top-to-bottom in one pass. Instead, it creates a **Global Execution Context (GEC)** and processes the code in **two distinct phases**: the **Memory Creation Phase** (where memory is allocated for all variables and functions) and the **Code Execution Phase** (where the code is actually run line by line). Every time a function is invoked, a brand new **Function Execution Context** is created -- again with its own two phases. The **Call Stack** is the mechanism that keeps track of all these Execution Contexts and ensures JavaScript always knows what to run next.

---

## Core Concepts

### 1. The Two Phases of Execution Context Creation

When any Execution Context is created (Global or Function), it goes through exactly two phases:

```
+==============================================================+
||                EXECUTION CONTEXT CREATION                   ||
+==============================================================+
|                                                              |
|  PHASE 1: MEMORY CREATION PHASE (Creation Phase)            |
|  =====================================================      |
|  - JS engine scans through ALL the code (does NOT run it)   |
|  - For every VARIABLE declaration (var):                    |
|       --> Allocates memory, stores 'undefined' as value     |
|  - For every FUNCTION declaration:                          |
|       --> Allocates memory, stores the ENTIRE function code |
|  - For let/const:                                           |
|       --> Allocates memory in a separate space (TDZ)        |
|                                                              |
|  PHASE 2: CODE EXECUTION PHASE                              |
|  =====================================================      |
|  - JS engine runs through code LINE BY LINE                 |
|  - Variable assignments are executed (replaces undefined)   |
|  - Expressions are evaluated                                |
|  - Function calls trigger NEW Execution Contexts            |
|  - Each function call --> Push new EC onto Call Stack        |
|  - Each function return --> Pop EC off Call Stack            |
|                                                              |
+==============================================================+
```

### 2. Global Execution Context (GEC)

The GEC is the **first** Execution Context created when a JS program starts. There is **always exactly one** GEC per program.

In the browser:
- The GEC is associated with the `window` object
- `this` inside the GEC points to `window`
- Variables declared with `var` at the global level become properties of `window`

In Node.js:
- The GEC is associated with the `module` object
- `this` at the top level in a module is `module.exports` (or `{}`)

### 3. Function Execution Context (FEC)

Every time a function is **invoked** (called), a brand new Execution Context is created specifically for that function. This FEC:
- Has its own Memory Component (with function parameters, local variables)
- Has its own Code Component (executes the function body)
- Is pushed onto the Call Stack
- Is **completely destroyed** when the function finishes (returns)

Important: A function **declaration** does NOT create an Execution Context. Only a function **invocation** (call) does.

```
function greet() { ... }   // Declaration --> NO new EC created
greet();                    // Invocation  --> NEW EC created!
```

### 4. The Call Stack

The Call Stack is a **LIFO (Last In, First Out)** data structure that tracks which Execution Context is currently running.

```
Other names for the Call Stack:
+----------------------------------+
| - Execution Context Stack        |
| - Program Stack                  |
| - Control Stack                  |
| - Runtime Stack                  |
| - Machine Stack                  |
+----------------------------------+
```

Rules of the Call Stack:
1. When the program starts, GEC is **pushed** onto the stack.
2. When a function is called, its FEC is **pushed** onto the stack.
3. When a function returns, its FEC is **popped** off the stack.
4. The context on **top** of the stack is the one currently running.
5. When the program ends, GEC is **popped** off and the stack is empty.

### 5. Complete Step-by-Step Walkthrough

Let us trace through this program in full detail:

```javascript
var n = 2;

function square(num) {
    var ans = num * num;
    return ans;
}

var square2 = square(n);
var square4 = square(4);
```

---

#### STEP 1: Global Execution Context is Created

The GEC is created and pushed onto the Call Stack.

```
CALL STACK:                  GLOBAL EXECUTION CONTEXT:
+-----------+                +--------------------+-------------------+
|           |                | MEMORY             | CODE              |
|           |                |                    |                   |
|           |                | n      : undefined | (not started yet) |
|   GEC     |  <-- top       | square : {fn code} |                   |
+-----------+                | square2: undefined |                   |
                             | square4: undefined |                   |
                             +--------------------+-------------------+
```

**Phase 1 (Memory Creation):**
- `n` --> `undefined`
- `square` --> entire function body `function square(num) { var ans = num * num; return ans; }`
- `square2` --> `undefined`
- `square4` --> `undefined`

#### STEP 2: Code Execution Phase Begins

```
Line 1:  var n = 2;
--> Memory is updated: n = 2 (was undefined, now 2)

Line 3-6: function square(num) { ... }
--> This is a function DECLARATION, not a call.
--> Already handled in Phase 1. SKIP. Nothing to execute.

Line 8:  var square2 = square(n);
--> square(n) is a function INVOCATION!
--> A NEW Execution Context is created for this call.
```

#### STEP 3: Function Execution Context for `square(n)` where n=2

```
CALL STACK:                  FUNCTION EC for square(2):
+---------------+            +--------------------+-------------------+
| square(2) EC  |  <-- top   | MEMORY             | CODE              |
+---------------+            |                    |                   |
|     GEC       |            | num : undefined    | (not started yet) |
+---------------+            | ans : undefined    |                   |
                             +--------------------+-------------------+

Phase 1 (Memory Creation for square's EC):
  - num --> undefined  (parameter)
  - ans --> undefined  (local variable)

Phase 2 (Code Execution for square's EC):
  - num = 2           (argument value from caller)
  - ans = num * num   --> ans = 2 * 2 --> ans = 4
  - return ans        --> returns 4

  AFTER RETURN:
  - The value 4 is sent back to where square(n) was called (line 8)
  - This Execution Context is DESTROYED (popped off the stack)
  - square2 = 4 in the Global EC's memory
```

```
CALL STACK after square(2) returns:
+-----------+
|           |
|           |
|   GEC     |  <-- top (back to Global EC)
+-----------+

Global EC Memory (updated):
  n       : 2
  square  : {fn code}
  square2 : 4          <-- now has the returned value
  square4 : undefined
```

#### STEP 4: Function Execution Context for `square(4)`

```
Line 9:  var square4 = square(4);
--> Another function invocation! Another NEW EC is created.

CALL STACK:                  FUNCTION EC for square(4):
+---------------+            +--------------------+-------------------+
| square(4) EC  |  <-- top   | MEMORY             | CODE              |
+---------------+            |                    |                   |
|     GEC       |            | num : undefined    | (not started yet) |
+---------------+            | ans : undefined    |                   |
                             +--------------------+-------------------+

Phase 1 (Memory Creation):
  - num --> undefined
  - ans --> undefined

Phase 2 (Code Execution):
  - num = 4
  - ans = 4 * 4 = 16
  - return ans --> returns 16

  This EC is DESTROYED. square4 = 16 in Global EC.
```

#### STEP 5: Program Finishes

```
CALL STACK:                  GLOBAL EC (final state):
+-----------+                +--------------------+
|           |                | MEMORY             |
|           |                |                    |
|   GEC     |  <-- top       | n       : 2        |
+-----------+                | square  : {fn code}|
                             | square2 : 4        |
      |                      | square4 : 16       |
      v                      +--------------------+

GEC is popped off the stack.

CALL STACK:
+-----------+
|  (empty)  |   <-- Program has finished executing.
+-----------+
```

### 6. Complete ASCII Timeline

Here is the entire timeline showing the Call Stack state at each major step:

```
TIME ----->

Step 1          Step 2           Step 3          Step 4          Step 5
(Program        (square(2)       (square(2)      (square(4)      (Program
 starts)         called)          returns)        called &         ends)
                                                  returns)

+----------+   +----------+   +----------+   +----------+   +----------+
|          |   |square(2) |   |          |   |square(4) |   |          |
+----------+   +----------+   +----------+   +----------+   +----------+
|          |   |          |   |          |   |          |   |          |
+----------+   +----------+   +----------+   +----------+   +----------+
|   GEC    |   |   GEC    |   |   GEC    |   |   GEC    |   |  empty   |
+----------+   +----------+   +----------+   +----------+   +----------+
```

---

## Code Examples

### Example 1: Basic - Tracing Through a Simple Program

```javascript
var x = 1;
var y = 2;

function add(a, b) {
    var result = a + b;
    return result;
}

var sum = add(x, y);
console.log(sum);  // Output: 3

// Trace:
// Memory Phase  --> x: undefined, y: undefined, add: {fn}, sum: undefined
// Code Phase    --> x = 1, y = 2
//               --> add(1, 2) is called
//                   New EC: a = 1, b = 2, result = 3, return 3
//                   EC destroyed
//               --> sum = 3
//               --> console.log(3) prints "3"
```

### Example 2: Intermediate - Multiple Function Calls with Same Function

```javascript
var num = 5;

function double(n) {
    var result = n * 2;
    return result;
}

var a = double(num);     // Call 1: new EC, n=5, result=10, return 10, EC destroyed
var b = double(10);      // Call 2: new EC, n=10, result=20, return 20, EC destroyed
var c = double(a + b);   // a+b = 30, Call 3: new EC, n=30, result=60, return 60, EC destroyed

console.log(a);  // 10
console.log(b);  // 20
console.log(c);  // 60

// Key insight: Each call to double() creates a BRAND NEW Execution Context.
// The 'n' and 'result' in Call 1 are completely different variables
// from the 'n' and 'result' in Call 2. They exist in separate Execution Contexts.
```

### Example 3: Intermediate - Nested Function Calls

```javascript
function first() {
    console.log("first start");
    second();
    console.log("first end");
}

function second() {
    console.log("second start");
    third();
    console.log("second end");
}

function third() {
    console.log("third");
}

first();

// Output:
// "first start"
// "second start"
// "third"
// "second end"
// "first end"

// Call Stack progression:
//
// first() called:    second() called:   third() called:    third() returns:   second() returns:  first() returns:
// +-----------+      +-----------+      +-----------+      +-----------+      +-----------+      +-----------+
// |           |      |           |      |  third()  |      |           |      |           |      |           |
// +-----------+      +-----------+      +-----------+      +-----------+      +-----------+      +-----------+
// |           |      | second()  |      | second()  |      | second()  |      |           |      |           |
// +-----------+      +-----------+      +-----------+      +-----------+      +-----------+      +-----------+
// |  first()  |      |  first()  |      |  first()  |      |  first()  |      |  first()  |      |           |
// +-----------+      +-----------+      +-----------+      +-----------+      +-----------+      +-----------+
// |   GEC     |      |   GEC     |      |   GEC     |      |   GEC     |      |   GEC     |      |   GEC     |
// +-----------+      +-----------+      +-----------+      +-----------+      +-----------+      +-----------+
```

### Example 4: Tricky - Return Value Behavior

```javascript
function outer() {
    var x = 10;

    function inner() {     // This is a function DECLARATION (not a call)
        return x + 5;
    }

    return inner();        // inner() is CALLED here, new EC created for inner
}

var result = outer();      // outer() is called, new EC for outer
console.log(result);       // 15

// Call Stack at maximum depth:
// +-----------+
// |  inner()  |   <-- inner's EC: returns x + 5 = 15
// +-----------+
// |  outer()  |   <-- outer's EC: x = 10, inner = {fn}
// +-----------+
// |   GEC     |   <-- GEC: outer = {fn}, result = undefined (waiting)
// +-----------+
//
// inner() returns 15 --> its EC is destroyed
// outer() returns 15 --> its EC is destroyed
// result = 15 in GEC
```

### Example 5: Tricky - Execution Context Destruction Proof

```javascript
function counter() {
    var count = 0;
    count = count + 1;
    console.log(count);
}

counter();  // Output: 1
counter();  // Output: 1
counter();  // Output: 1

// Why is it always 1 and not 1, 2, 3?
//
// Because EACH call to counter() creates a BRAND NEW Execution Context!
// Each time:
//   Phase 1: count = undefined (fresh memory)
//   Phase 2: count = 0, then count = 1, then console.log(1)
//   Then the EC is DESTROYED along with its variables.
//
// The 'count' variable from the first call does NOT survive to the second call.
// Every invocation starts completely fresh.
//
// (To make count persist across calls, you would need closures -- covered later.)
```

### Example 6: Tricky - Functions Returning Functions

```javascript
function createMultiplier(multiplier) {
    function multiply(number) {
        return number * multiplier;
    }
    return multiply;    // Returns the function itself, NOT the result of calling it
}

var double = createMultiplier(2);   // double is now the multiply function with multiplier=2
var triple = createMultiplier(3);   // triple is now the multiply function with multiplier=3

console.log(double(5));   // 10
console.log(triple(5));   // 15

// Call Stack when double(5) is called:
// +--------------+
// | multiply(5)  |  <-- number=5, multiplier=2 (from closure), returns 10
// +--------------+
// |    GEC       |  <-- double={fn}, triple={fn}
// +--------------+
//
// Note: createMultiplier's EC was destroyed long ago,
// but 'multiplier' persists via closure. (Closures are covered in a later topic.)
```

---

## Edge Cases & Gotchas

### Gotcha 1: Phase 1 Happens BEFORE Any Code Runs

```javascript
console.log(a);  // undefined  (NOT a ReferenceError!)
var a = 10;
console.log(a);  // 10

// This works because:
// Phase 1 (Memory): a = undefined  (the entire code is scanned first)
// Phase 2 (Code):   console.log(a) --> prints undefined
//                   a = 10
//                   console.log(a) --> prints 10
```

This is the basis of **hoisting**, covered in detail in the next file.

### Gotcha 2: Functions Are Fully Stored in Phase 1, Variables Are Not

```javascript
greet();  // "Hello!"  -- This works!

function greet() {
    console.log("Hello!");
}

// Phase 1 stores the ENTIRE function body for greet.
// So when Phase 2 encounters greet(), the function is already available.

sayBye();  // TypeError: sayBye is not a function

var sayBye = function() {
    console.log("Bye!");
};

// sayBye is a variable (declared with var), so in Phase 1: sayBye = undefined
// Phase 2 tries to call undefined() --> TypeError!
```

### Gotcha 3: Stack Overflow from Infinite Recursion

```javascript
function recurse() {
    recurse();  // Calls itself infinitely
}

recurse();
// Error: Maximum call stack size exceeded (Stack Overflow)

// Each call pushes a new EC onto the Call Stack.
// Since there is no base case / return, the stack grows infinitely
// until the JS engine's maximum stack size is reached.
//
// Typical stack size limits:
// Chrome (V8):  ~10,000 - 15,000 frames
// Firefox:      ~20,000 - 50,000 frames
// Node.js:      ~10,000 - 15,000 frames (configurable)
```

### Gotcha 4: The GEC's `this` Value

```javascript
// In the browser:
console.log(this);          // Window object
console.log(this === window);  // true

// In Node.js (top-level of a module):
console.log(this);          // {} (empty object, which is module.exports)
console.log(this === module.exports);  // true

// Inside a function (non-strict mode, browser):
function showThis() {
    console.log(this);      // Window object
}
showThis();

// Inside a function (strict mode):
function showThisStrict() {
    "use strict";
    console.log(this);      // undefined
}
showThisStrict();
```

### Gotcha 5: Arguments Create New Bindings in Function EC

```javascript
var x = 100;

function test(x) {
    console.log(x);   // 50, NOT 100
}

test(50);

// When test(50) is called, a new EC is created.
// In that EC's memory, 'x' (the parameter) = 50.
// The parameter 'x' SHADOWS the global 'x'.
// Inside test's EC, 'x' refers to the local 'x' (50), not the global 'x' (100).
```

---

## Interview Questions with Model Answers

### Q1: Walk me through what happens when a JavaScript program runs. Describe both phases.

**Model Answer:**
When a JavaScript program runs, the JS engine creates a **Global Execution Context (GEC)** and pushes it onto the Call Stack. The GEC creation happens in two phases:

**Phase 1 -- Memory Creation Phase:**
The engine scans through the entire code without executing anything. For every variable declared with `var`, it allocates memory and assigns the value `undefined`. For every function declaration, it allocates memory and stores the **entire function body** (not `undefined`). For `let` and `const` declarations, memory is allocated in a separate space (the Temporal Dead Zone).

**Phase 2 -- Code Execution Phase:**
The engine goes through the code line by line and actually executes it. Variable assignments replace `undefined` with the actual values. When a function is **invoked** (not just declared), a brand new Execution Context is created for that function. This new EC also goes through its own Phase 1 and Phase 2. Function parameters are treated as local variables in the new EC, with argument values assigned during Phase 2.

When a function finishes executing (reaches a `return` statement or the end of the function body), its Execution Context is **destroyed** (popped off the Call Stack), and the returned value is sent back to the calling context. When the entire program finishes, the GEC is also popped off the Call Stack, leaving it empty.

### Q2: What is the Call Stack and why is it important?

**Model Answer:**
The Call Stack is a **LIFO (Last In, First Out)** data structure that the JavaScript engine uses to manage Execution Contexts and keep track of where the program is in its execution.

It is important because:

1. **Tracks the currently running context**: The Execution Context on top of the stack is always the one currently being executed.
2. **Manages function call ordering**: When a function is called, its new EC is pushed onto the stack. When it returns, its EC is popped off. This ensures functions execute and return in the correct nested order.
3. **Enables nested function calls**: Without the stack, JavaScript would have no way to remember where to return after a nested function call completes.
4. **Provides error stack traces**: When an error occurs, the Call Stack provides the "stack trace" showing the chain of function calls that led to the error.
5. **Detects infinite recursion**: The Call Stack has a maximum size. If a function recurses infinitely, the stack overflows, producing a "Maximum call stack size exceeded" error.

The Call Stack is also referred to as the Execution Context Stack, Program Stack, Control Stack, Runtime Stack, or Machine Stack.

### Q3: When is an Execution Context created and when is it destroyed?

**Model Answer:**
**Creation:**
- The **Global Execution Context** is created when the JavaScript program first starts executing. It is created once and only once per program.
- A **Function Execution Context** is created every time a function is **invoked** (called). Importantly, it is the invocation that triggers creation, not the declaration. If a function is declared but never called, no Execution Context is created for it. If a function is called 10 times, 10 separate Execution Contexts are created (one per call, sequentially -- each one is destroyed before or after the next is created, depending on the call pattern).

**Destruction:**
- A **Function Execution Context** is destroyed when the function finishes executing. This happens when either: a `return` statement is reached, or the engine reaches the end of the function body (implicit `return undefined`). At that point, the EC is popped off the Call Stack, and all its local variables are eligible for garbage collection.
- The **Global Execution Context** is destroyed when the entire program finishes executing (all code has been run, and the GEC is popped off the stack).

### Q4: What is the difference between a function declaration and a function invocation in terms of Execution Contexts?

**Model Answer:**
A **function declaration** is when you define a function using the `function` keyword:
```javascript
function greet() {
    console.log("Hi");
}
```
During the Memory Creation Phase, the engine encounters this declaration and stores the entire function body in memory. **No new Execution Context is created** for a function declaration. The function is simply stored as a value.

A **function invocation** is when you actually call the function:
```javascript
greet();
```
This is what triggers the creation of a **new Function Execution Context**. The new EC goes through both Phase 1 (memory allocation for parameters and local variables) and Phase 2 (code execution of the function body). The new EC is pushed onto the Call Stack and popped off when the function returns.

The key distinction: declarations put the function into memory; invocations create Execution Contexts and execute the function's code.

### Q5: Trace through this code and tell me the output. Explain each step.

```javascript
var a = 10;
function outer() {
    var b = 20;
    function inner() {
        var c = 30;
        console.log(a + b + c);
    }
    inner();
    console.log("outer done");
}
outer();
console.log("program done");
```

**Model Answer:**
The output is:
```
60
outer done
program done
```

Step-by-step trace:

**1) GEC creation (Phase 1 - Memory):**
- `a` = `undefined`
- `outer` = entire function body

**2) GEC Code Execution (Phase 2):**
- `a = 10`
- `outer()` is invoked --> new EC created for `outer`

**3) outer() EC creation (Phase 1 - Memory):**
- `b` = `undefined`
- `inner` = entire function body

**4) outer() EC Code Execution (Phase 2):**
- `b = 20`
- `inner()` is invoked --> new EC created for `inner`

**5) inner() EC creation (Phase 1 - Memory):**
- `c` = `undefined`

**Call Stack at this point: [GEC, outer(), inner()] -- inner is on top.**

**6) inner() EC Code Execution (Phase 2):**
- `c = 30`
- `console.log(a + b + c)`: JS looks for `a` in inner's EC -- not found. Looks in outer's EC -- finds `b = 20` but not `a`. Looks in GEC -- finds `a = 10`. So: `10 + 20 + 30 = 60`. Prints `60`.
- inner() finishes, its EC is **destroyed** and popped off the stack.

**7) Back in outer() EC (Phase 2 continues):**
- `console.log("outer done")`: Prints `"outer done"`.
- outer() finishes, its EC is **destroyed** and popped off the stack.

**8) Back in GEC (Phase 2 continues):**
- `console.log("program done")`: Prints `"program done"`.
- Program finishes, GEC is popped off. Call Stack is empty.

---

## Key Takeaways

- When a JS program runs, a **Global Execution Context** is created and pushed onto the **Call Stack**. This is always the first and bottom-most entry on the stack.
- Every Execution Context is created in **two phases**: the **Memory Creation Phase** (allocates memory, variables get `undefined`, functions get their full code) and the **Code Execution Phase** (runs code line by line, assigns values, invokes functions).
- Every **function invocation** creates a **new, independent Execution Context** with its own memory and code phases. A function declaration does NOT create an EC -- only invocation does.
- When a function **finishes executing**, its Execution Context is **completely destroyed** (popped off the Call Stack), and all its local variables are gone.
- The **Call Stack** is a LIFO data structure that manages the ordering of Execution Contexts. The context on top is the currently running one. It is also called: Execution Context Stack, Program Stack, Control Stack, Runtime Stack, Machine Stack.
- Understanding these two phases is the foundation for understanding **hoisting** (why you can use functions before declaring them) and **variable scoping** (why each function has its own isolated variables).
- **Stack overflow** occurs when too many Execution Contexts are pushed onto the Call Stack (typically from infinite recursion).
