# 12 - Compose and Pipe in Functional Programming

## Title & Concept Summary

**Compose** and **Pipe** are two foundational concepts from functional programming that allow you to combine multiple small, single-purpose functions into a single function that performs a series of transformations. They are the building blocks of data transformation pipelines, middleware chains, and functional utility libraries.

- **Compose**: Takes multiple functions and returns a new function that executes them from **right to left** (like mathematical function composition: `f(g(h(x)))`).
- **Pipe**: Takes multiple functions and returns a new function that executes them from **left to right** (like a Unix pipeline: `data | step1 | step2 | step3`).

Both are frequently tested in interviews ("Implement compose/pipe from scratch"), and understanding them deepens your grasp of higher-order functions, closures, and `reduce`/`reduceRight`.

---

## Core Concepts

### 1. Function Composition -- The Mathematical Foundation

In mathematics, function composition is written as:

```
(f . g)(x) = f(g(x))
```

This means: first apply `g` to `x`, then apply `f` to the result. The functions execute from **right to left** (inner to outer).

In JavaScript:

```js
const f = (x) => x + 1;
const g = (x) => x * 2;

// Manual composition:
const composed = (x) => f(g(x));
console.log(composed(5)); // f(g(5)) = f(10) = 11
```

### 2. `compose` -- Right to Left Execution

```js
// compose(f, g, h)(x) = f(g(h(x)))
//
// Execution order: h first, then g, then f
// Reading order (left to right): f, g, h
// Execution order (right to left): h -> g -> f

const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);
```

```
COMPOSE DATA FLOW (right to left):
===================================

  compose(f, g, h)(x)

  x ──► h(x) ──► g(h(x)) ──► f(g(h(x)))
        ────►    ────────►    ──────────►
        FIRST     SECOND        THIRD

  Functions are listed:  f, g, h  (left to right)
  Functions execute:     h, g, f  (right to left)
```

**Step-by-step breakdown of `reduceRight`:**

```js
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);

// compose(f, g, h)(5)
// fns = [f, g, h]
// reduceRight starts from the right:
//   Iteration 1: acc = 5 (initial), fn = h  -->  h(5)
//   Iteration 2: acc = h(5),        fn = g  -->  g(h(5))
//   Iteration 3: acc = g(h(5)),     fn = f  -->  f(g(h(5)))
// Result: f(g(h(5)))
```

### 3. `pipe` -- Left to Right Execution

```js
// pipe(f, g, h)(x) = h(g(f(x)))
//
// Execution order: f first, then g, then h
// Reading order = execution order (both left to right)

const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);
```

```
PIPE DATA FLOW (left to right):
================================

  pipe(f, g, h)(x)

  x ──► f(x) ──► g(f(x)) ──► h(g(f(x)))
        ────►    ────────►    ──────────►
        FIRST     SECOND        THIRD

  Functions are listed:  f, g, h  (left to right)
  Functions execute:     f, g, h  (left to right)  <-- SAME ORDER!
```

**Step-by-step breakdown of `reduce`:**

```js
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// pipe(f, g, h)(5)
// fns = [f, g, h]
// reduce starts from the left:
//   Iteration 1: acc = 5 (initial), fn = f  -->  f(5)
//   Iteration 2: acc = f(5),        fn = g  -->  g(f(5))
//   Iteration 3: acc = g(f(5)),     fn = h  -->  h(g(f(5)))
// Result: h(g(f(5)))
```

### 4. Compose vs Pipe -- Direct Comparison

```js
const add10 = (x) => x + 10;
const multiply2 = (x) => x * 2;
const subtract5 = (x) => x - 5;

// COMPOSE: reads right to left
const composed = compose(subtract5, multiply2, add10);
// composed(5) = subtract5(multiply2(add10(5)))
//             = subtract5(multiply2(15))
//             = subtract5(30)
//             = 25

// PIPE: reads left to right
const piped = pipe(add10, multiply2, subtract5);
// piped(5) = subtract5(multiply2(add10(5)))
//          = subtract5(multiply2(15))
//          = subtract5(30)
//          = 25

// SAME RESULT! Just different argument order.
// compose(f, g, h) === pipe(h, g, f)
```

```
SIDE-BY-SIDE COMPARISON:
========================

  compose(subtract5, multiply2, add10)(5)        pipe(add10, multiply2, subtract5)(5)
  ═══════════════════════════════════════         ═══════════════════════════════════

  Step 1: add10(5)      = 15                     Step 1: add10(5)      = 15
  Step 2: multiply2(15) = 30                     Step 2: multiply2(15) = 30
  Step 3: subtract5(30) = 25                     Step 3: subtract5(30) = 25

  Result: 25                                     Result: 25

  The execution is IDENTICAL.
  The only difference is how you LIST the functions.

  compose: last function listed runs first      (mathematical notation)
  pipe:    first function listed runs first     (natural reading order)
```

### 5. Why Compose Reads "Mathematically"

Compose mirrors mathematical notation: `f(g(x))`. In math, you read functions from the outside in (or right to left when written linearly). This is natural for mathematicians but can feel backwards to programmers.

### 6. Why Pipe Reads "Naturally"

Pipe reads like a sentence or a Unix pipeline: "Take the data, add 10, then multiply by 2, then subtract 5." This is often more intuitive for developers.

```bash
# Unix analogy:
cat file.txt | grep "error" | sort | uniq
# Equivalent to: pipe(grep("error"), sort, uniq)(readFile("file.txt"))
```

---

## Code Examples

### Example 1: Basic Compose and Pipe (Beginner)

```js
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

const toUpper = (str) => str.toUpperCase();
const exclaim = (str) => str + "!!!";
const greet = (name) => `Hello, ${name}`;

// Compose: right to left
const shoutGreeting = compose(exclaim, toUpper, greet);
console.log(shoutGreeting("akshay"));
// greet("akshay")  --> "Hello, akshay"
// toUpper(...)     --> "HELLO, AKSHAY"
// exclaim(...)     --> "HELLO, AKSHAY!!!"
// Output: "HELLO, AKSHAY!!!"

// Pipe: left to right (same result, different order of arguments)
const shoutGreetingPipe = pipe(greet, toUpper, exclaim);
console.log(shoutGreetingPipe("akshay"));
// Output: "HELLO, AKSHAY!!!"
```

### Example 2: Data Transformation Pipeline (Intermediate)

```js
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// Processing user data through a pipeline
const users = [
  { name: "Akshay", age: 30, active: true },
  { name: "Vijay", age: 17, active: true },
  { name: "Priya", age: 25, active: false },
  { name: "Rahul", age: 22, active: true },
  { name: "Neha", age: 15, active: true },
];

const filterActive = (users) => users.filter((u) => u.active);
const filterAdults = (users) => users.filter((u) => u.age >= 18);
const getNames = (users) => users.map((u) => u.name);
const sortAlphabetically = (names) => [...names].sort();
const formatList = (names) => names.join(", ");

const getActiveAdultNames = pipe(
  filterActive,        // Step 1: keep active users
  filterAdults,        // Step 2: keep only adults (18+)
  getNames,            // Step 3: extract names
  sortAlphabetically,  // Step 4: sort alphabetically
  formatList           // Step 5: join into string
);

console.log(getActiveAdultNames(users));
// "Akshay, Rahul"
//
// Pipeline trace:
// [all 5 users]
// -> filterActive  -> [Akshay(30), Vijay(17), Rahul(22), Neha(15)]
// -> filterAdults  -> [Akshay(30), Rahul(22)]
// -> getNames      -> ["Akshay", "Rahul"]
// -> sort          -> ["Akshay", "Rahul"]
// -> formatList    -> "Akshay, Rahul"
```

### Example 3: Compose with Single Argument Functions (Intermediate)

```js
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);

// Currency formatting pipeline
const roundToTwo = (n) => Math.round(n * 100) / 100;
const addTax = (rate) => (amount) => amount * (1 + rate); // curried
const toDollars = (n) => `$${n.toFixed(2)}`;

const formatPrice = compose(
  toDollars,
  roundToTwo,
  addTax(0.08) // 8% tax -- currying in action
);

console.log(formatPrice(29.99)); // "$32.39"
// addTax(0.08)(29.99) = 29.99 * 1.08 = 32.3892
// roundToTwo(32.3892) = 32.39
// toDollars(32.39)    = "$32.39"

console.log(formatPrice(100)); // "$108.00"
```

### Example 4: Pipe with Validation Pipeline (Intermediate)

```js
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// Form validation pipeline
const trim = (str) => str.trim();
const toLowerCase = (str) => str.toLowerCase();
const validateLength = (str) => {
  if (str.length < 3) throw new Error("Too short (min 3 chars)");
  if (str.length > 20) throw new Error("Too long (max 20 chars)");
  return str;
};
const validateChars = (str) => {
  if (!/^[a-z0-9_]+$/.test(str)) throw new Error("Only lowercase letters, numbers, and underscores");
  return str;
};
const addPrefix = (str) => `user_${str}`;

const processUsername = pipe(
  trim,
  toLowerCase,
  validateLength,
  validateChars,
  addPrefix
);

console.log(processUsername("  Akshay_123  ")); // "user_akshay_123"

try {
  processUsername("ab"); // throws: "Too short (min 3 chars)"
} catch (e) {
  console.log(e.message); // "Too short (min 3 chars)"
}
```

### Example 5: Implementing Compose Without `reduceRight` (Interview Variant)

```js
// Using reduceRight (standard):
const compose1 = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);

// Using reduce with reversed array:
const compose2 = (...fns) => (x) => [...fns].reverse().reduce((acc, fn) => fn(acc), x);

// Using a for loop:
const compose3 = (...fns) => {
  return (x) => {
    let result = x;
    for (let i = fns.length - 1; i >= 0; i--) {
      result = fns[i](result);
    }
    return result;
  };
};

// Using recursion:
const compose4 = (...fns) => {
  if (fns.length === 0) return (x) => x; // identity
  if (fns.length === 1) return fns[0];
  return (x) => {
    const [first, ...rest] = fns;
    return first(compose4(...rest)(x));
  };
};

// All produce the same result:
const add1 = (x) => x + 1;
const double = (x) => x * 2;

console.log(compose1(add1, double)(5)); // 11  -- double(5)=10, add1(10)=11
console.log(compose2(add1, double)(5)); // 11
console.log(compose3(add1, double)(5)); // 11
console.log(compose4(add1, double)(5)); // 11
```

### Example 6: Async Compose / Pipe (Advanced)

When functions return Promises, you need async-aware compose/pipe:

```js
// Async pipe: each function can return a promise
const asyncPipe = (...fns) => (x) =>
  fns.reduce((promise, fn) => promise.then(fn), Promise.resolve(x));

// Async compose: same but right to left
const asyncCompose = (...fns) => (x) =>
  fns.reduceRight((promise, fn) => promise.then(fn), Promise.resolve(x));

// Example: API data processing pipeline
const fetchUser = async (id) => {
  // Simulating API call
  return { id, name: "Akshay", email: "akshay@example.com" };
};

const enrichWithRole = async (user) => {
  // Simulating another API call
  return { ...user, role: "admin" };
};

const formatForDisplay = async (user) => {
  return `${user.name} (${user.role}) - ${user.email}`;
};

const getUserDisplay = asyncPipe(fetchUser, enrichWithRole, formatForDisplay);

getUserDisplay(1).then(console.log);
// "Akshay (admin) - akshay@example.com"
```

### Example 7: Redux-Style Compose (Advanced)

Redux uses `compose` to apply middleware enhancers. Here is a simplified version:

```js
// Redux's compose implementation (simplified):
function reduxCompose(...funcs) {
  if (funcs.length === 0) {
    return (arg) => arg; // identity function
  }
  if (funcs.length === 1) {
    return funcs[0];
  }
  return funcs.reduce((a, b) => (...args) => a(b(...args)));
}

// This is different from our compose above!
// Redux's compose uses reduce (not reduceRight) but wraps each pair,
// effectively creating right-to-left execution through nesting.

// How it works step by step with compose(f, g, h):
// reduce: a=f, b=g -> (...args) => f(g(...args))     [call this fg]
// reduce: a=fg, b=h -> (...args) => fg(h(...args))
//                    -> (...args) => f(g(h(...args)))
// Result: f(g(h(...args)))  -- right to left, same as expected!

const enhance1 = (x) => x + " [enhanced1]";
const enhance2 = (x) => x + " [enhanced2]";
const enhance3 = (x) => x + " [enhanced3]";

const enhanced = reduxCompose(enhance1, enhance2, enhance3);
console.log(enhanced("base"));
// "base [enhanced3] [enhanced2] [enhanced1]"
// Execution order: enhance3 -> enhance2 -> enhance1 (right to left)
```

### Example 8: Compose/Pipe with Multiple Arguments for First Function (Advanced)

Sometimes the first function in a pipe (or last in compose) needs multiple arguments:

```js
// Version that supports multiple args for the first function:
const pipeMulti = (firstFn, ...restFns) => (...args) =>
  restFns.reduce((acc, fn) => fn(acc), firstFn(...args));

const composeMulti = (...fns) => {
  const [lastFn, ...restFns] = [...fns].reverse();
  return (...args) =>
    restFns.reduce((acc, fn) => fn(acc), lastFn(...args));
};

// Example:
const add = (a, b) => a + b;
const double = (x) => x * 2;
const toString = (x) => `Result: ${x}`;

const calculate = pipeMulti(add, double, toString);
console.log(calculate(3, 4)); // "Result: 14"
// add(3, 4) = 7 -> double(7) = 14 -> toString(14) = "Result: 14"

const calculateCompose = composeMulti(toString, double, add);
console.log(calculateCompose(3, 4)); // "Result: 14"
```

---

## Real-World Use Cases

### 1. Data Transformation Pipelines

```js
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// Parse CSV data
const parseCSV = pipe(
  (csv) => csv.split("\n"),                           // split into lines
  (lines) => lines.map((line) => line.split(",")),    // split each line by comma
  (rows) => rows.filter((row) => row.length > 1),    // remove empty rows
  ([header, ...data]) => data.map((row) =>            // convert to objects
    header.reduce((obj, key, i) => ({ ...obj, [key.trim()]: row[i]?.trim() }), {})
  )
);
```

### 2. Middleware Pattern

```js
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);

// Request processing middleware
const addTimestamp = (req) => ({ ...req, timestamp: Date.now() });
const validateAuth = (req) => {
  if (!req.token) throw new Error("Unauthorized");
  return { ...req, authenticated: true };
};
const parseBody = (req) => ({ ...req, body: JSON.parse(req.rawBody || "{}") });
const logRequest = (req) => {
  console.log(`[${req.method}] ${req.url} at ${req.timestamp}`);
  return req;
};

const processRequest = pipe(addTimestamp, validateAuth, parseBody, logRequest);
```

### 3. React/Redux Compose for Higher-Order Components

```js
// Wrapping a component with multiple HOCs
// Without compose:
const EnhancedComponent = withRouter(connect(mapState)(withTheme(MyComponent)));

// With compose (much cleaner):
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);
const EnhancedComponent = compose(
  withRouter,
  connect(mapState),
  withTheme
)(MyComponent);
```

---

## Edge Cases & Gotchas

1. **Empty compose/pipe**: What should `compose()()` return? Convention is the identity function:
   ```js
   const compose = (...fns) => {
     if (fns.length === 0) return (x) => x; // identity
     return (x) => fns.reduceRight((acc, fn) => fn(acc), x);
   };
   console.log(compose()(42)); // 42
   ```

2. **Single function**: `compose(f)` and `pipe(f)` should just return `f` (or a wrapper calling `f`):
   ```js
   const double = (x) => x * 2;
   const composed = compose(double);
   console.log(composed(5)); // 10
   ```

3. **Non-function arguments**: If someone passes a non-function, you will get a runtime error when trying to call it. No built-in type checking.

4. **Side effects**: Compose and pipe work best with **pure functions** (no side effects). If any function in the chain mutates external state, debugging becomes difficult.

5. **Error handling**: If any function in the chain throws, the entire pipeline fails. Consider wrapping in try/catch or using a Result/Either monad pattern for robust pipelines.

6. **Order confusion**: The most common mistake is confusing compose and pipe ordering:
   ```js
   // If you want: add 1, then double
   pipe(add1, double)(5);      // Correct: add1(5)=6, double(6)=12
   compose(double, add1)(5);   // Correct: add1(5)=6, double(6)=12

   compose(add1, double)(5);   // WRONG order: double(5)=10, add1(10)=11
   ```

7. **`this` context**: Compose/pipe lose `this` context. If you need to compose methods that rely on `this`, you need to bind them first or use a different pattern.

8. **Return value required**: Every function in the chain must return a value (the next function's input). If a function returns `undefined`, subsequent functions receive `undefined`.

---

## Interview Questions with Model Answers

### Q1: Implement `compose` from scratch.

**Model Answer:**

```js
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);
```

Explanation: `compose` takes any number of functions via rest parameters and returns a new function that takes an initial value `x`. It uses `reduceRight` to iterate through the functions from right to left, passing the accumulated result through each function.

For `compose(f, g, h)(x)`:
- Start with `acc = x`
- Apply `h`: `acc = h(x)`
- Apply `g`: `acc = g(h(x))`
- Apply `f`: `acc = f(g(h(x)))`

### Q2: Implement `pipe` from scratch. How does it differ from `compose`?

**Model Answer:**

```js
const pipe = (...fns) => (x) => fns.reduce((acc, fn) => fn(acc), x);
```

The only difference from `compose` is using `reduce` instead of `reduceRight`. This means functions execute from left to right instead of right to left.

- `compose(f, g, h)(x)` = `f(g(h(x)))` -- right to left
- `pipe(f, g, h)(x)` = `h(g(f(x)))` -- left to right

They are functionally equivalent when the argument order is reversed: `compose(f, g, h) === pipe(h, g, f)`.

Pipe is often preferred because the reading order matches the execution order, making it more intuitive.

### Q3: What is the practical difference between compose and pipe? When would you use each?

**Model Answer:**

- **Compose** follows mathematical convention (`f(g(x))`), which feels natural when you think of function composition academically. It is commonly used in Redux (`compose(applyMiddleware(...), devTools)`) and in Ramda/lodash-fp.

- **Pipe** follows natural reading order (left to right, like a Unix pipeline), which is more intuitive for most developers. It is used extensively in RxJS (`.pipe(map(...), filter(...), take(...))`), and is the preferred choice when building data transformation pipelines.

In practice, choose whichever your team/library convention uses. The functionality is identical; only the argument order differs.

### Q4: How would you handle async functions in compose/pipe?

**Model Answer:**

For async functions, instead of directly passing the accumulator, you chain with `.then()`:

```js
const asyncPipe = (...fns) => (x) =>
  fns.reduce((promise, fn) => promise.then(fn), Promise.resolve(x));

// Usage:
const result = await asyncPipe(
  fetchUser,
  enrichWithRole,
  formatForDisplay
)(userId);
```

This works because `Promise.resolve(x).then(fn1).then(fn2).then(fn3)` sequentially applies each function to the resolved value, supporting both sync and async functions in the same pipeline.

### Q5: What are the benefits of using compose/pipe over nested function calls?

**Model Answer:**

1. **Readability**: `pipe(step1, step2, step3)(data)` is far more readable than `step3(step2(step1(data)))`.
2. **Maintainability**: Easy to add, remove, or reorder steps in the pipeline.
3. **Reusability**: Each step is an independent, testable function. The composed pipeline is also reusable.
4. **Debugging**: You can insert a `tap` function (`(x) => { console.log(x); return x; }`) anywhere in the pipeline to inspect intermediate values.
5. **Separation of concerns**: Each function does one thing. Complex transformations are built from simple, composable pieces.

---

## Key Takeaways

- **Compose** executes functions **right to left**: `compose(f, g, h)(x) = f(g(h(x)))`. It uses `reduceRight`.
- **Pipe** executes functions **left to right**: `pipe(f, g, h)(x) = h(g(f(x)))`. It uses `reduce`.
- Both are **functionally equivalent** with reversed argument order: `compose(f, g, h) === pipe(h, g, f)`.
- Compose follows **mathematical notation** (`f . g`); pipe follows **natural reading order** (like a Unix pipeline).
- Both rely on **`reduce`/`reduceRight`** -- understanding these array methods is essential.
- Functions in the pipeline must be **unary** (single argument) except optionally the first function in pipe / last in compose.
- For **async pipelines**, chain with `Promise.resolve(x).then(fn)` instead of direct invocation.
- **Redux** uses compose for middleware; **RxJS** uses pipe for observable operators.
- Always use **pure functions** in compose/pipe for predictable, debuggable pipelines.
- Insert a **`tap`** function (`(x) => { console.log(x); return x; }`) to debug intermediate values in a pipeline.
- Handle **edge cases**: empty compose (Identity function), single function, and error propagation.
