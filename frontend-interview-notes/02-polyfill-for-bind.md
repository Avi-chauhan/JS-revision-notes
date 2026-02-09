# Writing a Polyfill for `Function.prototype.bind`

## Concept Summary

A **polyfill** is a piece of code that provides the functionality of a newer feature in environments that do not natively support it. Writing a polyfill for `bind()` is one of the most frequently asked JavaScript interview questions because it tests your understanding of:

- How `this` works in JavaScript
- Closures (capturing variables in an outer scope)
- `Function.prototype` and how methods are shared across all functions
- The `apply()` method
- Rest parameters and argument handling
- The difference between bind-time and call-time arguments

The basic idea: `bind()` returns a **new function** that, when called, invokes the original function with a specific `this` value and optionally pre-filled arguments (partial application).

```
 Original Function   .myBind(context, ...bindArgs)
        |                        |
        v                        v
  fn (captured        context (captured
   via closure)        via closure)
        |                        |
        +--------+---------------+
                 |
                 v
        Returns NEW function
                 |
                 v
       When called with ...callArgs:
       fn.apply(context, [...bindArgs, ...callArgs])
```

---

## Core Concepts

### Why Polyfills Matter in Interviews

1. They demonstrate you understand the **internal mechanics** of built-in methods, not just how to use them.
2. They test **closures**, **`this` binding**, **`apply()`**, and **higher-order functions** all at once.
3. They show whether you can think through **edge cases** (no arguments, partial application, `null` context).
4. Interviewers often ask you to build on a basic polyfill step-by-step, testing how far your understanding goes.

---

### Step-by-Step: Building the Polyfill

#### Step 1: The Skeleton

We attach `myBind` to `Function.prototype` so that every function can call it (just like the native `bind`).

```js
Function.prototype.myBind = function () {
  // TODO: implement
};
```

#### Step 2: Capture `this` (The Original Function)

Inside `myBind`, `this` refers to **the function on which `myBind` was called**. We need to save a reference to it because inside the returned function, `this` will refer to something else.

```js
Function.prototype.myBind = function (context) {
  const fn = this;
  // 'fn' is the original function (e.g., greet)
  // 'context' is the desired 'this' value (e.g., person)

  return function () {
    return fn.apply(context);
  };
};
```

```
 greet.myBind(person)
    |
    |  Inside myBind:
    |    this === greet  (the function that called myBind)
    |    context === person
    |    fn === greet (saved for later)
    |
    v
 Returns: function() { return greet.apply(person); }
    |
    v
 When this returned function is called:
    greet is invoked with this = person
```

#### Step 3: Handle Bind-Time Arguments

`bind()` also accepts arguments that are **pre-filled** (partial application). These come after the `context` argument.

```js
Function.prototype.myBind = function (context, ...args) {
  const fn = this;

  return function () {
    return fn.apply(context, args);
  };
};

// Test:
function greet(greeting, punctuation) {
  console.log(greeting + ", " + this.name + punctuation);
}

const person = { name: "Akshay" };
const bound = greet.myBind(person, "Hello", "!");
bound(); // "Hello, Akshay!"
```

#### Step 4: Handle Call-Time Arguments

The returned function should also accept its own arguments. These are **appended** after the bind-time arguments.

```js
Function.prototype.myBind = function (context, ...args) {
  const fn = this;

  return function (...callArgs) {
    // Combine bind-time args with call-time args
    return fn.apply(context, [...args, ...callArgs]);
  };
};

// Test:
const boundGreet = greet.myBind(person, "Hi");
boundGreet("!"); // "Hi, Akshay!"
// bind-time args: ["Hi"]
// call-time args: ["!"]
// combined: ["Hi", "!"]
```

This is our **complete basic polyfill**.

---

### The Complete Polyfill with Detailed Comments

```js
/**
 * Polyfill for Function.prototype.bind
 *
 * @param {*}    context  - The value to use as 'this' when the bound function is called
 * @param {...*} args     - Arguments to prepend to the bound function's arguments (partial application)
 * @returns {Function}    - A new function with 'this' bound to 'context'
 */
Function.prototype.myBind = function (context, ...args) {
  // Step 1: 'this' here refers to the function that myBind was called on.
  // For example, if we write greet.myBind(person), then 'this' === greet.
  // We store it in 'fn' because inside the returned function,
  // 'this' will refer to something else (the caller of the returned function).

  if (typeof this !== "function") {
    throw new TypeError("myBind must be called on a function");
  }

  const fn = this;

  // Step 2: Return a new function. This is what bind() does -- it does NOT
  // invoke the original function, it returns a new one.
  return function (...callArgs) {
    // Step 3: When this returned function is eventually called,
    // invoke the original function (fn) using apply().
    //
    // - 'context' is the desired 'this' value (captured via closure from myBind's argument)
    // - [...args, ...callArgs] merges:
    //     * args: arguments provided at bind-time (partial application)
    //     * callArgs: arguments provided when the bound function is actually called
    //
    // Example:
    //   const bound = greet.myBind(person, "Hello");  // args = ["Hello"]
    //   bound("!");                                    // callArgs = ["!"]
    //   // fn.apply(person, ["Hello", "!"])

    return fn.apply(context, [...args, ...callArgs]);
  };
};
```

---

### Closure Walkthrough: How Variables Are Captured

Understanding why this works requires understanding **closures**. Let's trace through it:

```
 STEP 1: greet.myBind(person, "Hello")
 +-----------------------------------------------+
 | myBind execution context:                      |
 |   this = greet       (the function)            |
 |   context = person   (the desired 'this')      |
 |   args = ["Hello"]   (bind-time arguments)     |
 |   fn = greet         (saved reference)         |
 |                                                |
 |   Returns a NEW anonymous function             |
 |   This function CLOSES OVER:                   |
 |     - fn (greet)                               |
 |     - context (person)                         |
 |     - args (["Hello"])                         |
 +-----------------------------------------------+
                     |
                     v
 STEP 2: The returned function is stored in 'bound'
 const bound = [function(...callArgs) { ... }]

 Even though myBind has finished executing,
 the returned function still has access to
 fn, context, and args through its CLOSURE.

                     |
                     v
 STEP 3: bound("!")
 +-----------------------------------------------+
 | Anonymous function execution context:          |
 |   callArgs = ["!"]                             |
 |   (from closure) fn = greet                    |
 |   (from closure) context = person              |
 |   (from closure) args = ["Hello"]              |
 |                                                |
 |   Executes: fn.apply(context, ["Hello", "!"])  |
 |   Which is: greet.apply(person, ["Hello", "!"])|
 |   Output: "Hello, Akshay!"                     |
 +-----------------------------------------------+
```

---

## Testing the Polyfill

### Test 1: Basic Usage

```js
function greet(greeting, punctuation) {
  return greeting + ", " + this.name + punctuation;
}

const person = { name: "Akshay" };

const bound = greet.myBind(person, "Hello", "!");
console.log(bound()); // "Hello, Akshay!"
```

### Test 2: Partial Application

```js
const partial = greet.myBind(person, "Namaste");
console.log(partial("!")); // "Namaste, Akshay!"
console.log(partial("?")); // "Namaste, Akshay?"
console.log(partial(".")); // "Namaste, Akshay."
```

### Test 3: No Pre-filled Arguments

```js
const noArgs = greet.myBind(person);
console.log(noArgs("Hey", "!!")); // "Hey, Akshay!!"
```

### Test 4: No Arguments at All

```js
function getName() {
  return this.name;
}

const bound2 = getName.myBind(person);
console.log(bound2()); // "Akshay"
```

### Test 5: Preserving Return Values

```js
function add(a, b) {
  return a + b;
}

const addFive = add.myBind(null, 5);
console.log(addFive(3));  // 8
console.log(addFive(10)); // 15
```

### Test 6: With `setTimeout`

```js
const user = {
  name: "Akshay",
  sayHi: function () {
    console.log("Hi, " + this.name);
  },
};

setTimeout(user.sayHi.myBind(user), 100);
// After 100ms: "Hi, Akshay"
```

### Test 7: Calling myBind on a Non-Function

```js
try {
  const notAFunction = "hello";
  Function.prototype.myBind.call(notAFunction, {});
} catch (e) {
  console.log(e.message); // "myBind must be called on a function"
}
```

---

## Edge Cases & Gotchas

### 1. `null` or `undefined` as Context

In native `bind()`, passing `null` or `undefined` in non-strict mode causes `this` to default to the global object. Our basic polyfill lets `apply()` handle this behavior, which it does automatically:

```js
function showThis() {
  console.log(this);
}

// Non-strict mode:
const bound = showThis.myBind(null);
bound(); // Window {...} or global object
// This is the same behavior as native bind
```

### 2. Empty Arguments

```js
function noParams() {
  return "works";
}

const bound = noParams.myBind({});
console.log(bound()); // "works"
```

### 3. Extra Call-Time Arguments Are Just Extra Parameters

```js
function logArgs(a, b) {
  console.log(a, b);
}

const bound = logArgs.myBind(null, "pre-filled");
bound("extra1", "extra2");
// Output: "pre-filled" "extra1"
// "extra2" is passed but not used by the function (it only takes 2 params)
```

### 4. Chaining myBind (Multiple binds)

Native `bind()` cannot re-bind `this` once bound. Our basic polyfill has slightly different behavior here because each `myBind` wraps in another closure. The first context wins because the innermost `apply()` uses the first bound context:

```js
function sayName() {
  console.log(this.name);
}

const obj1 = { name: "First" };
const obj2 = { name: "Second" };

const bound1 = sayName.myBind(obj1);
const bound2 = bound1.myBind(obj2);

bound2(); // "First" -- just like native bind, the first binding wins
// Why? bound2 calls bound1 with context=obj2, but bound1 ignores
// its 'this' and always uses obj1 (because it calls fn.apply(obj1, ...))
```

---

## Advanced: Handling the `new` Operator (Constructor Case)

The native `bind()` has a special behavior: if the bound function is called with `new`, the bound `this` is **ignored** and a fresh object is used instead. Our basic polyfill does NOT handle this. Here is an advanced version that does:

```js
Function.prototype.myBindAdvanced = function (context, ...args) {
  if (typeof this !== "function") {
    throw new TypeError("myBindAdvanced must be called on a function");
  }

  const fn = this;

  // Use a named function expression so it can reference itself
  const boundFn = function (...callArgs) {
    // Check if this function was called with 'new'.
    // If so, 'this' will be an instance of boundFn (created by 'new').
    // In that case, ignore the bound context and use the new 'this'.
    const isCalledWithNew = this instanceof boundFn;

    return fn.apply(
      isCalledWithNew ? this : context,
      [...args, ...callArgs]
    );
  };

  // Set up prototype chain so that 'instanceof' works correctly
  // and the new object inherits from the original function's prototype
  if (fn.prototype) {
    boundFn.prototype = Object.create(fn.prototype);
  }

  return boundFn;
};
```

```
 SCENARIO 1: Normal call

 const bound = Person.myBindAdvanced(someObj);
 bound("Akshay");
   -> this instanceof boundFn? NO (this is window/undefined)
   -> Uses: fn.apply(someObj, ["Akshay"])
   -> this = someObj

 SCENARIO 2: Called with 'new'

 const bound = Person.myBindAdvanced(someObj);
 const p = new bound("Akshay");
   -> this instanceof boundFn? YES (new creates instance of boundFn)
   -> Uses: fn.apply(this, ["Akshay"])
   -> this = newly created object (someObj is IGNORED)
```

**Testing the advanced version:**

```js
function Person(name, age) {
  this.name = name;
  this.age = age;
}

Person.prototype.greet = function () {
  return "Hi, I'm " + this.name;
};

const BoundPerson = Person.myBindAdvanced({ name: "SHOULD_BE_IGNORED" }, "Akshay");

// Normal call: uses the bound context
const obj = {};
BoundPerson.call(obj, 25);
// obj is NOT used because bound context takes precedence in normal calls
// Actually, the bound function ignores call/apply's thisArg just like native bind

// Constructor call: bound context is ignored
const p = new BoundPerson(25);
console.log(p.name);    // "Akshay" (not "SHOULD_BE_IGNORED")
console.log(p.age);     // 25
console.log(p.greet()); // "Hi, I'm Akshay"
console.log(p instanceof Person); // true
```

> **Note:** In most interviews, the basic polyfill (without `new` support) is sufficient. The advanced version is a bonus that shows deeper understanding.

---

## Common Mistakes Interviewees Make

### Mistake 1: Forgetting to Save `this` as `fn`

```js
// WRONG
Function.prototype.myBind = function (context) {
  return function () {
    // 'this' here is NOT the original function!
    // 'this' here refers to whatever calls this returned function
    return this.apply(context); // BUG!
  };
};

// CORRECT
Function.prototype.myBind = function (context) {
  const fn = this; // Save the reference!
  return function () {
    return fn.apply(context);
  };
};
```

### Mistake 2: Using `call()` Instead of `apply()` with Array Arguments

```js
// WRONG (when you have an array of arguments)
return fn.call(context, [...args, ...callArgs]);
// This passes the entire array as a SINGLE argument

// CORRECT
return fn.apply(context, [...args, ...callArgs]);
// apply() spreads the array as individual arguments

// ALSO CORRECT (using call with spread)
return fn.call(context, ...args, ...callArgs);
```

### Mistake 3: Not Merging Bind-Time and Call-Time Arguments

```js
// WRONG: Only uses bind-time arguments
Function.prototype.myBind = function (context, ...args) {
  const fn = this;
  return function () {
    return fn.apply(context, args); // Ignores call-time args!
  };
};

// CORRECT: Merges both sets of arguments
Function.prototype.myBind = function (context, ...args) {
  const fn = this;
  return function (...callArgs) {
    return fn.apply(context, [...args, ...callArgs]);
  };
};
```

### Mistake 4: Using Arrow Function for the Returned Function

```js
// PROBLEMATIC (cannot be used as constructor, and 'this' is lexical)
Function.prototype.myBind = function (context, ...args) {
  const fn = this;
  return (...callArgs) => {
    return fn.apply(context, [...args, ...callArgs]);
  };
  // Arrow function: 'this' inside it is lexical (from myBind's scope)
  // This means `this instanceof boundFn` cannot work for advanced version
};
```

While the arrow function version works for the basic case, it cannot support the `new` operator check in the advanced version. Stick with a regular function expression.

### Mistake 5: Not Returning the Result of `fn.apply()`

```js
// WRONG: Forgets to return
Function.prototype.myBind = function (context, ...args) {
  const fn = this;
  return function (...callArgs) {
    fn.apply(context, [...args, ...callArgs]); // Missing return!
  };
};

// If the original function returns a value, the bound function
// would always return undefined.
```

---

## Interview Questions with Model Answers

### Q1: Why do we need to store `this` in a variable like `fn` inside the polyfill?

**Model Answer:**

When `myBind` is called on a function (e.g., `greet.myBind(person)`), the value of `this` inside `myBind` is the function itself (`greet`). However, `myBind` returns a new inner function. When that inner function is eventually called, its own `this` will be determined by how it is called -- it will NOT be `greet` anymore. So we must capture the original function reference in a closure variable (`const fn = this`) while we still have access to it. The inner function then uses `fn` (via closure) to invoke the original function with `apply()`.

---

### Q2: Can you explain how partial application works in your polyfill?

**Model Answer:**

Partial application is achieved by merging two sets of arguments:

1. **Bind-time arguments (`args`)**: provided when `myBind()` is called. These are captured in the closure.
2. **Call-time arguments (`callArgs`)**: provided when the returned bound function is actually invoked.

The two are concatenated as `[...args, ...callArgs]` and passed to `fn.apply()`. This means bind-time args come first, then call-time args fill in the remaining parameters.

```js
function add(a, b, c) { return a + b + c; }
const addFive = add.myBind(null, 5);  // args = [5]
addFive(3, 2);                         // callArgs = [3, 2]
// fn.apply(null, [5, 3, 2]) --> 5 + 3 + 2 = 10
```

---

### Q3: What is the role of `apply()` in the polyfill? Could you use `call()` instead?

**Model Answer:**

`apply()` is used because it accepts arguments as an **array**, which is exactly what we have after merging `[...args, ...callArgs]`. We could use `call()` with the spread operator instead:

```js
return fn.call(context, ...args, ...callArgs);
```

Both are equivalent. However, `apply()` is the traditional choice and works in older environments that don't support the spread operator. In a polyfill (which by definition targets older environments), using `apply()` is more appropriate.

---

### Q4: How would you handle the case where `myBind` is called on something that is not a function?

**Model Answer:**

We should add a type check at the beginning of `myBind`:

```js
Function.prototype.myBind = function (context, ...args) {
  if (typeof this !== "function") {
    throw new TypeError(
      "Function.prototype.myBind - " +
      "what is trying to be bound is not callable"
    );
  }
  const fn = this;
  return function (...callArgs) {
    return fn.apply(context, [...args, ...callArgs]);
  };
};
```

This mirrors the native `bind()` behavior which throws a `TypeError` when called on a non-function value.

---

### Q5: Walk me through what happens step by step when this code runs:

```js
function multiply(a, b) { return a * b; }
const double = multiply.myBind(null, 2);
console.log(double(5));
```

**Model Answer:**

1. `multiply.myBind(null, 2)` is called.
2. Inside `myBind`: `this` is `multiply`, `context` is `null`, `args` is `[2]`.
3. `fn` is set to `multiply`.
4. A new anonymous function is created and returned. This function closes over `fn` (multiply), `context` (null), and `args` ([2]).
5. The returned function is stored in `double`.
6. `double(5)` is called.
7. Inside the returned function: `callArgs` is `[5]`.
8. `fn.apply(context, [...args, ...callArgs])` is executed, which becomes `multiply.apply(null, [2, 5])`.
9. `multiply` runs with `a = 2` and `b = 5`, returning `2 * 5 = 10`.
10. `console.log(10)` outputs `10`.

---

## Key Takeaways

- The polyfill for `bind()` is a **closure** that captures the original function (`fn`), the desired context, and any pre-filled arguments.
- Inside `myBind`, **`this` refers to the function** being bound (because `myBind` is called as a method on a function). This must be saved in a variable (`fn`) before returning the inner function.
- The returned function uses **`apply()`** to invoke the original function with the correct `this` and merged arguments.
- Arguments are merged in order: **bind-time arguments first, then call-time arguments**. This enables partial application.
- The basic polyfill does not handle the `new` operator. An advanced version checks `this instanceof boundFn` to decide whether to use the bound context or the newly created object.
- Common pitfalls include forgetting to save `this`, forgetting to merge argument arrays, forgetting to `return` the result of `fn.apply()`, and using arrow functions for the returned function.
- This polyfill question tests closures, `this`, `apply()`, and higher-order functions all in one -- the interviewer is looking for clear understanding of each piece.
