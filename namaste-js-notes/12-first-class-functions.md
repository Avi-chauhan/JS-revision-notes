# Episode 12: First-Class Functions ft. Anonymous Functions

## Concept Summary

In JavaScript, functions are **first-class citizens** (also called **first-class functions**). This means functions are treated like any other value -- they can be assigned to variables, passed as arguments, returned from other functions, and stored in data structures. This episode also clarifies the differences between function statements, function expressions, anonymous functions, and named function expressions -- distinctions that are critical for interviews and for understanding hoisting behavior.

---

## Core Concepts

### 1. Function Statement (aka Function Declaration)

A function statement (also called a function declaration) is the most traditional way to define a function. You use the `function` keyword followed by a name, parameters, and a body.

```js
// Function Statement / Function Declaration
function a() {
  console.log("a called");
}

a(); // "a called"
```

**Key trait:** Function statements are **hoisted**. The entire function definition is moved to the top of its scope during the memory creation phase. This means you can call the function *before* its declaration in the code.

```js
// This works perfectly fine!
greet(); // "Hello!"

function greet() {
  console.log("Hello!");
}
```

---

### 2. Function Expression

A function expression assigns a function to a variable. The function can be anonymous (no name) or named.

```js
// Function Expression (anonymous function assigned to variable b)
var b = function () {
  console.log("b called");
};

b(); // "b called"
```

**Key trait:** Function expressions are **NOT hoisted** the same way. During hoisting, the variable is hoisted but initialized to `undefined` (if `var`) -- the function assignment happens at runtime.

```js
// This will FAIL
b(); // TypeError: b is not a function

var b = function () {
  console.log("b called");
};
```

Why `TypeError` and not `ReferenceError`? Because `var b` IS hoisted and set to `undefined`. Calling `undefined()` throws a **TypeError**.

---

### 3. The Hoisting Difference -- The #1 Interview Distinction

```
+------------------------------------------------------------------+
|                    HOISTING BEHAVIOR                             |
+------------------------------------------------------------------+
|                                                                  |
|  MEMORY CREATION PHASE (before any code runs):                   |
|                                                                  |
|  Function Statement:                                             |
|    a  -->  function a() { console.log("a"); }   (FULL function)  |
|                                                                  |
|  Function Expression (var):                                      |
|    b  -->  undefined                            (just the var)   |
|                                                                  |
|  Function Expression (let/const):                                |
|    c  -->  [TDZ - cannot access]                (temporal dead)  |
|                                                                  |
+------------------------------------------------------------------+
|                                                                  |
|  CODE EXECUTION PHASE:                                           |
|                                                                  |
|  a() --> works! (function already in memory)                     |
|  b() --> TypeError: b is not a function (b is undefined)         |
|  c() --> ReferenceError: Cannot access 'c' before init (TDZ)    |
|                                                                  |
|  var b = function() { ... }  --> NOW b gets the function         |
|  const c = function() { ... } --> NOW c gets the function        |
|                                                                  |
|  b() --> works now                                               |
|  c() --> works now                                               |
|                                                                  |
+------------------------------------------------------------------+
```

```js
// ---- DEMO: Hoisting differences ----

// Calling BEFORE declaration/assignment:
a(); // "a called"       <-- works (function statement is hoisted)
// b(); // TypeError: b is not a function  (var b is undefined at this point)
// c(); // ReferenceError: Cannot access 'c' before initialization (TDZ)

function a() {
  console.log("a called");
}

var b = function () {
  console.log("b called");
};

const c = function () {
  console.log("c called");
};

// Calling AFTER declaration/assignment:
a(); // "a called"
b(); // "b called"
c(); // "c called"
```

---

### 4. Anonymous Functions

An anonymous function is a function **without a name**.

```js
// Anonymous function (no name after the 'function' keyword)
function () {
  console.log("I have no name");
}
```

**Important rule:** Anonymous functions **cannot** be used as standalone function statements. If you try, JavaScript throws a SyntaxError.

```js
// SyntaxError: Function statements require a function name
function () {
  console.log("this will fail");
}
```

Why? Because according to the ECMAScript specification, a function statement (declaration) **requires** a name. Without a name, the engine does not know how to store it in memory.

**Where CAN anonymous functions be used?**

Anonymous functions are used wherever functions are treated as **values** -- i.e., assigned to variables, passed as arguments, or used in IIFEs.

```js
// 1. In a function expression
var greet = function () {
  console.log("Hello");
};

// 2. As a callback
setTimeout(function () {
  console.log("Runs after 1 second");
}, 1000);

// 3. In an IIFE (Immediately Invoked Function Expression)
(function () {
  console.log("I run immediately");
})();

// 4. As an event handler
// document.addEventListener("click", function () {
//   console.log("clicked");
// });

// 5. In array methods
[1, 2, 3].map(function (x) {
  return x * 2;
});
```

---

### 5. Named Function Expression

A named function expression is a function expression where the function itself has a name.

```js
// Named Function Expression
var b = function xyz() {
  console.log("b called");
};

b();   // "b called"  <-- works fine
// xyz(); // ReferenceError: xyz is not defined
```

**Critical detail:** The name `xyz` is **NOT accessible** in the outer scope. It is only accessible **inside** the function body itself. The variable `b` is what you use to call the function externally.

```js
var b = function xyz() {
  console.log(typeof xyz); // "function" -- accessible INSIDE
  // xyz is useful for recursion from within:
  // xyz();  <-- would call itself recursively
};

b(); // logs: "function"

console.log(typeof xyz); // "undefined" -- NOT accessible outside
// xyz(); // ReferenceError: xyz is not defined
```

**Why use named function expressions?**

1. **Recursion:** The function can call itself by name without relying on the outer variable.
2. **Better stack traces:** When debugging, the function name appears in the call stack instead of `(anonymous)`.
3. **Self-documenting code:** The name describes what the function does.

```js
// Recursion with named function expression
var factorial = function fact(n) {
  if (n <= 1) return 1;
  return n * fact(n - 1); // 'fact' is accessible inside itself
};

console.log(factorial(5)); // 120
// fact(5); // ReferenceError: fact is not defined (not in outer scope)
```

```
+-----------------------------------------------------------+
|              NAMED FUNCTION EXPRESSION SCOPE               |
+-----------------------------------------------------------+
|                                                           |
|  Global Scope                                             |
|  +-------------------------------------------------------+|
|  |  var b = function xyz() {                             ||
|  |                                                       ||
|  |    xyz's own scope                                    ||
|  |    +-----------------------------------------------+  ||
|  |    |  'xyz' is ACCESSIBLE here                     |  ||
|  |    |  Can call xyz() for recursion                 |  ||
|  |    +-----------------------------------------------+  ||
|  |  }                                                    ||
|  |                                                       ||
|  |  b()   --> works                                      ||
|  |  xyz() --> ReferenceError (xyz not in this scope)     ||
|  +-------------------------------------------------------+|
+-----------------------------------------------------------+
```

---

### 6. First-Class Functions (First-Class Citizens)

The term **first-class functions** means that functions in JavaScript are treated like any other value. They are "first-class citizens" of the language. This is one of the most powerful features of JavaScript.

A language has first-class functions when functions can be:

1. **Assigned to variables**
2. **Passed as arguments** to other functions
3. **Returned from** other functions
4. **Stored in data structures** (arrays, objects, maps, etc.)

```
+-----------------------------------------------------------+
|            FIRST-CLASS FUNCTIONS: 4 ABILITIES              |
+-----------------------------------------------------------+
|                                                           |
|  1. ASSIGN to variable     var fn = function() { ... }    |
|                                                           |
|  2. PASS as argument       higherOrder(fn)                |
|                                                           |
|  3. RETURN from function   function bar() { return fn; }  |
|                                                           |
|  4. STORE in structures    [fn1, fn2]  { key: fn }        |
|                                                           |
+-----------------------------------------------------------+
|                                                           |
|  Because of these abilities, functions are called         |
|  "first-class citizens" in JavaScript.                    |
|                                                           |
+-----------------------------------------------------------+
```

#### 6a. Assigning functions to variables

```js
// A function is assigned to a variable, just like any other value
var sayHello = function () {
  console.log("Hello!");
};

sayHello(); // "Hello!"

// You can reassign it
var greet = sayHello;
greet(); // "Hello!"  (both point to the same function)
```

#### 6b. Passing functions as arguments to other functions

```js
function greetUser(name, formatterFn) {
  // 'formatterFn' is a function received as an argument
  var formatted = formatterFn(name);
  console.log("Hello, " + formatted + "!");
}

function toUpperCase(str) {
  return str.toUpperCase();
}

function addExclamation(str) {
  return str + "!!!";
}

greetUser("Avi", toUpperCase);      // "Hello, AVI!"
greetUser("Avi", addExclamation);   // "Hello, Avi!!!!"

// We passed 'toUpperCase' and 'addExclamation' as VALUES
// This is the heart of first-class functions
```

#### 6c. Returning functions from other functions

```js
function multiplier(factor) {
  // Returning a function from a function
  return function (number) {
    return number * factor;
  };
}

var double = multiplier(2);   // double is now a function
var triple = multiplier(3);   // triple is now a function

console.log(double(5));  // 10
console.log(triple(5));  // 15

// The returned function "closes over" the 'factor' variable (closure!)
```

#### 6d. Storing functions in data structures

```js
// Functions in an array
var operations = [
  function (a, b) { return a + b; },
  function (a, b) { return a - b; },
  function (a, b) { return a * b; },
  function (a, b) { return a / b; },
];

console.log(operations[0](10, 5)); // 15 (addition)
console.log(operations[2](10, 5)); // 50 (multiplication)

// Functions as object methods
var calculator = {
  add: function (a, b) { return a + b; },
  subtract: function (a, b) { return a - b; },
};

console.log(calculator.add(3, 4));      // 7
console.log(calculator.subtract(10, 4)); // 6
```

---

### 7. Arrow Functions (Brief)

Arrow functions (ES6+) are a more concise syntax for writing function expressions. They have a few important behavioral differences.

```js
// Traditional function expression
var add = function (a, b) {
  return a + b;
};

// Arrow function (concise)
var addArrow = (a, b) => a + b;

// Arrow function with body
var addArrowBody = (a, b) => {
  return a + b;
};

console.log(add(2, 3));          // 5
console.log(addArrow(2, 3));     // 5
console.log(addArrowBody(2, 3)); // 5
```

**Key differences from regular functions:**

| Feature              | Regular Function                  | Arrow Function                 |
|----------------------|-----------------------------------|--------------------------------|
| `this` binding       | Has its own `this`                | Inherits `this` from parent    |
| `arguments` object   | Has its own `arguments`           | No own `arguments`             |
| Can be constructor   | Yes (`new MyFunc()`)              | No (TypeError if used w/ new)  |
| Hoisting             | Declarations hoisted              | Never hoisted (expressions)    |
| `prototype` property | Yes                               | No                             |

```js
// Arrow functions do NOT have their own 'this'
var obj = {
  name: "Avi",
  // Regular function: 'this' refers to obj
  greetRegular: function () {
    console.log("Regular:", this.name);
  },
  // Arrow function: 'this' is inherited from enclosing scope (global/module)
  greetArrow: () => {
    console.log("Arrow:", this.name);
  },
};

obj.greetRegular(); // "Regular: Avi"
obj.greetArrow();   // "Arrow: undefined" (this != obj)
```

```js
// Arrow functions do NOT have their own 'arguments'
function regularFunc() {
  console.log(arguments); // Arguments [1, 2, 3]
}

var arrowFunc = () => {
  // console.log(arguments); // ReferenceError (or inherits from outer function)
};

regularFunc(1, 2, 3);
```

---

## Detailed Code Examples (Basic to Tricky)

### Example 1: Basic -- All Function Types Side by Side

```js
// Function Statement / Declaration
function funcStatement() {
  return "I am a function statement";
}

// Function Expression (anonymous)
var funcExpression = function () {
  return "I am a function expression";
};

// Named Function Expression
var namedFuncExpr = function myName() {
  return "I am a named function expression";
};

// Arrow Function
var arrowFunc = () => "I am an arrow function";

console.log(funcStatement());   // "I am a function statement"
console.log(funcExpression());  // "I am a function expression"
console.log(namedFuncExpr());   // "I am a named function expression"
console.log(arrowFunc());       // "I am an arrow function"
```

### Example 2: Hoisting Trap (Common Interview Question)

```js
console.log(typeof a); // "function"      <-- hoisted fully
console.log(typeof b); // "undefined"     <-- var hoisted, value not yet assigned
// console.log(typeof c); // ReferenceError <-- let is in TDZ

function a() {
  return "function statement";
}

var b = function () {
  return "function expression with var";
};

let c = function () {
  return "function expression with let";
};
```

**Explanation:**
- `a` is a function statement. The entire function is hoisted, so `typeof a` is `"function"`.
- `b` is declared with `var`. The variable `b` is hoisted and initialized to `undefined`, but the function assignment has not happened yet. So `typeof b` is `"undefined"`.
- `c` is declared with `let`. It is in the Temporal Dead Zone (TDZ) until the line where it is declared. Accessing it before that line throws a `ReferenceError`.

### Example 3: Tricky -- What Happens When You Call Before Assignment?

```js
try {
  b(); // What error do we get?
} catch (e) {
  console.log(e.constructor.name); // "TypeError"
  console.log(e.message);          // "b is not a function"
}

var b = function () {
  console.log("b");
};

// At the time b() is called, b = undefined
// undefined is not a function, hence TypeError (not ReferenceError!)
```

```js
try {
  c(); // What error do we get?
} catch (e) {
  console.log(e.constructor.name); // "ReferenceError"
  console.log(e.message);          // "Cannot access 'c' before initialization"
}

let c = function () {
  console.log("c");
};

// 'let' variables are in the TDZ until declaration, hence ReferenceError
```

### Example 4: Named Function Expression -- Scope Quirk

```js
var b = function xyz() {
  console.log("Inside xyz");
};

b(); // "Inside xyz" -- works

try {
  xyz(); // Will this work?
} catch (e) {
  console.log(e.message); // "xyz is not defined"
}

// The name 'xyz' is ONLY available inside the function body
// It is NOT added to the outer scope
```

### Example 5: First-Class Functions -- Passing & Returning

```js
// Demonstrating all 4 pillars of first-class functions

// 1. Assign to variable
var square = function (x) {
  return x * x;
};

// 2. Pass as argument
function applyOperation(value, operationFn) {
  return operationFn(value);
}
console.log(applyOperation(5, square)); // 25

// 3. Return from function
function createGreeter(greeting) {
  return function (name) {
    return greeting + ", " + name + "!";
  };
}
var hiGreeter = createGreeter("Hi");
var helloGreeter = createGreeter("Hello");
console.log(hiGreeter("Avi"));     // "Hi, Avi!"
console.log(helloGreeter("Avi"));  // "Hello, Avi!"

// 4. Store in data structure
var pipeline = [
  function (x) { return x * 2; },    // double
  function (x) { return x + 10; },   // add 10
  function (x) { return x * x; },    // square
];

var result = 3;
for (var i = 0; i < pipeline.length; i++) {
  result = pipeline[i](result);
}
console.log(result); // ((3 * 2) + 10)^2 = 16^2 = 256
```

### Example 6: Tricky -- Function Declaration Inside a Block

```js
// In non-strict mode, behavior varies by engine
// In strict mode, function declarations inside blocks are block-scoped

"use strict";

{
  function blockScoped() {
    console.log("Inside block");
  }
  blockScoped(); // "Inside block" -- works inside the block
}

try {
  blockScoped(); // ReferenceError in strict mode (block-scoped)
} catch (e) {
  console.log(e.message); // "blockScoped is not defined"
}
```

### Example 7: Tricky -- Reassigning a Named Function Expression's Name

```js
var counter = function count(n) {
  // 'count' refers to this function inside the body
  // But it is READ-ONLY; you cannot reassign it (in strict mode, TypeError)
  console.log("count =", n);

  // Attempting to reassign the function name
  // In non-strict mode, this silently fails (no error, but no effect)
  // In strict mode, this throws a TypeError
  // count = "overwritten"; // <-- would not actually change 'count'

  if (n < 3) {
    count(n + 1); // Recursion using the internal name
  }
};

counter(1);
// Output:
// "count = 1"
// "count = 2"
// "count = 3"
```

### Example 8: Higher-Order Functions (Advanced First-Class Usage)

```js
// A higher-order function is a function that takes a function as an argument
// or returns a function. This is possible BECAUSE functions are first-class.

function compose(f, g) {
  return function (x) {
    return f(g(x));
  };
}

function double(x) { return x * 2; }
function increment(x) { return x + 1; }

var doubleTheIncrement = compose(double, increment);
// doubleTheIncrement(x) = double(increment(x)) = double(x + 1) = (x + 1) * 2

console.log(doubleTheIncrement(5));  // double(increment(5)) = double(6) = 12
console.log(doubleTheIncrement(10)); // double(increment(10)) = double(11) = 22

var incrementTheDouble = compose(increment, double);
// incrementTheDouble(x) = increment(double(x)) = increment(x * 2) = (x * 2) + 1

console.log(incrementTheDouble(5));  // increment(double(5)) = increment(10) = 11
console.log(incrementTheDouble(10)); // increment(double(10)) = increment(20) = 21
```

---

## Edge Cases & Gotchas

### Gotcha 1: `var` vs `let/const` in Function Expressions

```js
// With var: TypeError (b is undefined, undefined is not callable)
// With let/const: ReferenceError (Temporal Dead Zone)

// These are DIFFERENT errors and interviewers love asking about this distinction.
```

### Gotcha 2: Anonymous Function as a Statement

```js
// This is a SYNTAX ERROR:
// function () { console.log("hello"); }
// SyntaxError: Function statements require a function name

// But this is fine (it's an expression because of the parentheses):
(function () { console.log("hello"); })(); // IIFE -- "hello"
```

### Gotcha 3: Duplicate Function Declarations

```js
function a() { console.log("first"); }
function a() { console.log("second"); }

a(); // "second"
// The second declaration overwrites the first during hoisting
// Both are hoisted, but the second one wins
```

### Gotcha 4: Function Declaration vs Expression in the Same Name

```js
var a = 100;

function a() {
  console.log("function a");
}

console.log(typeof a); // "number"

// During hoisting:
//   1. function a() { ... } is hoisted first (function declarations)
//   2. var a is hoisted but since 'a' already exists, it's a no-op
//   3. During execution: a = 100 reassigns 'a' to the number
// So by the time we log typeof a, it's "number"
```

### Gotcha 5: Arguments Object is Not Available in Arrow Functions

```js
function regular() {
  var arrowInside = () => {
    console.log(arguments); // Inherits 'arguments' from 'regular'!
  };
  arrowInside();
}

regular(1, 2, 3); // Arguments [1, 2, 3]
// The arrow function does not have its own 'arguments' but
// it closes over the outer function's 'arguments'
```

### Gotcha 6: Immediately Invoked Function Expression (IIFE) Syntax

```js
// These are all valid IIFE syntax:

(function () { console.log("IIFE 1"); })();   // Most common
(function () { console.log("IIFE 2"); }());   // Also valid (Crockford style)
!function () { console.log("IIFE 3"); }();    // Using unary operator
+function () { console.log("IIFE 4"); }();    // Using unary operator
void function () { console.log("IIFE 5"); }(); // Using void

// All of these work because the unary operators / parentheses force
// the parser to treat the function as an expression, not a statement.
```

---

## Interview Questions with Model Answers

### Q1: What is the difference between a Function Statement and a Function Expression?

**Model Answer:**

A **function statement** (or function declaration) uses the `function` keyword and a name to declare a function. The major difference is in **hoisting**: a function statement is fully hoisted -- the entire function definition is available at the top of its scope, so you can call it before the line where it appears in the code.

A **function expression** assigns a function (anonymous or named) to a variable. The variable is hoisted (if `var`), but its value is `undefined` until the assignment line is executed. So calling the function before the assignment line results in a `TypeError` (with `var`) or `ReferenceError` (with `let`/`const`).

```js
// Function Statement -- hoisted, works before declaration
a(); // works
function a() { console.log("a"); }

// Function Expression -- NOT fully hoisted
// b(); // TypeError: b is not a function
var b = function() { console.log("b"); };
```

---

### Q2: What are Anonymous Functions? Where are they used?

**Model Answer:**

An anonymous function is a function without a name. According to the ECMAScript spec, a function *statement* requires a name, so you cannot use an anonymous function as a standalone statement -- it will throw a `SyntaxError: Function statements require a function name`.

Anonymous functions are valid when used as **values** -- that is, in places where JavaScript expects an expression. Common use cases include:

1. **Function expressions:** `var x = function() { ... };`
2. **Callbacks:** `setTimeout(function() { ... }, 1000);`
3. **IIFEs:** `(function() { ... })();`
4. **Array methods:** `arr.map(function(item) { return item * 2; });`
5. **Event listeners:** `btn.addEventListener("click", function() { ... });`

---

### Q3: What are First-Class Functions in JavaScript?

**Model Answer:**

First-class functions (or first-class citizens) means that functions in JavaScript are treated as **values**, just like strings, numbers, or objects. Specifically, functions can be:

1. **Assigned to variables:** `var fn = function() { ... };`
2. **Passed as arguments:** `someFunc(fn);`
3. **Returned from functions:** `function outer() { return function() { ... }; }`
4. **Stored in data structures:** `var arr = [fn1, fn2]; var obj = { action: fn };`

This capability is what enables powerful patterns like higher-order functions, callbacks, closures, and functional programming in JavaScript. It is one of the most fundamental features of the language.

---

### Q4: What is a Named Function Expression and why would you use one?

**Model Answer:**

A named function expression is a function expression where the function itself has a name:

```js
var b = function xyz() {
  console.log("called");
};
```

The key behavior is that the name `xyz` is **not accessible in the outer scope** -- it only exists inside the function body. Calling `xyz()` from outside throws a `ReferenceError`.

You would use a named function expression for:
1. **Recursion:** The function can call itself by its inner name (`xyz()`) without depending on the outer variable.
2. **Debugging:** The function name appears in stack traces instead of `(anonymous)`, making debugging easier.
3. **Self-reference:** If the outer variable gets reassigned, the inner name still refers to the function.

```js
var factorial = function fact(n) {
  if (n <= 1) return 1;
  return n * fact(n - 1); // Uses inner name 'fact' for recursion
};
console.log(factorial(5)); // 120
```

---

### Q5: What is the difference between Parameters and Arguments?

**Model Answer:**

- **Parameters** are the variable names listed in the function **definition**. They act as placeholders.
- **Arguments** are the actual **values** passed to the function when it is **called**.

```js
function add(a, b) {   // 'a' and 'b' are PARAMETERS
  return a + b;
}

add(3, 5);             // 3 and 5 are ARGUMENTS
```

A common way to remember: **Parameters** are in the function's declaration (think "P" for "placeholder"), **Arguments** are the actual values passed during invocation (think "A" for "actual values").

---

## Key Takeaways

- **Function statements (declarations) are fully hoisted**; function expressions are not. This is the single most important distinction for interviews.
- **Anonymous functions cannot be used as standalone statements** -- they result in a SyntaxError. They are only valid where JavaScript expects an expression/value.
- **Named function expressions** have their name available only inside the function body, not in the outer scope. Use them for recursion and better stack traces.
- **First-class functions** means functions can be assigned to variables, passed as arguments, returned from functions, and stored in data structures. This is what makes JavaScript so powerful for functional programming patterns.
- **Arrow functions** are concise function expressions that do not have their own `this` or `arguments`. They inherit these from the enclosing lexical scope.
- The error type matters: calling a `var` function expression before assignment gives **TypeError** (undefined is not a function); calling a `let`/`const` function expression before declaration gives **ReferenceError** (TDZ).
- **Higher-order functions** (functions that take or return other functions) are a direct consequence of first-class functions and are the foundation of functional programming in JS.
- Always be precise with terminology in interviews: "function statement" = "function declaration"; "first-class functions" = "first-class citizens"; "anonymous function" = "function without a name."
