# 01 - How JavaScript Works

## Concept Summary

JavaScript is a **synchronous, single-threaded** language. This single sentence is the foundation upon which every advanced JS concept is built. "Synchronous" means code is executed **one line at a time, in order**. "Single-threaded" means JavaScript has **only one call stack** -- it can do only one thing at a time. Everything in JavaScript happens inside an **Execution Context**, which is the environment where JS code is evaluated and executed.

Understanding the Execution Context is the key to understanding hoisting, scope, closures, the `this` keyword, and the event loop. If you master this concept, every other JavaScript concept becomes significantly easier to reason about.

---

## Core Concepts

### 1. JavaScript is Synchronous and Single-Threaded

- **Single-threaded**: JS has one call stack, one memory heap, and executes one instruction at a time.
- **Synchronous**: By default, code runs line by line, top to bottom. The next line does not execute until the current line has finished.
- Asynchronous behavior (setTimeout, Promises, fetch) does exist, but it is handled **outside** the JS engine by the browser/runtime environment (Web APIs, callback queue, microtask queue). The JS engine itself remains single-threaded.

### 2. The Execution Context

The Execution Context is the **most fundamental concept** in JavaScript. Think of it as a big box or container in which JavaScript code is executed.

Every Execution Context has exactly **two components**:

| Component | Also Known As | What It Does |
|-----------|---------------|--------------|
| **Memory Component** | Variable Environment | Stores variables and function declarations as **key-value pairs** |
| **Code Component** | Thread of Execution | Executes code **one line at a time**, in order |

### 3. ASCII Diagram of an Execution Context

```
+---------------------------------------------------------------+
|                     EXECUTION CONTEXT                         |
+-----------------------------+---------------------------------+
|    MEMORY COMPONENT         |       CODE COMPONENT            |
|   (Variable Environment)    |    (Thread of Execution)        |
|                             |                                 |
|   key     :  value          |   Code is executed here         |
|   -------------------------  |   one line at a time,           |
|   a       :  10             |   in a specific order.          |
|   b       :  20             |                                 |
|   fn      :  {entire code}  |   Line 1  -->  executed         |
|   c       :  undefined      |   Line 2  -->  executed         |
|   ...     :  ...            |   Line 3  -->  executed         |
|                             |   ...                           |
+-----------------------------+---------------------------------+
```

**Left side (Memory):** Before any code runs, JavaScript scans the entire program and stores all variable and function declarations here. Variables declared with `var` are initially set to `undefined`. Function declarations are stored in their entirety (the whole function body).

**Right side (Code):** After memory allocation is complete, JavaScript begins executing code one line at a time from top to bottom. This is where assignments happen, expressions are evaluated, and functions are invoked.

### 4. Memory Component (Variable Environment) - Deep Dive

The Memory Component is essentially a set of key-value pairs:

```
+-----------------------------------+
|        VARIABLE ENVIRONMENT       |
+-----------------------------------+
|   KEY            |   VALUE        |
+------------------+----------------+
|   username       |   undefined    |   <-- var gets undefined initially
|   age            |   undefined    |   <-- var gets undefined initially
|   greet          |   f() {...}    |   <-- function gets entire code
|   PI             |   undefined    |   <-- even const, initially (in a special zone)
+------------------+----------------+
```

Key rules:
- **`var` declarations** --> stored with value `undefined`
- **Function declarations** --> stored with their **complete function body**
- **`let` and `const`** --> also stored, but in a separate memory space (Temporal Dead Zone -- covered later)
- **Function expressions / arrow functions** --> treated as variables, stored as `undefined` if using `var`

### 5. Code Component (Thread of Execution) - Deep Dive

The Thread of Execution is **strictly sequential**:

```
Thread of Execution
====================

   START
     |
     v
   Line 1:  var a = 10;          // assigns 10 to 'a' in memory
     |
     v
   Line 2:  var b = 20;          // assigns 20 to 'b' in memory
     |
     v
   Line 3:  var sum = a + b;     // evaluates a + b, assigns 30 to 'sum'
     |
     v
   Line 4:  console.log(sum);    // outputs 30
     |
     v
   END
```

There is **no parallelism** here. Line 2 does not begin until Line 1 is completely finished.

### 6. How This Relates to the Call Stack

The **Call Stack** is a stack data structure that keeps track of which Execution Context is currently running.

```
CALL STACK (also called Execution Context Stack)
=================================================

  When program starts:
  +-------------------+
  |                   |
  |                   |
  |                   |
  | Global Execution  |  <-- GEC is pushed first (always at the bottom)
  +-------------------+

  When a function is called:
  +-------------------+
  | Function EC (fn1) |  <-- New EC pushed on top
  +-------------------+
  | Global Execution  |
  +-------------------+

  When fn1 finishes:
  +-------------------+
  |                   |  <-- fn1's EC is popped off
  +-------------------+
  | Global Execution  |
  +-------------------+

  When program ends:
  +-------------------+
  |                   |  <-- GEC is also popped, stack is empty
  +-------------------+
```

- The **Global Execution Context (GEC)** is always at the bottom of the call stack.
- Every time a function is **invoked**, a new Execution Context is created and **pushed** onto the stack.
- When a function **returns** (finishes), its Execution Context is **popped** off the stack.
- When the stack is empty, the program has finished executing.
- The call stack ensures that JavaScript always knows **which function is currently running** and **where to return** after a function completes.

---

## Code Examples

### Example 1: Basic - Understanding Synchronous Execution

```javascript
// JavaScript executes this code line by line, top to bottom.
// No line runs until the previous line has completed.

var a = 2;        // Line 1: Memory already has 'a' as undefined, now assigns 2
var b = 4;        // Line 2: Memory already has 'b' as undefined, now assigns 4
var sum = a + b;  // Line 3: Evaluates 2 + 4, assigns 6 to 'sum'

console.log(sum); // Line 4: Outputs 6

// Output: 6
```

**What happened behind the scenes:**
1. **Memory Creation Phase**: `a = undefined`, `b = undefined`, `sum = undefined`
2. **Code Execution Phase**: `a = 2`, then `b = 4`, then `sum = 6`, then `console.log(6)`

### Example 2: Intermediate - Variable Environment in Action

```javascript
var x = 10;

function double(n) {
    var result = n * 2;
    return result;
}

var output = double(x);
console.log(output);

// Output: 20
```

**Step-by-step Execution Context breakdown:**

```
PHASE 1 - Memory Creation (Global EC):
  x      : undefined
  double : function double(n) { ... }   // entire function code stored
  output : undefined

PHASE 2 - Code Execution (Global EC):
  x = 10
  double is already stored (skip)
  output = double(x)  --> This INVOKES a function!
      --> A NEW Execution Context is created for 'double'

      PHASE 1 - Memory Creation (double's EC):
        n      : undefined
        result : undefined

      PHASE 2 - Code Execution (double's EC):
        n = 10           // argument value assigned
        result = 10 * 2  // result = 20
        return result    // returns 20, this EC is DESTROYED

  output = 20  (returned value)
  console.log(20)  --> prints 20
```

### Example 3: Tricky - Synchronous Behavior Proof

```javascript
console.log("Start");

function taskA() {
    console.log("Task A running");
}

function taskB() {
    console.log("Task B running");
}

taskA();
console.log("Between tasks");
taskB();
console.log("End");

// Output:
// "Start"
// "Task A running"
// "Between tasks"
// "Task B running"
// "End"
//
// Explanation: Everything runs in the exact order it appears.
// There is NO interleaving. taskA() must fully complete
// before "Between tasks" is printed. This is synchronous execution.
```

### Example 4: Tricky - Single-Threaded Proof (Blocking)

```javascript
console.log("Before loop");

// This loop BLOCKS the single thread.
// Nothing else can run until this loop finishes.
for (var i = 0; i < 3000000000; i++) {
    // Intentionally empty - just burns CPU time
}

console.log("After loop");

// Output:
// "Before loop"
// (long pause - several seconds of blocking)
// "After loop"
//
// Explanation: Because JavaScript is single-threaded,
// this long-running loop BLOCKS everything. The second
// console.log cannot run until the loop has fully completed.
// In a browser, this would freeze the UI entirely.
```

### Example 5: Tricky Interview Question

```javascript
var a = 1;

function foo() {
    var a = 2;
    console.log(a);  // What prints here?
}

console.log(a);  // What prints here?
foo();
console.log(a);  // What prints here?

// Output:
// 1
// 2
// 1
//
// Explanation:
// Line "console.log(a)" at global level -> looks at Global EC memory -> a = 1
// foo() is called -> new EC created -> its memory has its own 'a' -> a = 2
// After foo() returns, its EC is destroyed. Back to Global EC -> a is still 1
// Each Execution Context has its OWN Variable Environment (memory).
// The 'a' inside foo() is a COMPLETELY DIFFERENT variable from the global 'a'.
```

---

## Edge Cases & Gotchas

### Gotcha 1: JavaScript is NOT Purely Synchronous in Practice

While the JS **engine** is synchronous and single-threaded, the **runtime environment** (browser or Node.js) provides Web APIs (setTimeout, fetch, DOM events) that enable asynchronous behavior. The key insight is:

```
+-----------------------------------------------------+
|  JavaScript Engine (V8, SpiderMonkey, etc.)          |
|  - Synchronous, single-threaded                     |
|  - Has ONE call stack                               |
+-----------------------------------------------------+
|  Runtime Environment (Browser / Node.js)            |
|  - Provides Web APIs / C++ APIs                     |
|  - Has Callback Queue, Microtask Queue              |
|  - Has Event Loop that feeds tasks to the call stack |
+-----------------------------------------------------+
```

So when an interviewer asks "Is JavaScript synchronous or asynchronous?" the precise answer is: **JavaScript itself (the engine) is synchronous and single-threaded. Asynchronous behavior is achieved through the runtime environment's APIs and the event loop.**

### Gotcha 2: Execution Context Is Not the Same as Scope

- **Execution Context** = the environment where code runs (created on invocation)
- **Scope** = where variables are accessible (determined at write-time / lexically)

They are related but distinct concepts. A function's Execution Context contains its Variable Environment, but scope also involves the **scope chain** (lexical environment chain).

### Gotcha 3: "Undefined" vs "Not Defined"

```javascript
var a;
console.log(a);  // undefined  (variable exists in memory, but no value assigned yet)
console.log(b);  // ReferenceError: b is not defined  (variable was never declared)
```

- **`undefined`**: The variable exists in the Memory Component but has not been assigned a value yet. This is a valid JavaScript value.
- **`not defined`**: The variable does not exist anywhere in the accessible memory. This causes a ReferenceError.

### Gotcha 4: The Execution Context Has a Third Component (Often Overlooked)

In addition to the Variable Environment and Thread of Execution, each Execution Context also has:
- **`this` binding** -- the value of `this` inside that context
- **Outer Environment Reference** -- a reference to the parent lexical environment (used for scope chain lookups)

These are sometimes grouped into what is formally called the **Lexical Environment**.

---

## Interview Questions with Model Answers

### Q1: Is JavaScript a synchronous or asynchronous language? Explain.

**Model Answer:**
JavaScript is fundamentally a **synchronous, single-threaded** language. The JavaScript engine (such as V8 in Chrome/Node.js) has a single call stack and executes one line of code at a time, in order. However, the **runtime environment** (browser or Node.js) provides asynchronous capabilities through Web APIs (like `setTimeout`, `fetch`, DOM event listeners), a callback queue, a microtask queue, and an event loop. These features are not part of the JS engine itself but part of the environment in which JS runs. So while JS code that you write is executed synchronously on a single thread, the environment around it enables asynchronous, non-blocking behavior.

### Q2: What is an Execution Context in JavaScript?

**Model Answer:**
An Execution Context is the environment in which JavaScript code is evaluated and executed. It is the most fundamental unit of execution in JS. Every Execution Context has two main components:

1. **Memory Component (Variable Environment)**: This stores all variables and function declarations as key-value pairs. During the memory creation phase, `var` variables are initialized to `undefined`, and function declarations are stored with their entire code body.

2. **Code Component (Thread of Execution)**: This is where the code is actually run, one line at a time, in a sequential order.

There are three types of Execution Contexts:
- **Global Execution Context (GEC)**: Created when the script first runs. There is only one GEC.
- **Function Execution Context (FEC)**: Created every time a function is invoked.
- **Eval Execution Context**: Created inside an `eval()` call (rarely used and discouraged).

### Q3: What is the difference between `undefined` and `not defined` in JavaScript?

**Model Answer:**
These are fundamentally different:

- **`undefined`**: This is a special value that JavaScript assigns to variables during the Memory Creation Phase of the Execution Context. When you declare `var x;`, the variable `x` exists in memory with the value `undefined`. It means "this variable exists but has no value assigned yet." `undefined` is a legitimate JavaScript primitive value with its own type (`typeof undefined === "undefined"`).

- **`not defined` (ReferenceError)**: This means the variable has never been declared anywhere in the accessible scope. Trying to access it throws a `ReferenceError: x is not defined`. The variable simply does not exist in any Variable Environment that JavaScript can reach through the scope chain.

This distinction is a direct consequence of how the Execution Context's Memory Creation Phase works: declared variables are allocated memory with `undefined`, but undeclared variables are not allocated any memory at all.

### Q4: Why is JavaScript called single-threaded? What are the implications?

**Model Answer:**
JavaScript is called single-threaded because it has only **one call stack**. This means it can execute only one piece of code at a time. The implications are:

1. **No parallelism in code execution**: Two functions cannot execute simultaneously within the same JS runtime.
2. **Blocking behavior**: If one operation takes a long time (like a heavy computation or synchronous I/O), it blocks everything else -- including UI rendering in the browser. This is why long-running synchronous code causes the browser to "freeze."
3. **Predictable execution order**: Since only one thing runs at a time, you always know the order in which your synchronous code will execute.
4. **Need for async patterns**: Because blocking is unacceptable for user experience and server performance, JavaScript relies on asynchronous patterns (callbacks, promises, async/await) powered by the event loop to handle I/O and time-consuming tasks without blocking the main thread.

### Q5: Explain the relationship between the Execution Context and the Call Stack.

**Model Answer:**
The Call Stack is a stack data structure that manages the order of Execution Contexts. Here is how they relate:

1. When a JS program starts, the **Global Execution Context (GEC)** is created and pushed onto the Call Stack.
2. Whenever a **function is invoked**, a new **Function Execution Context** is created and pushed on top of the stack. This becomes the "currently running" context.
3. When a function **finishes execution** (either hits a `return` statement or reaches the end), its Execution Context is **popped off** the stack, and control returns to the context beneath it.
4. When the program finishes, the GEC is also popped off, and the call stack becomes empty.

The Call Stack guarantees that JavaScript always knows:
- Which Execution Context is currently active (the one on top)
- Where to return after a function completes (the context below it on the stack)
- The complete chain of function calls that led to the current point of execution

The Call Stack is also known by several other names: Execution Context Stack, Program Stack, Control Stack, Runtime Stack, and Machine Stack.

---

## Key Takeaways

- **JavaScript is synchronous and single-threaded** -- it executes one command at a time, in a defined order. Asynchronous behavior is provided by the runtime environment, not the JS engine itself.
- **Everything runs inside an Execution Context**, which has two components: the **Memory Component** (Variable Environment) that stores key-value pairs, and the **Code Component** (Thread of Execution) that runs code line by line.
- **The Call Stack** manages the order of Execution Contexts. The Global Execution Context sits at the bottom; function Execution Contexts are pushed and popped as functions are called and returned.
- **`undefined`** is a real value assigned during the Memory Creation Phase; **`not defined`** is a ReferenceError indicating the variable was never declared.
- **Each Execution Context has its own Variable Environment** -- variables inside a function are independent from variables in other Execution Contexts, even if they share the same name.
- Understanding the Execution Context is the **foundation** for understanding hoisting, closures, scope chain, the `this` keyword, and virtually every other JavaScript concept.
