# Episode 17: Higher-Order Functions ft. Functional Programming

## Concept Summary

A **Higher-Order Function (HOF)** is a function that does at least one of the following:

1. **Takes one or more functions as arguments** (callbacks), OR
2. **Returns a function** as its result

Higher-order functions are a cornerstone of **Functional Programming** in JavaScript. They enable us to write cleaner, more modular, and more reusable code by treating functions as first-class citizens -- values that can be passed around, returned, and assigned to variables just like numbers or strings.

JavaScript has many built-in higher-order functions: `map`, `filter`, `reduce`, `forEach`, `sort`, `setTimeout`, `setInterval`, `addEventListener`, `Promise.then`, and more.

---

## Core Concepts

### 1. What Makes a Function "Higher-Order"?

```
  +--------------------------------------------------+
  |            HIGHER-ORDER FUNCTION                  |
  |                                                   |
  |   Takes function(s) as argument(s)                |
  |         OR                                        |
  |   Returns a function                              |
  |         OR                                        |
  |   Both                                            |
  +--------------------------------------------------+
           |                          |
           v                          v
  +------------------+     +---------------------+
  | Example:         |     | Example:            |
  | arr.map(fn)      |     | function greet() {  |
  | setTimeout(fn,t) |     |   return function(){ |
  | btn.addEventListener |  |     ...             |
  |        (ev, fn)  |     |   }                 |
  +------------------+     | }                   |
                            +---------------------+
```

### 2. First-Class Functions vs Higher-Order Functions

These are **NOT** the same thing:

```
  First-Class Functions (Language Feature)
  +-----------------------------------------+
  | "Functions can be treated as values"    |
  | - Assigned to variables                 |
  | - Passed as arguments                   |
  | - Returned from functions               |
  | - Stored in data structures             |
  +-----------------------------------------+
           |
           | enables
           v
  Higher-Order Functions (Pattern/Technique)
  +-----------------------------------------+
  | "Functions that operate on functions"   |
  | - Accept functions as parameters        |
  | - Return functions as results           |
  +-----------------------------------------+
```

**First-class functions** is a feature of the language (JavaScript supports it). **Higher-order functions** are possible *because* of first-class functions.

### 3. Functional Programming Principles Enabled by HOFs

```
  +-------------------+     +-------------------+     +-------------------+
  |       DRY         |     |   ABSTRACTION     |     |   REUSABILITY     |
  | Don't Repeat      |     | Hide complexity   |     | Same HOF, many   |
  | Yourself          |     | behind a function |     | different         |
  |                   |     |                   |     | callbacks         |
  +-------------------+     +-------------------+     +-------------------+
           \                        |                        /
            \                       |                       /
             +----------------------------------------------+
             |          FUNCTION COMPOSITION                 |
             |  Combine small functions to build complex     |
             |  operations (pipe, compose, chaining)         |
             +----------------------------------------------+
```

---

## Code Examples

### Example 1: Basic HOF -- Function Taking a Function as Argument

```js
// A simple higher-order function
function greetUser(name, formatter) {
  // `formatter` is a function passed as an argument
  return formatter(name);
}

const shout = function (name) {
  return name.toUpperCase() + "!!!";
};

const whisper = function (name) {
  return name.toLowerCase() + "...";
};

console.log(greetUser("Akshay", shout));   // "AKSHAY!!!"
console.log(greetUser("Akshay", whisper)); // "akshay..."

// `greetUser` is the higher-order function
// `shout` and `whisper` are callbacks
```

### Example 2: HOF -- Function Returning a Function

```js
function multiplier(factor) {
  // Returns a NEW function that "remembers" `factor` via closure
  return function (number) {
    return number * factor;
  };
}

const double = multiplier(2);
const triple = multiplier(3);

console.log(double(5));  // 10
console.log(triple(5));  // 15
console.log(double(10)); // 20

// `multiplier` is a higher-order function (returns a function)
// `double` and `triple` are the returned functions (closures)
```

### Example 3: The Problem -- Repetitive Code (Without HOFs)

```js
const radiusArr = [3, 1, 2, 4];

// Calculate areas -- separate function with its own loop
const calculateArea = function (radiusArr) {
  const output = [];
  for (let i = 0; i < radiusArr.length; i++) {
    output.push(Math.PI * radiusArr[i] * radiusArr[i]);
  }
  return output;
};

// Calculate circumferences -- ANOTHER function with the SAME loop structure
const calculateCircumference = function (radiusArr) {
  const output = [];
  for (let i = 0; i < radiusArr.length; i++) {
    output.push(2 * Math.PI * radiusArr[i]);
  }
  return output;
};

// Calculate diameters -- YET ANOTHER function with the SAME loop structure
const calculateDiameter = function (radiusArr) {
  const output = [];
  for (let i = 0; i < radiusArr.length; i++) {
    output.push(2 * radiusArr[i]);
  }
  return output;
};

console.log(calculateArea(radiusArr));
console.log(calculateCircumference(radiusArr));
console.log(calculateDiameter(radiusArr));

// PROBLEM: The loop logic is repeated 3 times!
// Only the formula changes. This violates the DRY principle.
```

### Example 4: The Solution -- Using a Higher-Order Function

```js
const radiusArr = [3, 1, 2, 4];

// Separate the LOGIC (what to do with each element)
const area = function (radius) {
  return Math.PI * radius * radius;
};

const circumference = function (radius) {
  return 2 * Math.PI * radius;
};

const diameter = function (radius) {
  return 2 * radius;
};

// One generic HOF that handles the ITERATION
const calculate = function (arr, logic) {
  const output = [];
  for (let i = 0; i < arr.length; i++) {
    output.push(logic(arr[i]));
  }
  return output;
};

console.log(calculate(radiusArr, area));
// [28.274..., 3.141..., 12.566..., 50.265...]

console.log(calculate(radiusArr, circumference));
// [18.849..., 6.283..., 12.566..., 25.132...]

console.log(calculate(radiusArr, diameter));
// [6, 2, 4, 8]

// `calculate` is the higher-order function
// `area`, `circumference`, `diameter` are callbacks (the "logic")
//
// This is essentially what Array.prototype.map does!
// We separated the "what" (logic) from the "how" (iteration).
```

### Example 5: Our `calculate` is Basically `Array.map`

```js
const radiusArr = [3, 1, 2, 4];

const area = function (radius) {
  return Math.PI * radius * radius;
};

// Using our custom HOF:
console.log(calculate(radiusArr, area));

// Using built-in map (does the same thing):
console.log(radiusArr.map(area));

// Both produce the same result!
// The only difference: map is a method on Array.prototype,
// while calculate is a standalone function.
```

### Example 6: Making `calculate` Work Like `Array.map` (Polyfill-style)

```js
// Adding our custom calculate as a method on Array.prototype
Array.prototype.calculate = function (logic) {
  const output = [];
  for (let i = 0; i < this.length; i++) {
    output.push(logic(this[i]));
  }
  return output;
};

const radiusArr = [3, 1, 2, 4];

const area = function (radius) {
  return Math.PI * radius * radius;
};

// Now we can call it just like map!
console.log(radiusArr.calculate(area));
// [28.274..., 3.141..., 12.566..., 50.265...]

console.log(radiusArr.map(area));
// [28.274..., 3.141..., 12.566..., 50.265...]

// Same result! Our custom method works just like the built-in map.
```

### Example 7: Built-in HOFs in JavaScript

```js
// --- setTimeout: takes a function as argument ---
setTimeout(function () {
  console.log("Executed after 1 second");
}, 1000);

// --- addEventListener: takes a function as argument ---
document.getElementById("btn").addEventListener("click", function () {
  console.log("Button clicked!");
});

// --- Array.prototype.sort: takes a comparator function ---
const nums = [10, 5, 8, 1, 7];
nums.sort(function (a, b) {
  return a - b; // ascending order
});
console.log(nums); // [1, 5, 7, 8, 10]

// --- Array.prototype.forEach: takes a function, returns undefined ---
[1, 2, 3].forEach(function (item) {
  console.log(item); // 1, 2, 3 (one per line)
});

// All of the above (setTimeout, addEventListener, sort, forEach)
// are higher-order functions because they accept a function as an argument.
```

### Example 8: Imperative vs Functional (Declarative) Approach

```js
const transactions = [100, -50, 200, -30, 150, -80];

// --- IMPERATIVE approach (step-by-step instructions) ---
let positiveTotal = 0;
for (let i = 0; i < transactions.length; i++) {
  if (transactions[i] > 0) {
    positiveTotal += transactions[i];
  }
}
console.log(positiveTotal); // 450

// --- FUNCTIONAL approach (using HOFs) ---
const positiveTotalFP = transactions
  .filter((t) => t > 0)      // keep only positive: [100, 200, 150]
  .reduce((sum, t) => sum + t, 0); // sum them up: 450

console.log(positiveTotalFP); // 450

// The functional approach is more readable, declarative, and composable.
// Each step clearly describes WHAT it does, not HOW it does it.
```

### Example 9: Function Composition with HOFs

```js
// Small, reusable functions
const add = (a) => (b) => a + b;
const multiply = (a) => (b) => a * b;
const subtract = (a) => (b) => b - a;

// Compose: apply functions right-to-left
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);

// Pipe: apply functions left-to-right
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// Build complex operations from simple ones
const addTaxAndDiscount = pipe(
  multiply(1.18),  // add 18% tax
  subtract(10)     // subtract 10 discount
);

console.log(addTaxAndDiscount(100)); // 100 * 1.18 - 10 = 108

// Using compose (same result, but reads right-to-left)
const addTaxAndDiscountComposed = compose(
  subtract(10),    // step 2: subtract 10
  multiply(1.18)   // step 1: add 18% tax
);

console.log(addTaxAndDiscountComposed(100)); // 108
```

### Example 10: Tricky -- HOF Returning HOF

```js
function logger(level) {
  return function (category) {
    return function (message) {
      console.log(`[${level}] [${category}]: ${message}`);
    };
  };
}

const errorLogger = logger("ERROR");
const errorDbLogger = errorLogger("DATABASE");
const errorApiLogger = errorLogger("API");

errorDbLogger("Connection timeout");
// [ERROR] [DATABASE]: Connection timeout

errorApiLogger("404 Not Found");
// [ERROR] [API]: 404 Not Found

// Equivalent one-liner:
logger("WARN")("AUTH")("Invalid token");
// [WARN] [AUTH]: Invalid token

// Each call returns a new function with the previous arguments "remembered"
// via closure. This pattern is called "currying".
```

---

## Edge Cases & Gotchas

### Gotcha 1: Passing a Function Reference vs Calling It

```js
function greet() {
  return "Hello!";
}

// CORRECT: passing the function reference (no parentheses)
setTimeout(greet, 1000);
// After 1 second, setTimeout will CALL greet()

// WRONG: calling the function immediately (with parentheses)
setTimeout(greet(), 1000);
// greet() executes IMMEDIATELY and returns "Hello!"
// setTimeout receives the STRING "Hello!", not a function
// This is a common mistake!
```

### Gotcha 2: `this` Context in Callbacks

```js
const user = {
  name: "Akshay",
  greet: function () {
    console.log("Hello, " + this.name);
  },
};

user.greet(); // "Hello, Akshay" (this = user)

// Passing method as callback -- `this` is lost!
setTimeout(user.greet, 1000);
// "Hello, undefined" (this = window/global, not user)

// Fix 1: wrap in arrow function
setTimeout(() => user.greet(), 1000);
// "Hello, Akshay"

// Fix 2: bind
setTimeout(user.greet.bind(user), 1000);
// "Hello, Akshay"
```

### Gotcha 3: Returning a Function vs Returning the Result

```js
// Returns a FUNCTION (HOF)
function outer() {
  return function () {
    return 42;
  };
}

console.log(outer());   // [Function] (the inner function itself)
console.log(outer()()); // 42 (calling the returned function)

// Common mistake: forgetting to invoke the returned function
const result = outer;    // result is the `outer` function, not even called
const result2 = outer(); // result2 is the inner function
const result3 = outer()(); // result3 is 42
```

### Gotcha 4: Array Methods Are HOFs But `forEach` Returns `undefined`

```js
const arr = [1, 2, 3];

// map returns a new array
const mapped = arr.map((x) => x * 2);
console.log(mapped); // [2, 4, 6]

// forEach returns undefined -- you CANNOT chain after forEach
const result = arr.forEach((x) => x * 2);
console.log(result); // undefined

// This will throw an error:
// arr.forEach(x => x * 2).filter(x => x > 2);
// TypeError: Cannot read property 'filter' of undefined
```

### Gotcha 5: Accidentally Mutating Data Inside a HOF

```js
const users = [
  { name: "Alice", age: 25 },
  { name: "Bob", age: 30 },
];

// DANGER: map callback mutates the original objects!
const updated = users.map((user) => {
  user.age += 1; // This MUTATES the original!
  return user;
});

console.log(users[0].age);   // 26 (original was modified!)
console.log(updated[0].age); // 26

// FIX: Return a new object instead
const updatedSafe = users.map((user) => ({
  ...user,        // spread into a new object
  age: user.age + 1,
}));
// Now the original is not mutated
```

---

## Interview Questions & Model Answers

### Q1: What is a Higher-Order Function? Give examples.

**Model Answer:**

A higher-order function is a function that either (a) takes one or more functions as arguments, or (b) returns a function, or (c) both.

Examples of built-in HOFs in JavaScript:
- `Array.prototype.map(callback)` -- takes a function, returns a new array
- `Array.prototype.filter(callback)` -- takes a function, returns a filtered array
- `Array.prototype.reduce(callback, initial)` -- takes a function, returns a single value
- `setTimeout(callback, delay)` -- takes a function, executes it after a delay
- `addEventListener(event, callback)` -- takes a function, calls it on events

Example of a custom HOF:
```js
function repeat(n, action) {
  for (let i = 0; i < n; i++) {
    action(i);
  }
}
repeat(3, console.log); // 0, 1, 2
```

HOFs are possible because JavaScript treats functions as first-class citizens.

---

### Q2: What is the difference between first-class functions and higher-order functions?

**Model Answer:**

**First-class functions** is a *language feature* -- it means the language treats functions as values. They can be:
- Assigned to variables
- Passed as arguments to other functions
- Returned from functions
- Stored in arrays or objects

**Higher-order functions** are a *pattern/concept* that is made possible by first-class functions. A HOF is any function that takes a function as an argument or returns a function.

In short: first-class functions enable higher-order functions. Without first-class function support, you cannot create higher-order functions.

---

### Q3: How do Higher-Order Functions help achieve the DRY principle?

**Model Answer:**

Consider calculating area, circumference, and diameter for an array of radii. Without HOFs, you would write three separate functions, each with its own loop:

```js
// Three functions with identical loop structure -- violates DRY
function calcArea(arr) { /* loop + area formula */ }
function calcCirc(arr) { /* loop + circumference formula */ }
function calcDiam(arr) { /* loop + diameter formula */ }
```

With a HOF, you extract the common loop logic into one function and pass only the varying formula as a callback:

```js
function calculate(arr, logic) {
  const output = [];
  for (let i = 0; i < arr.length; i++) {
    output.push(logic(arr[i]));
  }
  return output;
}

calculate(radiusArr, (r) => Math.PI * r * r);    // areas
calculate(radiusArr, (r) => 2 * Math.PI * r);    // circumferences
calculate(radiusArr, (r) => 2 * r);               // diameters
```

The loop is written once. The specific operation is injected via the callback. This is DRY, reusable, and easy to extend.

---

### Q4: What is Function Composition and how do HOFs enable it?

**Model Answer:**

Function composition is the process of combining two or more functions to produce a new function. The output of one function becomes the input of the next.

HOFs enable composition because they can accept and return functions:

```js
const compose = (f, g) => (x) => f(g(x));

const addOne = (x) => x + 1;
const double = (x) => x * 2;

const doubleThenAddOne = compose(addOne, double);
console.log(doubleThenAddOne(5)); // double(5)=10, addOne(10)=11
```

In practice, array method chaining is a form of composition:
```js
[1, 2, 3, 4, 5]
  .filter(x => x % 2 !== 0)  // [1, 3, 5]
  .map(x => x * 10)          // [10, 30, 50]
  .reduce((a, b) => a + b, 0); // 90
```

Each method takes a function, processes the data, and passes the result to the next method.

---

### Q5: Write a Higher-Order Function that memoizes (caches) the result of another function.

**Model Answer:**

```js
function memoize(fn) {
  const cache = {};
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache[key] !== undefined) {
      console.log("Returning from cache");
      return cache[key];
    }
    console.log("Computing result");
    const result = fn(...args);
    cache[key] = result;
    return result;
  };
}

const expensiveAdd = (a, b) => {
  // Simulate expensive computation
  for (let i = 0; i < 1e6; i++) {}
  return a + b;
};

const memoizedAdd = memoize(expensiveAdd);

console.log(memoizedAdd(2, 3)); // "Computing result" -> 5
console.log(memoizedAdd(2, 3)); // "Returning from cache" -> 5
console.log(memoizedAdd(5, 7)); // "Computing result" -> 12
```

`memoize` is a HOF because it:
1. Takes a function (`fn`) as an argument
2. Returns a new function (the memoized version)
3. Uses closure to remember the `cache` between calls

---

## Key Takeaways

- A **higher-order function** either takes a function as an argument, returns a function, or both.
- HOFs are possible because JavaScript has **first-class functions** (functions are values).
- HOFs promote **DRY code**: extract the common iteration/logic pattern into a HOF and inject specific behavior via callbacks.
- **Abstraction** is achieved by hiding the "how" (loop mechanics, timing logic) behind a HOF and letting the caller specify the "what" (the callback).
- **Reusability**: the same HOF (`calculate`, `map`, `filter`) can be reused with infinite different callbacks without rewriting the iteration logic.
- **Function Composition**: HOFs let you build complex operations by chaining or combining small, focused functions.
- Built-in HOFs like `map`, `filter`, `reduce`, `sort`, `forEach`, `setTimeout`, and `addEventListener` are used constantly in real-world JavaScript.
- The custom `calculate` function from this episode is essentially a reimplementation of `Array.prototype.map`.
- Always pass a **function reference** (no parentheses) as a callback, not the **result of calling** the function.
- Be cautious with `this` when passing object methods as callbacks -- use arrow functions or `.bind()` to preserve context.
