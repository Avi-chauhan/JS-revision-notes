# Function Currying in JavaScript

## Concept Summary

**Currying** is a technique in functional programming where a function that takes multiple arguments is transformed into a **sequence of functions**, each taking a **single argument** (or fewer arguments than the original).

```
 BEFORE CURRYING:         AFTER CURRYING:

 f(a, b, c)       --->    f(a)(b)(c)
     |                      |  |  |
     |                      |  |  +-- returns final result
  takes 3 args              |  +---- returns function expecting 'c'
  at once                   +------ returns function expecting 'b'
```

This is NOT just an academic concept. Currying is used extensively in functional programming, React (higher-order components, event handlers), Redux (middleware), and utility libraries like Lodash and Ramda.

**Important distinction:** Currying is often confused with **partial application**, but they are different. We will clarify this below.

---

## Core Concepts

### Two Ways to Achieve Currying

#### Way 1: Using `bind()` for Partial Application

`bind()` can pre-fill arguments, creating a function that takes fewer arguments. While this is technically **partial application** rather than pure currying, it achieves a similar effect.

```js
function multiply(x, y) {
  return x * y;
}

// Pre-fill the first argument with 2
const multiplyByTwo = multiply.bind(this, 2);

console.log(multiplyByTwo(5));  // 10  --> multiply(2, 5)
console.log(multiplyByTwo(10)); // 20  --> multiply(2, 10)
console.log(multiplyByTwo(3));  // 6   --> multiply(2, 3)

// Pre-fill the first argument with 3
const multiplyByThree = multiply.bind(this, 3);

console.log(multiplyByThree(5));  // 15 --> multiply(3, 5)
console.log(multiplyByThree(10)); // 30 --> multiply(3, 10)
```

```
 multiply.bind(this, 2)
    |
    v
 Returns: multiplyByTwo(y) {
     // x is permanently set to 2
     return 2 * y;
 }
    |
    v
 multiplyByTwo(5) --> 2 * 5 --> 10
```

#### Way 2: Using Closures (True Currying)

This is the "pure" currying approach. The function returns another function, which returns another, and so on -- each accepting one argument.

```js
function multiply(x) {
  return function (y) {
    return x * y;
  };
}

// Usage:
console.log(multiply(2)(5));  // 10
console.log(multiply(3)(5));  // 15

// Or store the intermediate function:
const double = multiply(2);
const triple = multiply(3);

console.log(double(7));  // 14
console.log(triple(7));  // 21
```

```
 multiply(2)
    |
    +-- Creates closure: x = 2
    |
    v
 Returns: function(y) { return 2 * y; }
    |
    v
 (function(y) { return 2 * y; })(5)
    |
    v
 2 * 5 = 10
```

**With three arguments:**

```js
function add(a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
}

console.log(add(1)(2)(3)); // 6

// Step by step:
// add(1)       --> returns function(b) { return function(c) { return 1 + b + c; } }
// add(1)(2)    --> returns function(c) { return 1 + 2 + c; }
// add(1)(2)(3) --> returns 1 + 2 + 3 = 6
```

**Using arrow functions (concise):**

```js
const add = (a) => (b) => (c) => a + b + c;

console.log(add(1)(2)(3)); // 6
```

---

### Currying vs Partial Application

These are related but distinct concepts:

```
+-------------------+-------------------------------------------------+
| Concept           | Description                                     |
+-------------------+-------------------------------------------------+
| CURRYING          | Transforms f(a, b, c) into f(a)(b)(c)           |
|                   | Each function takes EXACTLY ONE argument          |
|                   | Always produces a chain of unary functions        |
+-------------------+-------------------------------------------------+
| PARTIAL           | Fixes some arguments, returns function for rest  |
| APPLICATION       | f(a, b, c) with a=1 --> g(b, c)                 |
|                   | The result can take MORE THAN ONE argument       |
+-------------------+-------------------------------------------------+
```

```js
// CURRYING: f(a, b, c) --> f(a)(b)(c)
const curriedAdd = (a) => (b) => (c) => a + b + c;
curriedAdd(1)(2)(3); // 6

// PARTIAL APPLICATION: f(a, b, c) with a fixed --> g(b, c)
function add(a, b, c) {
  return a + b + c;
}
const addOne = add.bind(null, 1); // Fix first argument
addOne(2, 3); // 6  -- note: takes TWO arguments, not one
```

In practice, people use the terms somewhat interchangeably. Interviewers may accept either, but knowing the distinction shows deeper understanding.

---

### Generic Curry Utility Function

A **generic curry utility** can transform ANY function into a curried version. This is a very popular interview question.

```js
function curry(fn) {
  return function curried(...args) {
    // If we have received enough arguments, call the original function
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }

    // Otherwise, return a new function that collects more arguments
    return function (...args2) {
      return curried.apply(this, [...args, ...args2]);
    };
  };
}
```

**How it works:**

```
 curry(fn) where fn expects 3 arguments (fn.length === 3)
    |
    v
 Returns curried(...args)
    |
    v
 curried(1)  -- args.length (1) < fn.length (3) -- not enough args
    |
    v
 Returns function(...args2) that will call curried(1, ...args2)
    |
    v
 curried(1)(2)  -- internally calls curried(1, 2) -- args.length (2) < 3
    |
    v
 Returns function(...args2) that will call curried(1, 2, ...args2)
    |
    v
 curried(1)(2)(3)  -- internally calls curried(1, 2, 3) -- args.length (3) >= 3
    |
    v
 fn.apply(this, [1, 2, 3])  -- invokes the original function!
```

**Testing the curry utility:**

```js
function sum(a, b, c) {
  return a + b + c;
}

const curriedSum = curry(sum);

// All of these work:
console.log(curriedSum(1)(2)(3));    // 6  -- one arg at a time
console.log(curriedSum(1, 2)(3));    // 6  -- two args, then one
console.log(curriedSum(1)(2, 3));    // 6  -- one arg, then two
console.log(curriedSum(1, 2, 3));    // 6  -- all at once (pass-through)
```

**Key detail:** `fn.length` gives us the **number of parameters** the original function was defined with. This is how `curry` knows when enough arguments have been collected.

```js
function example(a, b, c) {}
console.log(example.length); // 3

// Gotcha: rest parameters and default values don't count
function gotcha(a, b = 10, ...rest) {}
console.log(gotcha.length); // 1 (only 'a' counts)
```

---

## Why Currying Is Useful

### 1. Creating Specialized / Reusable Functions

```js
const curry = (fn) =>
  function curried(...args) {
    return args.length >= fn.length
      ? fn.apply(this, args)
      : (...args2) => curried(...args, ...args2);
  };

// Generic logger
function log(level, timestamp, message) {
  console.log(`[${level}] ${timestamp}: ${message}`);
}

const curriedLog = curry(log);

// Create specialized loggers
const debugLog = curriedLog("DEBUG");
const errorLog = curriedLog("ERROR");

// Create even more specialized loggers
const debugNow = debugLog(new Date().toISOString());

debugNow("App started");
// [DEBUG] 2024-01-15T10:30:00.000Z: App started

errorLog(new Date().toISOString())("Something went wrong");
// [ERROR] 2024-01-15T10:30:00.000Z: Something went wrong
```

### 2. Avoiding Repeating Arguments

```js
function calculateDiscount(discountRate, price) {
  return price - price * discountRate;
}

const curriedDiscount = curry(calculateDiscount);

// Create discount functions for different rates
const tenPercentOff = curriedDiscount(0.1);
const twentyPercentOff = curriedDiscount(0.2);
const blackFriday = curriedDiscount(0.5);

console.log(tenPercentOff(100));     // 90
console.log(twentyPercentOff(100));  // 80
console.log(blackFriday(100));       // 50
console.log(blackFriday(200));       // 100
```

### 3. Function Composition

Curried functions compose naturally because each step returns a function.

```js
const add = curry((a, b) => a + b);
const multiply = curry((a, b) => a * b);

// Create a pipeline: first add 5, then multiply by 3
const transform = (x) => multiply(3)(add(5)(x));

console.log(transform(10)); // (10 + 5) * 3 = 45
console.log(transform(0));  // (0 + 5) * 3 = 15
```

### 4. Event Handler Factories (React Pattern)

```js
// Without currying: repetitive event handlers
function handleInputChange(fieldName, event) {
  setState({ [fieldName]: event.target.value });
}

// With currying: create handlers for each field
const handleChange = curry(handleInputChange);

// In JSX (React):
// <input onChange={handleChange("username")} />
// <input onChange={handleChange("email")} />
// <input onChange={handleChange("password")} />

// Each call to handleChange("username") returns a function
// that expects the event object -- perfect for React's onChange.
```

### 5. API URL Builder

```js
function buildUrl(baseUrl, endpoint, id) {
  return `${baseUrl}/${endpoint}/${id}`;
}

const curriedUrl = curry(buildUrl);

// Create specialized URL builders
const apiUrl = curriedUrl("https://api.example.com");
const usersUrl = apiUrl("users");
const postsUrl = apiUrl("posts");

console.log(usersUrl(123));  // "https://api.example.com/users/123"
console.log(usersUrl(456));  // "https://api.example.com/users/456"
console.log(postsUrl(789));  // "https://api.example.com/posts/789"
```

### 6. Validation Functions

```js
function validate(regex, errorMessage, value) {
  if (!regex.test(value)) {
    return errorMessage;
  }
  return null; // valid
}

const curriedValidate = curry(validate);

// Create reusable validators
const isEmail = curriedValidate(
  /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
  "Invalid email address"
);

const isPhone = curriedValidate(
  /^\d{10}$/,
  "Phone must be 10 digits"
);

const hasMinLength = curry((min, value) => {
  return value.length >= min ? null : `Must be at least ${min} characters`;
});

const hasMinLength8 = hasMinLength(8);

console.log(isEmail("test@example.com")); // null (valid)
console.log(isEmail("invalid-email"));    // "Invalid email address"
console.log(hasMinLength8("short"));      // "Must be at least 8 characters"
console.log(hasMinLength8("long-enough-string")); // null (valid)
```

---

## Code Examples: Basic to Tricky

### Example 1: Basic Currying

```js
function greet(greeting) {
  return function (name) {
    return `${greeting}, ${name}!`;
  };
}

const hello = greet("Hello");
const namaste = greet("Namaste");

console.log(hello("Akshay"));    // "Hello, Akshay!"
console.log(hello("Deepika"));   // "Hello, Deepika!"
console.log(namaste("Akshay"));  // "Namaste, Akshay!"
console.log(greet("Hey")("World")); // "Hey, World!"
```

### Example 2: Currying with Closures and Shared State

```js
function counter(initial) {
  return function (step) {
    return function () {
      initial += step;
      return initial;
    };
  };
}

const countByTwo = counter(0)(2);
console.log(countByTwo()); // 2
console.log(countByTwo()); // 4
console.log(countByTwo()); // 6

// Each call mutates 'initial' in the closure.
// 'initial' started at 0, and each call adds 'step' (2).
```

### Example 3: Tricky -- What Does This Output?

```js
function add(a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
}

const step1 = add(5);        // Returns function(b) { ... } with a=5
const step2 = step1(10);     // Returns function(c) { ... } with a=5, b=10
const result = step2(15);    // Returns 5 + 10 + 15

console.log(result); // 30

// What if we try to call step1 again with different args?
const step2b = step1(20);    // Returns function(c) { ... } with a=5, b=20
const result2 = step2b(25);  // Returns 5 + 20 + 25

console.log(result2); // 50

// step1 can be reused! Each call creates a NEW closure for 'b'.
// The original closure for 'a' (=5) is shared.
```

### Example 4: Tricky -- Currying with `this`

```js
const obj = {
  base: 10,
  add: function (a) {
    return function (b) {
      // 'this' here is NOT obj! It is determined by how this
      // inner function is called (default binding = global/undefined)
      return this.base + a + b;
    };
  },
};

console.log(obj.add(5)(10));
// In non-strict: NaN (window.base is undefined, undefined + 5 + 10 = NaN)
// In strict: TypeError (cannot read property 'base' of undefined)

// Fix 1: Arrow function
const obj2 = {
  base: 10,
  add: function (a) {
    return (b) => {
      // Arrow function: 'this' is lexical (inherited from 'add')
      return this.base + a + b;
    };
  },
};

console.log(obj2.add(5)(10)); // 25

// Fix 2: Save 'this'
const obj3 = {
  base: 10,
  add: function (a) {
    const self = this;
    return function (b) {
      return self.base + a + b;
    };
  },
};

console.log(obj3.add(5)(10)); // 25
```

### Example 5: Using the Generic Curry Utility

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function (...args2) {
      return curried.apply(this, [...args, ...args2]);
    };
  };
}

function volume(l, w, h) {
  return l * w * h;
}

const curriedVolume = curry(volume);

// All valid ways to call it:
console.log(curriedVolume(2)(3)(4));    // 24
console.log(curriedVolume(2, 3)(4));    // 24
console.log(curriedVolume(2)(3, 4));    // 24
console.log(curriedVolume(2, 3, 4));    // 24

// Reusable specialized functions:
const squareBox = curriedVolume(5)(5);  // l=5, w=5
console.log(squareBox(10));              // 250 (5 * 5 * 10)
console.log(squareBox(2));               // 50  (5 * 5 * 2)
```

---

## Edge Cases & Gotchas

### 1. `fn.length` Does Not Count Default Parameters or Rest Parameters

```js
function example(a, b = 10, ...rest) {}
console.log(example.length); // 1 -- only 'a' counts!

// This means the curry utility would think this function takes 1 argument.
// The curry utility only works reliably with functions that have
// fixed, positional parameters with no defaults.
```

### 2. Curried Functions and `this` Context

When using the generic `curry()` utility, `this` propagation depends on how the curried functions are called:

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function (...args2) {
      return curried.apply(this, [...args, ...args2]);
    };
  };
}

const obj = {
  multiplier: 2,
  compute: curry(function (a, b) {
    return this.multiplier * (a + b);
  }),
};

console.log(obj.compute(3)(4)); // NaN!
// Why? obj.compute(3) returns a new function.
// When that function is called as a standalone function (4),
// 'this' is the global object, not obj.

// Fix: call the intermediate function as a method of obj
// or use bind/arrow functions.
```

### 3. Returning `undefined` vs. Returning a Function

```js
// What happens if we pass too many arguments?
const curriedSum = curry((a, b) => a + b);

console.log(curriedSum(1, 2, 3, 4)); // 3
// fn.length is 2, and we passed 4 args.
// Since args.length (4) >= fn.length (2), it calls fn(1, 2).
// Extra arguments (3, 4) are simply ignored by the function body.
```

### 4. Zero-Argument Functions

```js
function noArgs() {
  return 42;
}

const curried = curry(noArgs);
console.log(curried()); // 42
// fn.length is 0, args.length (0) >= 0, so it calls fn() immediately.
```

---

## Interview Questions with Model Answers

### Q1: What is currying? How is it different from partial application?

**Model Answer:**

**Currying** transforms a function with multiple arguments into a series of nested functions, each taking exactly one argument. `f(a, b, c)` becomes `f(a)(b)(c)`.

**Partial application** fixes some arguments of a function and returns a new function that takes the remaining arguments. `f(a, b, c)` with `a` fixed becomes `g(b, c)` -- note `g` can still take multiple arguments at once.

The key difference: currying always produces unary (single-argument) functions, while partial application can produce functions of any arity. In JavaScript, `bind()` is used for partial application, while closures are used for currying.

In practice, many "curry" implementations in JavaScript (including the generic curry utility) actually support both behaviors -- you can pass one argument at a time OR multiple arguments at once. Purists would call this "auto-currying" or "loose currying."

---

### Q2: Implement a curried function that takes three numbers and returns their sum. Show multiple ways to call it.

**Model Answer:**

```js
// Using closures (pure currying):
function sum(a) {
  return function (b) {
    return function (c) {
      return a + b + c;
    };
  };
}

console.log(sum(1)(2)(3)); // 6

// Arrow function version:
const sumArrow = (a) => (b) => (c) => a + b + c;
console.log(sumArrow(1)(2)(3)); // 6

// Storing intermediate results:
const addOne = sum(1);
const addOneAndTwo = addOne(2);
console.log(addOneAndTwo(3)); // 6

// Using generic curry utility for flexible calling:
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) return fn(...args);
    return (...args2) => curried(...args, ...args2);
  };
}

const flexSum = curry((a, b, c) => a + b + c);
console.log(flexSum(1)(2)(3));   // 6
console.log(flexSum(1, 2)(3));   // 6
console.log(flexSum(1)(2, 3));   // 6
console.log(flexSum(1, 2, 3));   // 6
```

---

### Q3: Write a `curry` utility function and explain how it works.

**Model Answer:**

```js
function curry(fn) {
  // Return a new function 'curried' that collects arguments
  return function curried(...args) {
    // Check: have we received enough arguments?
    // fn.length gives the number of parameters fn was defined with
    if (args.length >= fn.length) {
      // Yes! We have all the arguments. Invoke the original function.
      return fn.apply(this, args);
    }

    // No. We need more arguments.
    // Return a new function that collects more arguments,
    // then calls 'curried' again with ALL collected arguments.
    return function (...args2) {
      return curried.apply(this, [...args, ...args2]);
    };
  };
}
```

How it works: The `curried` function acts as an argument accumulator. Each time it is called without enough arguments, it returns a new function that remembers the previous arguments (via closure). When enough arguments have been accumulated (`args.length >= fn.length`), it invokes the original function with all collected arguments. The named function expression `curried` allows recursive reference.

---

### Q4: What will the following code output?

```js
const multiply = (a) => (b) => (c) => {
  console.log(a * b * c);
};

multiply(2)(3)(4);

const step1 = multiply(2);
const step2 = step1(3);
step2(4);

const step3 = multiply(5);
step3(6)(7);
```

**Model Answer:**

```
24       // multiply(2)(3)(4)  --> 2 * 3 * 4 = 24
24       // step2(4) --> 2 * 3 * 4 = 24 (same computation, different syntax)
210      // step3(6)(7) --> 5 * 6 * 7 = 210
```

Each call creates a closure capturing the argument. `multiply(2)` captures `a=2` and returns a function expecting `b`. That function captures `b` and returns a function expecting `c`. The final function has access to all three values through the closure chain.

---

### Q5: How would you use currying to create a reusable filter pipeline?

**Model Answer:**

```js
const filter = curry((predicate, array) => array.filter(predicate));
const map = curry((transform, array) => array.map(transform));

// Create reusable transformations
const getAdults = filter((person) => person.age >= 18);
const getNames = map((person) => person.name);
const toUpperCase = map((str) => str.toUpperCase());

const people = [
  { name: "Akshay", age: 26 },
  { name: "Raj", age: 15 },
  { name: "Deepika", age: 30 },
  { name: "Simran", age: 12 },
];

// Compose the pipeline:
const adultNames = toUpperCase(getNames(getAdults(people)));
console.log(adultNames); // ["AKSHAY", "DEEPIKA"]

// Each step is independently reusable:
console.log(getAdults(people));
// [{ name: "Akshay", age: 26 }, { name: "Deepika", age: 30 }]

console.log(getNames(people));
// ["Akshay", "Raj", "Deepika", "Simran"]
```

Currying makes it natural to create small, focused, reusable functions that can be composed into larger pipelines.

---

## Key Takeaways

- **Currying** transforms `f(a, b, c)` into `f(a)(b)(c)` -- a chain of single-argument functions.
- There are two main ways to achieve currying in JavaScript: **closures** (true currying) and **`bind()`** (technically partial application).
- **Partial application** fixes some arguments and returns a function for the rest. Currying is a specific form where each function takes exactly one argument.
- A **generic curry utility** uses `fn.length` to know how many arguments are needed and accumulates arguments across calls until enough are collected.
- Currying enables **reusable, specialized functions** -- create one general function, then derive specific versions by fixing arguments.
- **Gotcha:** `fn.length` does not count parameters with default values or rest parameters, which can break the generic curry utility.
- **Gotcha:** `this` context can be lost in intermediate curried functions since inner functions are called as standalone functions. Use arrow functions or explicit binding if `this` matters.
- Currying is heavily used in **functional programming**, **React patterns** (event handlers, HOCs), and **utility libraries** (Lodash's `_.curry`, Ramda).
- The generic `curry()` function is a very common interview question -- know how to write it, explain it, and trace through its execution step by step.
