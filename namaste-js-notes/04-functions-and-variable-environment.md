# 04 - How Functions Work in JS & Variable Environment

## Concept Summary

Every function invocation in JavaScript creates its own **Execution Context** with its own **Variable Environment** (memory). Variables declared inside a function are **local** to that function's Execution Context -- they are created when the function is called and **destroyed** when the function returns. This means that each call to a function gets a completely fresh set of variables, entirely independent from any other call to the same function or from the global scope. Understanding this mechanism is essential for mastering scope, closures, recursion, and avoiding bugs related to variable naming conflicts.

---

## Core Concepts

### 1. Each Function Invocation Creates Its Own Variable Environment

When a function is invoked, a new Execution Context is created. That EC has its own **Variable Environment** -- a completely independent memory space where the function's parameters and local variables live.

```
function add(a, b) {
    var result = a + b;
    return result;
}

var sum1 = add(3, 4);    // Creates EC #1 with its own { a: 3, b: 4, result: 7 }
var sum2 = add(10, 20);  // Creates EC #2 with its own { a: 10, b: 20, result: 30 }
```

EC #1 and EC #2 are **completely separate**. The `a`, `b`, and `result` in EC #1 have nothing to do with the `a`, `b`, and `result` in EC #2.

```
EC #1 (add(3, 4)):                    EC #2 (add(10, 20)):
+--------------------+                +--------------------+
| Variable Env       |                | Variable Env       |
| a      : 3         |                | a      : 10        |
| b      : 4         |                | b      : 20        |
| result : 7         |                | result : 30        |
+--------------------+                +--------------------+
     (destroyed                            (destroyed
      after return)                         after return)
```

### 2. Variable Lifecycle Inside a Function

Variables inside a function go through a complete lifecycle within the function's Execution Context:

```
Function Invocation
       |
       v
+-------------------------------+
|  PHASE 1: Memory Creation     |
|  - Parameters: undefined      |
|  - Local vars: undefined      |
|  - Inner functions: {fn code} |
+-------------------------------+
       |
       v
+-------------------------------+
|  PHASE 2: Code Execution      |
|  - Parameters = arg values    |
|  - Vars = assigned values     |
|  - Code runs line by line     |
+-------------------------------+
       |
       v
+-------------------------------+
|  FUNCTION RETURNS              |
|  - Return value sent to caller |
|  - EC is DESTROYED             |
|  - All local variables GONE    |
|  - Memory is freed (GC)       |
+-------------------------------+
```

### 3. Variables Are Scoped to Their Execution Context

A variable declared inside a function is **not accessible** from outside that function. Conversely, a function **can access** variables from its outer (enclosing) scope through the scope chain.

```
GLOBAL EC:
+----------------------------------------------+
|  Variable Environment:                       |
|    globalVar = "I'm global"                  |
|    outer = <function>                        |
|                                              |
|  OUTER's EC (when called):                   |
|  +----------------------------------------+  |
|  |  Variable Environment:                 |  |
|  |    outerVar = "I'm in outer"           |  |
|  |    inner = <function>                  |  |
|  |                                        |  |
|  |  INNER's EC (when called):             |  |
|  |  +----------------------------------+  |  |
|  |  |  Variable Environment:           |  |  |
|  |  |    innerVar = "I'm in inner"     |  |  |
|  |  |                                  |  |  |
|  |  |  Can access:                     |  |  |
|  |  |    innerVar  (own scope)         |  |  |
|  |  |    outerVar  (parent scope)      |  |  |
|  |  |    globalVar (global scope)      |  |  |
|  |  +----------------------------------+  |  |
|  |                                        |  |
|  |  Can access:                           |  |
|  |    outerVar   (own scope)              |  |
|  |    globalVar  (parent scope)           |  |
|  |  CANNOT access:                        |  |
|  |    innerVar   (child scope -- NO!)     |  |
|  +----------------------------------------+  |
|                                              |
|  Can access:                                 |
|    globalVar  (own scope)                    |
|  CANNOT access:                              |
|    outerVar, innerVar (nested scopes -- NO!) |
+----------------------------------------------+
```

### 4. Variable Lookup: The Scope Chain

When JavaScript encounters a variable name, it follows this lookup order:

```
Variable 'x' is referenced inside a function:

Step 1:  Look in the CURRENT function's Variable Environment
           --> Found? Use it. Stop.
           --> Not found? Go to Step 2.

Step 2:  Look in the OUTER (enclosing) function's Variable Environment
           --> Found? Use it. Stop.
           --> Not found? Go to Step 3.

Step 3:  Continue going outward through enclosing scopes...
           --> Keep going until you reach the Global scope.

Step 4:  Look in the GLOBAL Variable Environment
           --> Found? Use it. Stop.
           --> Not found? ReferenceError: x is not defined
```

This chain of lookups from inner to outer scopes is called the **Scope Chain**.

### 5. Call Stack with Multiple Nested Function Calls

```javascript
var x = 10;

function a() {
    var y = 20;
    function b() {
        var z = 30;
        console.log(x + y + z);
    }
    b();
}

a();
```

Call Stack progression with Variable Environments:

```
STEP 1: Program starts       STEP 2: a() called          STEP 3: b() called
+-------------------+        +-------------------+       +-------------------+
|                   |        |                   |       |  b() EC           |
|                   |        |                   |       |  VarEnv: {z: 30}  |
|                   |        |                   |       +-------------------+
|                   |        |  a() EC           |       |  a() EC           |
|                   |        |  VarEnv: {y: 20,  |       |  VarEnv: {y: 20,  |
|                   |        |          b: fn}   |       |          b: fn}   |
+-------------------+        +-------------------+       +-------------------+
|  GEC              |        |  GEC              |       |  GEC              |
|  VarEnv: {x: 10,  |        |  VarEnv: {x: 10,  |       |  VarEnv: {x: 10,  |
|           a: fn}  |        |           a: fn}  |       |           a: fn}  |
+-------------------+        +-------------------+       +-------------------+

STEP 4: console.log in b()   STEP 5: b() returns         STEP 6: a() returns
                              +-------------------+
b() looks for x:              |                   |       +-------------------+
  b's VarEnv? No              +-------------------+       |                   |
  a's VarEnv? No              |  a() EC           |       +-------------------+
  GEC's VarEnv? Yes! x=10    |  VarEnv: {y: 20}  |       |  GEC              |
                              +-------------------+       |  VarEnv: {x: 10}  |
b() looks for y:              |  GEC              |       +-------------------+
  b's VarEnv? No              |  VarEnv: {x: 10}  |
  a's VarEnv? Yes! y=20      +-------------------+       STEP 7: Program ends
                              b's EC destroyed,            +-------------------+
b() looks for z:              z is gone                    |      empty        |
  b's VarEnv? Yes! z=30                                   +-------------------+
                              a continues after b()
x + y + z = 10 + 20 + 30     a() returns, its EC
= 60                          destroyed, y and b gone
```

### 6. Execution Context Destruction -- What Happens to Variables

When a function returns and its Execution Context is destroyed:

```
BEFORE DESTRUCTION:                  AFTER DESTRUCTION:
+----------------------------+       +----------------------------+
|  Function EC               |       |                            |
|  +----------------------+  |       |     (nothing)              |
|  | Variable Environment |  |       |                            |
|  | a: 10                |  |  ==>  |  All variables (a, b, c)  |
|  | b: "hello"           |  |       |  are removed from memory.  |
|  | c: [1, 2, 3]         |  |       |  They are eligible for     |
|  +----------------------+  |       |  garbage collection.       |
|  | Code Component       |  |       |                            |
|  +----------------------+  |       |                            |
+----------------------------+       +----------------------------+

The ONLY thing that survives is the return value,
which is passed back to the calling Execution Context.
```

**Exception: Closures.** If an inner function forms a closure over a variable, that variable is NOT garbage collected even after the outer function's EC is destroyed. This is covered in a later chapter.

---

## Code Examples

### Example 1: Basic - Independent Variable Environments

```javascript
var x = 10;

function changeX() {
    var x = 100;
    console.log("Inside function: x =", x);
}

changeX();
console.log("Outside function: x =", x);

// Output:
// Inside function: x = 100
// Outside function: x = 10
//
// Explanation:
// The 'x' inside changeX() is a LOCAL variable in changeX's Variable Environment.
// It is a COMPLETELY DIFFERENT variable from the global 'x'.
// When changeX() finishes, its EC is destroyed along with its local 'x = 100'.
// The global 'x' was never touched -- it remains 10.
```

### Example 2: Basic - Function Parameters Create Local Variables

```javascript
var num = 5;

function modify(num) {
    num = num + 10;
    console.log("Inside: num =", num);    // 15
}

modify(num);
console.log("Outside: num =", num);       // 5

// Output:
// Inside: num = 15
// Outside: num = 5
//
// Explanation:
// The parameter 'num' in modify() creates a LOCAL variable in modify's EC.
// It receives a COPY of the value (5) from the global 'num'.
// Modifying the local 'num' does NOT affect the global 'num'.
// When modify() returns, its EC (including local 'num = 15') is destroyed.
// The global 'num' remains 5.
//
// IMPORTANT: This is because primitives (numbers, strings, booleans) are
// passed by VALUE. Objects and arrays are passed by reference (different behavior).
```

### Example 3: Intermediate - Same Function Called Multiple Times

```javascript
function counter() {
    var count = 0;
    count++;
    return count;
}

var a = counter();   // count starts at 0, incremented to 1, returns 1. EC destroyed.
var b = counter();   // count starts at 0 AGAIN, incremented to 1, returns 1. EC destroyed.
var c = counter();   // count starts at 0 AGAIN, incremented to 1, returns 1. EC destroyed.

console.log(a, b, c);  // 1 1 1

// Output: 1 1 1
//
// Why not 1 2 3?
// Each call to counter() creates a BRAND NEW Execution Context.
// Each EC has its own Variable Environment with its own 'count'.
// 'count' starts at 0 every time because:
//   Phase 1: count = undefined
//   Phase 2: count = 0, then count++ makes it 1
// When the function returns, the EC (and its count) is DESTROYED.
// The next call starts completely fresh.
```

### Example 4: Intermediate - Variable Environments Are Independent

```javascript
function createPerson(name, age) {
    var greeting = "Hello, I am " + name;
    var info = name + " is " + age + " years old";
    console.log(greeting);
    return info;
}

var person1 = createPerson("Alice", 30);
// EC for this call:
// Variable Env: { name: "Alice", age: 30, greeting: "Hello, I am Alice", info: "Alice is 30 years old" }
// Prints: "Hello, I am Alice"
// Returns: "Alice is 30 years old"
// EC DESTROYED

var person2 = createPerson("Bob", 25);
// COMPLETELY NEW EC:
// Variable Env: { name: "Bob", age: 25, greeting: "Hello, I am Bob", info: "Bob is 25 years old" }
// Prints: "Hello, I am Bob"
// Returns: "Bob is 25 years old"
// EC DESTROYED

console.log(person1);  // "Alice is 30 years old"
console.log(person2);  // "Bob is 25 years old"

// Output:
// "Hello, I am Alice"
// "Hello, I am Bob"
// "Alice is 30 years old"
// "Bob is 25 years old"
//
// The two calls to createPerson have completely independent Variable Environments.
// Alice's greeting doesn't affect Bob's greeting. They are in separate memory spaces.
```

### Example 5: Intermediate - Nested Functions and Variable Lookup

```javascript
var color = "red";

function outer() {
    var color = "blue";

    function inner() {
        console.log(color);  // Which 'color'?
    }

    inner();
}

outer();

// Output: "blue"
//
// When inner() executes console.log(color):
//   Step 1: Look in inner()'s Variable Environment --> No 'color' declared there
//   Step 2: Look in outer()'s Variable Environment --> Found! color = "blue"
//   Uses "blue" from outer's scope.
//
// The global 'color = "red"' is NEVER reached because the scope chain
// found 'color' in the immediate outer scope first.
```

### Example 6: Intermediate - Scope Chain Demonstration

```javascript
var a = 1;

function levelOne() {
    var b = 2;

    function levelTwo() {
        var c = 3;

        function levelThree() {
            var d = 4;
            console.log(a + b + c + d);
            // a: not in levelThree --> not in levelTwo --> not in levelOne --> found in GEC (1)
            // b: not in levelThree --> not in levelTwo --> found in levelOne (2)
            // c: not in levelThree --> found in levelTwo (3)
            // d: found in levelThree (4)
            // Result: 1 + 2 + 3 + 4 = 10
        }

        levelThree();
    }

    levelTwo();
}

levelOne();

// Output: 10
//
// Call Stack at maximum depth:
// +------------------+
// | levelThree() EC  |  VarEnv: { d: 4 }
// +------------------+
// | levelTwo() EC    |  VarEnv: { c: 3, levelThree: fn }
// +------------------+
// | levelOne() EC    |  VarEnv: { b: 2, levelTwo: fn }
// +------------------+
// | GEC              |  VarEnv: { a: 1, levelOne: fn }
// +------------------+
//
// Each function can access its own variables AND all variables
// in its enclosing scopes (the scope chain goes outward to GEC).
```

### Example 7: Tricky - Variable Shadowing

```javascript
var x = "global";

function test() {
    var x = "local";       // This 'x' SHADOWS the global 'x'
    console.log(x);        // "local"

    function nested() {
        var x = "nested";  // This 'x' SHADOWS both outer 'x' variables
        console.log(x);    // "nested"
    }

    nested();
    console.log(x);        // "local" (nested's x was destroyed when nested returned)
}

test();
console.log(x);            // "global" (test's x was destroyed when test returned)

// Output:
// "local"
// "nested"
// "local"
// "global"
//
// Each function has its own 'x' in its own Variable Environment.
// The inner 'x' SHADOWS (hides) the outer 'x'.
// When each function returns, its 'x' is destroyed, and the outer 'x' is unaffected.
```

### Example 8: Tricky - Modification Without Declaration

```javascript
var x = 10;

function modifyGlobal() {
    x = 20;  // No var/let/const -- this modifies the GLOBAL x!
    console.log("Inside:", x);
}

console.log("Before:", x);    // 10
modifyGlobal();
console.log("After:", x);     // 20

// Output:
// Before: 10
// Inside: 20
// After: 20
//
// CRUCIAL DIFFERENCE from Example 1:
// In Example 1, we had "var x = 100" inside the function (DECLARATION + assignment).
// Here, we have "x = 20" with NO declaration keyword.
//
// Without var/let/const, JS looks up the scope chain for an existing 'x'.
// It finds 'x' in the Global EC and MODIFIES it directly.
// No new local variable is created in modifyGlobal's Variable Environment.
// So the global x is changed from 10 to 20.
```

### Example 9: Tricky - Execution Context Lifecycle with Multiple Functions

```javascript
var a = 1;

function first() {
    var a = 2;
    second();
    console.log("first: a =", a);
}

function second() {
    var a = 3;
    third();
    console.log("second: a =", a);
}

function third() {
    var a = 4;
    console.log("third: a =", a);
}

first();
console.log("global: a =", a);

// Output:
// third: a = 4
// second: a = 3
// first: a = 2
// global: a = 1
//
// Trace:
// GEC Phase 1: a = undefined, first = fn, second = fn, third = fn
// GEC Phase 2: a = 1
//
// first() called:
//   first's EC: a = 2 (local)
//   second() called from inside first:
//     second's EC: a = 3 (local)
//     third() called from inside second:
//       third's EC: a = 4 (local)
//       Prints "third: a = 4"
//       third's EC DESTROYED (a = 4 is gone)
//     Back in second's EC: a is still 3
//     Prints "second: a = 3"
//     second's EC DESTROYED (a = 3 is gone)
//   Back in first's EC: a is still 2
//   Prints "first: a = 2"
//   first's EC DESTROYED (a = 2 is gone)
// Back in GEC: a is still 1
// Prints "global: a = 1"
//
// KEY INSIGHT: Even though there are four different variables all named 'a',
// they are in four separate Variable Environments and NEVER interfere with each other.
```

### Example 10: Tricky - Step-by-Step Walkthrough with Return Values

```javascript
var x = 1;

function addOne(num) {
    var result = num + 1;
    return result;
}

function addTwo(num) {
    var result = addOne(num) + 1;   // Calls addOne first!
    return result;
}

var answer = addTwo(x);
console.log(answer);  // ?

// Let's trace through EVERY step:
//
// === GEC Phase 1 (Memory) ===
// x      : undefined
// addOne : function addOne(num) { ... }
// addTwo : function addTwo(num) { ... }
// answer : undefined
//
// === GEC Phase 2 (Code) ===
// x = 1
// (function declarations already stored, skip)
// answer = addTwo(x) --> addTwo(1) is called
//
//   === addTwo(1) EC Phase 1 ===
//   num    : undefined
//   result : undefined
//
//   === addTwo(1) EC Phase 2 ===
//   num = 1
//   result = addOne(num) + 1  --> must call addOne(1) first!
//
//     === addOne(1) EC Phase 1 ===
//     num    : undefined
//     result : undefined
//
//     === addOne(1) EC Phase 2 ===
//     num = 1
//     result = 1 + 1 = 2
//     return 2  --> addOne's EC DESTROYED, returns 2 to addTwo
//
//   Back in addTwo's EC Phase 2:
//   result = 2 + 1 = 3
//   return 3  --> addTwo's EC DESTROYED, returns 3 to GEC
//
// Back in GEC Phase 2:
// answer = 3
// console.log(3) --> prints 3
//
// CALL STACK at maximum depth:
// +------------+
// | addOne(1)  |  num: 1, result: 2
// +------------+
// | addTwo(1)  |  num: 1, result: waiting for addOne...
// +------------+
// |    GEC     |  x: 1, answer: waiting for addTwo...
// +------------+

// Output: 3
```

---

## Edge Cases & Gotchas

### Gotcha 1: `var` Without Declaration in Non-Strict Mode Creates Global Variables

```javascript
function leaky() {
    secret = "oops";  // No var/let/const!
}

leaky();
console.log(secret);  // "oops" -- accessible globally!

// In non-strict mode, assigning to an undeclared variable creates a
// GLOBAL variable (property on the window/global object).
// This is one of JavaScript's most dangerous gotchas.
// Always use 'use strict' to prevent this:

function safe() {
    "use strict";
    secret2 = "oops";  // ReferenceError: secret2 is not defined
}
```

### Gotcha 2: Objects and Arrays Are Passed by Reference

```javascript
var arr = [1, 2, 3];

function modify(array) {
    array.push(4);       // Modifies the ORIGINAL array!
    console.log(array);  // [1, 2, 3, 4]
}

modify(arr);
console.log(arr);        // [1, 2, 3, 4]  -- The original is modified!

// Unlike primitives (numbers, strings), objects and arrays are passed by reference.
// The parameter 'array' in modify() points to the SAME array in memory as 'arr'.
// Mutating it inside the function affects the original.
//
// To avoid this, you can pass a copy:
// modify([...arr])  or  modify(arr.slice())
```

### Gotcha 3: Return Value When No Return Statement

```javascript
function noReturn() {
    var x = 10;
    // No return statement
}

var result = noReturn();
console.log(result);  // undefined

// When a function does not have an explicit return statement,
// it implicitly returns 'undefined'.
// The EC is still destroyed, and the return value is undefined.
```

### Gotcha 4: Variables Declared in a Loop Body

```javascript
function loopExample() {
    for (var i = 0; i < 3; i++) {
        var message = "Count: " + i;
    }

    // Both 'i' and 'message' are accessible here!
    console.log(i);        // 3
    console.log(message);  // "Count: 2"
}

loopExample();

// 'var' is function-scoped, not block-scoped.
// Both 'i' and 'message' exist in loopExample's Variable Environment.
// They are NOT confined to the for loop block.
//
// With 'let', they WOULD be block-scoped:
function loopExampleLet() {
    for (let i = 0; i < 3; i++) {
        let message = "Count: " + i;
    }
    // console.log(i);       // ReferenceError
    // console.log(message); // ReferenceError
}
```

### Gotcha 5: Nested Functions Can Access Outer Variables Even After Outer Returns (Closures Preview)

```javascript
function outer() {
    var count = 0;

    function inner() {
        count++;
        console.log(count);
    }

    return inner;  // Returns the function itself, not the result
}

var fn = outer();  // outer's EC is "destroyed" but...
fn();  // 1
fn();  // 2
fn();  // 3

// Wait -- didn't we say variables are destroyed when EC is destroyed?
// This is the exception: CLOSURES.
// inner() forms a closure over 'count'.
// Even though outer()'s EC is gone, 'count' persists because inner
// still references it. The garbage collector cannot collect 'count'
// because there is still a live reference to it (through fn/inner).
//
// This is a PREVIEW. Closures are covered in depth in a later chapter.
// For now, understand that this is the ONE exception to the rule that
// variables die when their EC is destroyed.
```

---

## Interview Questions with Model Answers

### Q1: What is a Variable Environment and how does it relate to function calls?

**Model Answer:**
A Variable Environment is the **memory component** of an Execution Context. It is where all variables, function declarations, and function parameters for that specific context are stored as key-value pairs.

Every function call creates a **new Execution Context** with its **own Variable Environment**. This means:

1. Each function call has an **independent set of variables**. If you call the same function twice, each call gets its own Variable Environment -- variables in Call 1 do not affect variables in Call 2.

2. Variables in the Variable Environment go through two phases:
   - **Phase 1 (Memory Creation)**: Parameters and `var` variables are set to `undefined`; function declarations are stored entirely.
   - **Phase 2 (Code Execution)**: Parameters receive argument values; variables get their assigned values through code execution.

3. When the function **returns**, its Execution Context is **destroyed**, and all variables in its Variable Environment are eligible for garbage collection (except those captured by closures).

4. Variables in a function's Variable Environment are **not accessible** from outside that function. This is the basis of **variable scoping** in JavaScript.

### Q2: Why does calling the same function multiple times not share variables between calls?

**Model Answer:**
Because each function invocation creates a **completely new and independent Execution Context** with its own Variable Environment. Here is a concrete example:

```javascript
function counter() {
    var count = 0;
    count++;
    return count;
}
counter();  // Returns 1 -- EC created, count = 0, count++, returns 1, EC destroyed
counter();  // Returns 1 -- NEW EC, NEW count = 0, count++, returns 1, EC destroyed
counter();  // Returns 1 -- NEW EC, NEW count = 0, count++, returns 1, EC destroyed
```

Each call creates a fresh EC where `count` starts as `undefined` (Phase 1), then gets assigned `0` (Phase 2), then gets incremented to `1`, then the function returns `1` and the EC is destroyed along with its `count`. The next call starts the entire process over with a brand new `count`.

The `count` from Call 1 and the `count` from Call 2 are **different variables** in **different memory spaces** (different Variable Environments). They happen to share the same name, but that is purely syntactic -- they are as independent as variables in two completely different functions.

To make a variable **persist** across calls, you would need either: (a) a variable in an outer scope (like global), or (b) a closure.

### Q3: Explain what happens to variables when a function finishes executing.

**Model Answer:**
When a function finishes executing (either by reaching a `return` statement or hitting the end of the function body), the following happens in order:

1. **The return value is determined**: If there is an explicit `return value`, that value is computed. If there is no `return` statement, the return value is `undefined`.

2. **The return value is sent to the calling context**: The value is placed back into the calling Execution Context, specifically into whatever expression or variable was waiting for it.

3. **The Execution Context is destroyed**: The function's entire EC is removed (popped off the Call Stack). This includes its Variable Environment with all local variables and parameters.

4. **Garbage collection eligibility**: All variables that were in the destroyed Variable Environment become eligible for garbage collection, meaning the JS engine can free that memory. However, variables that are referenced by a closure are **not** garbage collected -- they persist as long as the closure exists.

5. **Control returns to the caller**: The Execution Context that is now on top of the Call Stack resumes execution from where it left off (right after the function call).

### Q4: What is variable shadowing? Give an example and explain using Variable Environments.

**Model Answer:**
Variable shadowing occurs when a variable declared in an inner scope has the **same name** as a variable in an outer scope. The inner variable "shadows" (hides) the outer one within that inner scope.

```javascript
var name = "Global";

function greet() {
    var name = "Local";  // This shadows the global 'name'
    console.log(name);   // "Local"
}

greet();
console.log(name);  // "Global"
```

Using Variable Environments to explain:

- **GEC's Variable Environment**: `{ name: "Global", greet: fn }`
- **greet()'s Variable Environment**: `{ name: "Local" }`

When `console.log(name)` runs inside `greet()`, JavaScript looks for `name` in greet's Variable Environment first. It finds `name: "Local"` and uses it. It **never looks further** up the scope chain because it already found `name` in the local scope.

When `console.log(name)` runs in the global scope (after `greet()` returns), greet's EC is destroyed. JavaScript looks in the GEC's Variable Environment and finds `name: "Global"`.

The two `name` variables are completely independent -- they exist in separate Variable Environments and never interfere with each other.

### Q5: Trace through this code and explain the output, describing the Call Stack and Variable Environments at each step.

```javascript
var x = 10;

function a() {
    var x = 20;
    b();
    console.log(x);
}

function b() {
    console.log(x);
}

a();
```

**Model Answer:**
The output is:
```
10
20
```

Here is the detailed trace:

**GEC Phase 1 (Memory):** `x: undefined, a: fn, b: fn`

**GEC Phase 2 (Code):** `x = 10`, then `a()` is called.

**a() EC Phase 1:** `x: undefined`
**a() EC Phase 2:** `x = 20`, then `b()` is called from inside `a`.

**Call Stack:** `[GEC, a()]`

**b() EC Phase 1:** (no local variables)
**b() EC Phase 2:** `console.log(x)` -- JavaScript looks for `x` in b's Variable Environment. Not found. Now, here is the critical part: **JavaScript follows the LEXICAL scope chain, not the call stack.** Function `b` was **defined** in the global scope (not inside `a`), so its outer lexical environment is the **GEC**, not `a`'s EC. JavaScript finds `x = 10` in the GEC. Prints `10`.

**Call Stack:** `[GEC, a(), b()]`

**b() returns:** b's EC is destroyed. Call Stack: `[GEC, a()]`

Back in a(): `console.log(x)` -- looks in a's Variable Environment, finds `x = 20`. Prints `20`.

**a() returns:** a's EC is destroyed. Call Stack: `[GEC]`

Program ends. GEC is popped.

**The key insight here is that the scope chain follows LEXICAL (where the function was written) scoping, NOT dynamic (where the function was called) scoping.** `b()` is defined in the global scope, so it looks up variables through the global scope chain, even though it was called from inside `a()`.

---

## Key Takeaways

- **Every function invocation creates a new Execution Context** with its own independent **Variable Environment**. Variables inside a function are local to that specific invocation.
- **Variables are born in Phase 1** (as `undefined` for `var`, argument values for parameters) and **die when the EC is destroyed** (when the function returns). Each call starts fresh.
- **Calling the same function N times creates N separate Variable Environments**. Variables from one call do not persist to the next call. This is why a simple counter variable inside a function always resets.
- **Variable shadowing** occurs when a local variable has the same name as an outer variable. The local one takes precedence within its scope, and the outer one is unaffected.
- **The scope chain** follows **lexical scoping** -- it looks up variables based on where the function was **written** in the code, not where it was **called**. This is a critical distinction.
- **Without a declaration keyword** (`var`/`let`/`const`), an assignment inside a function modifies an existing variable from an outer scope (or creates a global in non-strict mode). Always use declaration keywords.
- **Primitives are passed by value** (the function gets a copy), while **objects and arrays are passed by reference** (the function gets a pointer to the same data).
- **Closures are the exception** to the rule that variables die with their EC. If an inner function references an outer variable, that variable persists even after the outer function returns. This is covered in depth later.
- Understanding Variable Environments is the foundation for understanding **scope**, **closures**, **the module pattern**, and **data privacy** in JavaScript.
