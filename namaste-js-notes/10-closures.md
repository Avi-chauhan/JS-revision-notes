# Episode 10: Closures in JavaScript

## Concept Summary

A **closure** is a function bundled together with its **lexical environment**. In simpler terms, a closure gives a function access to its outer scope even after the outer function has returned and its execution context has been destroyed from the call stack.

Closures are one of the most fundamental and frequently asked concepts in JavaScript interviews. They are not a separate feature you "turn on" -- they are a natural consequence of how JavaScript handles functions and scope. Every function in JavaScript forms a closure.

> "A closure is the combination of a function and the lexical environment within which that function was declared." -- MDN

### The Core Idea

When a function is returned from another function, it **remembers** the variables from its outer (enclosing) scope. The inner function "closes over" the variables of the outer function, forming a closure. This happens because JavaScript functions carry a hidden internal property called `[[Environment]]` (or `[[Scope]]`) that holds a reference to the lexical environment in which the function was created.

**Critical Point:** Closures remember **references** to variables, NOT the **values** at the time of creation. This distinction is the source of many tricky interview questions.

---

## Core Concepts

### 1. Lexical Scoping

Before understanding closures, you must understand lexical scoping. **Lexical scope** means that the accessibility of variables is determined by the physical location of the variables in the source code (i.e., where you write them), not by where functions are called from.

```
+-------------------------------------------------+
|  Global Scope                                   |
|                                                 |
|  let name = "JavaScript"                        |
|                                                 |
|  +-------------------------------------------+  |
|  |  function outer()                         |  |
|  |                                           |  |
|  |  let count = 0                            |  |
|  |                                           |  |
|  |  +-------------------------------------+  |  |
|  |  |  function inner()                   |  |  |
|  |  |                                     |  |  |
|  |  |  // Can access: count, name         |  |  |
|  |  |  // (looks outward through scopes)  |  |  |
|  |  +-------------------------------------+  |  |
|  +-------------------------------------------+  |
+-------------------------------------------------+
```

### 2. How Closures Form

```
STEP 1: outer() is called
+----------------------------------+
|  Call Stack                      |
|  +----------------------------+  |
|  |  outer() Execution Context |  |
|  |  count = 0                 |  |
|  |  inner = function() {...}  |  |
|  +----------------------------+  |
|  |  Global Execution Context  |  |
|  +----------------------------+  |
+----------------------------------+

STEP 2: outer() returns inner
+----------------------------------+
|  Call Stack                      |
|  +----------------------------+  |
|  |  Global Execution Context  |  |
|  |  result = inner (returned) |  |
|  +----------------------------+  |
+----------------------------------+

   outer()'s execution context is GONE from the call stack...
   BUT inner still remembers outer's variables!

STEP 3: The Closure "Envelope"
+------------------------------------------+
|  CLOSURE (what result holds)             |
|                                          |
|  +------------------------------------+  |
|  |  Function: inner()                 |  |
|  |  { console.log(count); count++; }  |  |
|  +------------------------------------+  |
|                                          |
|  +------------------------------------+  |
|  |  Lexical Environment (remembered)  |  |
|  |  count -----> [memory reference]   |  |
|  +------------------------------------+  |
|                                          |
|  The function + its remembered scope     |
|  = CLOSURE                               |
+------------------------------------------+
```

### 3. Closures Remember References, Not Values

This is one of the most important things to understand. The closure does not take a "snapshot" of the variable values. It holds a **reference** (a link) to the actual variable in memory.

```
WRONG Mental Model:
  inner captures: count = 0  (frozen copy)

CORRECT Mental Model:
  inner captures: count ----> [ memory location where count lives ]
                               (whatever value count has NOW)

  If count changes AFTER the closure is formed,
  the closure sees the UPDATED value.
```

---

## Code Examples

### Example 1: Basic Closure -- Function Returning a Function

```js
function outer() {
  let count = 0;           // This variable lives in outer's scope

  function inner() {
    count++;                // inner "closes over" count
    console.log(count);
  }

  return inner;             // Return the function itself, not its result
}

const fn = outer();         // outer() runs, returns inner, then outer's
                            // execution context is destroyed from call stack

fn();  // Output: 1         // But inner still has access to count!
fn();  // Output: 2         // count persists because the closure holds
fn();  // Output: 3         // a reference to it in memory
```

**Explanation:** When `outer()` is called, it creates a local variable `count` and a function `inner`. It returns `inner`. Even though `outer` has finished executing and its execution context is removed from the call stack, the returned function `inner` still has access to `count`. This is the closure in action. The variable `count` is not garbage collected because `inner` still holds a reference to it.

---

### Example 2: Closure with Multiple Levels of Nesting

```js
function grandparent() {
  let a = 10;

  function parent() {
    let b = 20;

    function child() {
      let c = 30;
      console.log(a + b + c);  // Can access a, b, AND c
    }

    return child;
  }

  return parent;
}

const parentFn = grandparent();   // Returns parent function
const childFn = parentFn();       // Returns child function

childFn();  // Output: 60

// child closes over both parent's scope (b=20) AND grandparent's scope (a=10)
// This forms a "closure chain" through the scope chain
```

**Explanation:** Closures are not limited to one level. The `child` function forms a closure over both `parent`'s scope and `grandparent`'s scope. It can access `a` from `grandparent` and `b` from `parent`, even after both those functions have finished executing. The scope chain is preserved through the closure.

```
Scope Chain for child():
+----------+     +----------+     +--------------+
|  child   | --> |  parent  | --> | grandparent  |
|  c = 30  |     |  b = 20  |     |  a = 10      |
+----------+     +----------+     +--------------+
```

---

### Example 3: Closure Remembers Reference, Not Value

```js
function createClosure() {
  let x = 10;

  function display() {
    console.log(x);          // Closes over x (reference, not value)
  }

  x = 100;                   // Modify x AFTER defining display

  return display;
}

const show = createClosure();
show();  // Output: 100  (NOT 10!)

// Why? Because the closure holds a REFERENCE to x.
// By the time show() is called, x has already been changed to 100.
// The closure sees the current value of x, which is 100.
```

**Explanation:** Many beginners expect the output to be `10` because `display` was defined when `x` was `10`. But closures do not freeze the value. They hold a reference to the variable. When `display()` is finally called, it looks up `x` and finds `100` because `x` was reassigned before `createClosure` returned.

---

### Example 4: Data Encapsulation / Private Variables Using Closures

```js
function createCounter() {
  let count = 0;             // Private variable -- cannot be accessed directly

  return {
    increment: function() {
      count++;
      return count;
    },
    decrement: function() {
      count--;
      return count;
    },
    getCount: function() {
      return count;
    }
  };
}

const counter = createCounter();

console.log(counter.increment());  // Output: 1
console.log(counter.increment());  // Output: 2
console.log(counter.increment());  // Output: 3
console.log(counter.decrement());  // Output: 2
console.log(counter.getCount());   // Output: 2

// Trying to access count directly:
console.log(counter.count);        // Output: undefined
// count is truly private! It can only be accessed/modified through
// the returned methods that form closures over it.

// Each call to createCounter creates a separate closure with its own count:
const counter2 = createCounter();
console.log(counter2.getCount()); // Output: 0  (independent from counter)
```

**Explanation:** This is one of the most powerful uses of closures -- data encapsulation. The variable `count` is completely hidden from the outside world. The only way to interact with it is through the methods (`increment`, `decrement`, `getCount`) that are returned. These methods form closures over `count`, so they can access and modify it, but no outside code can. This simulates **private variables** in JavaScript.

---

### Example 5: Module Design Pattern

```js
const UserModule = (function() {
  // Private variables
  let users = [];
  let nextId = 1;

  // Private function
  function findUserIndex(id) {
    return users.findIndex(user => user.id === id);
  }

  // Public API (returned object)
  return {
    addUser: function(name) {
      const user = { id: nextId++, name: name };
      users.push(user);
      console.log(`User "${name}" added with ID ${user.id}`);
      return user;
    },

    removeUser: function(id) {
      const index = findUserIndex(id);
      if (index !== -1) {
        const removed = users.splice(index, 1)[0];
        console.log(`User "${removed.name}" removed`);
        return removed;
      }
      console.log("User not found");
      return null;
    },

    getUsers: function() {
      // Return a copy to prevent external mutation
      return [...users];
    },

    getUserCount: function() {
      return users.length;
    }
  };
})();  // IIFE -- immediately invoked

UserModule.addUser("Alice");       // User "Alice" added with ID 1
UserModule.addUser("Bob");         // User "Bob" added with ID 2
console.log(UserModule.getUsers());
// Output: [{ id: 1, name: "Alice" }, { id: 2, name: "Bob" }]

console.log(UserModule.getUserCount()); // Output: 2
UserModule.removeUser(1);              // User "Alice" removed

// Cannot access private variables:
console.log(UserModule.users);    // Output: undefined
console.log(UserModule.nextId);   // Output: undefined
```

**Explanation:** The Module Pattern uses an IIFE (Immediately Invoked Function Expression) combined with closures to create a module with private state. The IIFE runs once, creates the private variables (`users`, `nextId`) and the private function (`findUserIndex`), then returns an object containing only the public methods. These methods form closures over the private variables, providing controlled access. This pattern was the standard way to create modules in JavaScript before ES6 `import`/`export`.

---

### Example 6: The `once` Function

```js
function once(fn) {
  let hasRun = false;
  let result;

  return function(...args) {
    if (!hasRun) {
      result = fn.apply(this, args);  // Run the function
      hasRun = true;                  // Mark as run
    }
    return result;                    // Return cached result on subsequent calls
  };
}

const initialize = once(function(config) {
  console.log("Initializing with config:", config);
  return "Initialized!";
});

console.log(initialize({ debug: true }));
// Output:
//   Initializing with config: { debug: true }
//   Initialized!

console.log(initialize({ debug: false }));
// Output:
//   Initialized!
// (The function body does NOT run again. "Initializing..." is NOT printed.
//  The cached result from the first call is returned.)

console.log(initialize());
// Output:
//   Initialized!
// (Still returns the cached result, function never runs again)
```

**Explanation:** The `once` function is a classic closure use case. It wraps any function so that it can only be executed once. The closure remembers `hasRun` (whether the function has been called) and `result` (the cached return value). After the first call, `hasRun` is set to `true`, and all subsequent calls skip the function execution and return the cached result. This is useful for initialization logic, one-time event handlers, etc.

---

### Example 7: Memoization Using Closures

```js
function memoize(fn) {
  const cache = {};     // Cache stored in closure -- persists across calls

  return function(...args) {
    const key = JSON.stringify(args);   // Create a cache key from arguments

    if (cache[key] !== undefined) {
      console.log(`  Cache HIT for args: ${key}`);
      return cache[key];
    }

    console.log(`  Cache MISS for args: ${key}`);
    const result = fn.apply(this, args);
    cache[key] = result;               // Store in cache
    return result;
  };
}

// Example: expensive fibonacci calculation
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

const memoFib = memoize(function(n) {
  if (n <= 1) return n;
  return memoFib(n - 1) + memoFib(n - 2);  // Recursive calls also use cache
});

console.log(memoFib(10));
//   Cache MISS for args: [10]
//   Cache MISS for args: [9]
//   Cache MISS for args: [8]
//   ... (first time -- calculates)
//   Cache HIT for args: [8]   <-- already computed!
//   ... etc.
//   Output: 55

console.log(memoFib(10));
//   Cache HIT for args: [10]
//   Output: 55  (instant -- retrieved from cache)

// Simpler example:
const memoAdd = memoize(function(a, b) {
  return a + b;
});

console.log(memoAdd(2, 3));  // Cache MISS -> 5
console.log(memoAdd(2, 3));  // Cache HIT  -> 5
console.log(memoAdd(5, 7));  // Cache MISS -> 12
```

**Explanation:** Memoization is an optimization technique where you cache the results of expensive function calls and return the cached result when the same inputs occur again. The `cache` object is stored in the closure. It persists across function calls but is not accessible from outside, making it a clean, encapsulated solution. This is used extensively in React (`useMemo`, `React.memo`) and in dynamic programming.

---

### Example 8: Currying with Closures

```js
// Regular function
function add(a, b, c) {
  return a + b + c;
}

// Curried version using closures
function curriedAdd(a) {
  return function(b) {        // Closes over 'a'
    return function(c) {      // Closes over 'a' and 'b'
      return a + b + c;
    };
  };
}

console.log(curriedAdd(1)(2)(3));   // Output: 6
// Step by step:
// curriedAdd(1)       -> returns function(b) { ... }  with a=1 in closure
// curriedAdd(1)(2)    -> returns function(c) { ... }  with a=1, b=2 in closure
// curriedAdd(1)(2)(3) -> returns 1 + 2 + 3 = 6

// Partial application:
const addFive = curriedAdd(5);      // a=5 is remembered
const addFiveAndTen = addFive(10);  // b=10 is also remembered
console.log(addFiveAndTen(20));     // Output: 35 (5 + 10 + 20)

// Practical example: creating specialized functions
function multiply(a) {
  return function(b) {
    return a * b;
  };
}

const double = multiply(2);   // a=2 is locked in via closure
const triple = multiply(3);   // a=3 is locked in via closure

console.log(double(5));  // Output: 10
console.log(triple(5));  // Output: 15
```

**Explanation:** Currying transforms a function with multiple arguments into a sequence of functions, each taking a single argument. Each returned function forms a closure over the previously provided arguments. This enables partial application -- creating specialized versions of generic functions.

---

### Example 9: setTimeout with Closures

```js
function delayedGreeting(name) {
  let greeting = "Hello";

  setTimeout(function() {
    // This callback forms a closure over 'name' and 'greeting'
    console.log(`${greeting}, ${name}!`);
  }, 2000);

  greeting = "Hey";  // Modified BEFORE the timeout fires
}

delayedGreeting("Alice");
// After 2 seconds, Output: "Hey, Alice!"  (NOT "Hello, Alice!")
// Because the closure holds a REFERENCE to greeting,
// and greeting was changed to "Hey" before the callback ran.
```

---

### Example 10: Iterators Using Closures

```js
function createRangeIterator(start, end) {
  let current = start;

  return {
    next: function() {
      if (current <= end) {
        return { value: current++, done: false };
      }
      return { value: undefined, done: true };
    },
    reset: function() {
      current = start;  // start is also in the closure
    }
  };
}

const iter = createRangeIterator(1, 5);

console.log(iter.next());  // { value: 1, done: false }
console.log(iter.next());  // { value: 2, done: false }
console.log(iter.next());  // { value: 3, done: false }
console.log(iter.next());  // { value: 4, done: false }
console.log(iter.next());  // { value: 5, done: false }
console.log(iter.next());  // { value: undefined, done: true }

iter.reset();
console.log(iter.next());  // { value: 1, done: false }  (reset worked!)
```

**Explanation:** The `next` and `reset` methods form closures over `current` and `start`. The `current` variable maintains state between calls, acting as a private, persistent counter. This is the foundation of how iterators work in JavaScript.

---

### Example 11: Tricky Closure Question

```js
function createFunctions() {
  var fns = [];

  for (var i = 0; i < 3; i++) {
    fns.push(function() {
      console.log(i);
    });
  }

  return fns;
}

const functions = createFunctions();

functions[0]();  // Output: 3  (NOT 0!)
functions[1]();  // Output: 3  (NOT 1!)
functions[2]();  // Output: 3  (NOT 2!)

// Why? Because 'var' is function-scoped. There is only ONE 'i' shared
// by all three closures. By the time the functions are called,
// the loop has finished and i = 3.

// Fix with let:
function createFunctionsFixed() {
  var fns = [];

  for (let i = 0; i < 3; i++) {    // 'let' creates a new i per iteration
    fns.push(function() {
      console.log(i);
    });
  }

  return fns;
}

const fixedFunctions = createFunctionsFixed();

fixedFunctions[0]();  // Output: 0
fixedFunctions[1]();  // Output: 1
fixedFunctions[2]();  // Output: 2

// Fix with IIFE:
function createFunctionsIIFE() {
  var fns = [];

  for (var i = 0; i < 3; i++) {
    (function(j) {                    // IIFE creates new scope; j = current i
      fns.push(function() {
        console.log(j);
      });
    })(i);
  }

  return fns;
}

const iifeFunctions = createFunctionsIIFE();

iifeFunctions[0]();  // Output: 0
iifeFunctions[1]();  // Output: 1
iifeFunctions[2]();  // Output: 2
```

---

## Edge Cases and Gotchas

### Gotcha 1: Closures in Loops with `var`

As shown in Example 11, using `var` in a loop means all closures share the same variable. This is the single most common interview trap related to closures.

### Gotcha 2: Closures and `this`

```js
const obj = {
  name: "Alice",
  greet: function() {
    // 'this' refers to obj here
    setTimeout(function() {
      // 'this' does NOT refer to obj here!
      // Regular functions get their own 'this' based on how they are called.
      // setTimeout calls the callback as a regular function, so
      // 'this' is the global object (or undefined in strict mode).
      console.log(this.name);  // Output: undefined (not "Alice")
    }, 1000);
  }
};

obj.greet();

// Fix: use arrow function (arrows do not have their own 'this')
const obj2 = {
  name: "Alice",
  greet: function() {
    setTimeout(() => {
      // Arrow function inherits 'this' from greet's scope
      console.log(this.name);  // Output: "Alice"
    }, 1000);
  }
};

obj2.greet();
```

**Note:** `this` is NOT part of the closure. Closures capture variables from the lexical environment, but `this` is determined by how the function is called, not where it is defined (except for arrow functions which lexically bind `this`).

### Gotcha 3: Accidentally Creating Large Closures

```js
function processData() {
  const hugeArray = new Array(1000000).fill("data");  // Large data

  return function() {
    // Even if this function only uses a simple variable,
    // in some engines the entire scope might be retained.
    // However, modern engines like V8 are smart about this (see below).
    return "done";
  };
}

const fn = processData();
// If the engine is not optimized, hugeArray stays in memory
// because fn's closure might hold a reference to the entire scope.
```

### Gotcha 4: Closures Hold References to All Variables in Scope (or Do They?)

In theory, a closure has access to all variables in its enclosing scope. However, modern JavaScript engines like **V8** (Chrome, Node.js) perform an optimization: if the inner function never references a particular variable from the outer scope, that variable may be garbage collected even though the closure still exists. This is an optimization detail, not something the spec guarantees.

```js
function optimizedClosure() {
  let used = "I am used";
  let unused = "I am not used";  // V8 may garbage collect this

  return function() {
    console.log(used);
    // 'unused' is technically in scope, but since it is never
    // referenced in this function, V8 can optimize it away.
  };
}
```

---

## Garbage Collection and Closures

### How Closures Affect Garbage Collection

Normally, when a function finishes executing, its local variables are garbage collected because nothing references them anymore. But when a closure is formed, the inner function maintains a reference to the outer function's variables. This prevents garbage collection of those variables as long as the closure exists.

```
WITHOUT Closure:
  outer() executes -> local vars created -> outer() returns -> vars garbage collected
                                                                        ^
                                                               (no references remain)

WITH Closure:
  outer() executes -> local vars created -> inner returned -> outer() returns
                            |                    |
                            +--------------------+
                            inner still references these vars
                            -> vars are NOT garbage collected
                            -> they persist in memory
```

### V8 Engine Optimization

Modern engines like V8 are smart. They analyze which variables the inner function actually uses and only keep those alive:

```js
function example() {
  let a = "kept";          // Referenced by inner -> NOT garbage collected
  let b = "collected";     // NOT referenced by inner -> CAN be garbage collected
  let c = [1, 2, 3, 4];   // NOT referenced by inner -> CAN be garbage collected

  return function() {
    console.log(a);        // Only 'a' is used
  };
}
```

You can verify this in Chrome DevTools: set a breakpoint inside the inner function and inspect the "Closure" section in the Scope panel. You will see only the variables that are actually referenced, not all variables from the outer scope.

### Memory Leaks from Closures

Closures can cause memory leaks if not handled carefully:

```js
function setupHandler() {
  const element = document.getElementById("button");
  const hugeData = new Array(100000).fill("leak");

  element.addEventListener("click", function handler() {
    // This closure captures hugeData even if it only uses element
    console.log("clicked");
  });

  // Even if you null out the variable, the closure still holds the reference:
  // hugeData = null;  // This would fix the leak
}

// To prevent: set large variables to null when done,
// or restructure code to avoid capturing unnecessary variables.
```

---

## Disadvantages of Closures

1. **Over-consumption of memory**: Variables in closures are not garbage collected until the closure itself is garbage collected. If closures are long-lived (e.g., event handlers that are never removed), the variables they close over persist in memory.

2. **Potential memory leaks**: If closures inadvertently capture large objects or DOM elements, they can prevent those objects from being garbage collected, leading to memory leaks.

3. **Debugging complexity**: Variables in closures can be harder to inspect and debug because they exist in a "hidden" scope. The Chrome DevTools Scope panel helps, but it adds a layer of indirection.

4. **Performance overhead**: Creating closures has a slight performance cost compared to not creating them, though this is negligible in most applications. The bigger concern is memory usage from retained variables.

---

## Interview Questions with Model Answers

### Question 1: What is a closure? Can you explain with an example?

**Model Answer:**

A closure is a function bundled together with its lexical environment. When a function is defined inside another function, it forms a closure -- it "closes over" the variables from its outer scope and retains access to them even after the outer function has returned.

```js
function outer() {
  let message = "Hello from closure!";
  return function inner() {
    console.log(message);
  };
}

const fn = outer();
fn(); // "Hello from closure!"
```

Here, `inner` forms a closure over `message`. Even after `outer()` finishes executing and its execution context is removed from the call stack, `inner` still has access to `message` because the closure preserves a reference to the lexical environment.

---

### Question 2: What will the following code output and why?

```js
function test() {
  var a = 10;

  function inner() {
    console.log(a);
  }

  a = 20;
  return inner;
}

test()();
```

**Model Answer:**

The output is `20`. This is because closures hold a **reference** to the variable, not a copy of its value at the time the closure was created. When `inner` is defined, it closes over the variable `a`. Before `inner` is returned, `a` is reassigned to `20`. When `inner()` is finally invoked, it looks up `a` through the closure reference and finds the current value, which is `20`.

---

### Question 3: How can closures be used for data privacy?

**Model Answer:**

Closures allow us to create private variables in JavaScript. Since JavaScript does not have traditional access modifiers like `private` (outside of classes), closures provide a way to hide data that should not be directly accessible.

```js
function createBankAccount(initialBalance) {
  let balance = initialBalance;  // Private

  return {
    deposit: function(amount) {
      if (amount > 0) {
        balance += amount;
        return `Deposited ${amount}. Balance: ${balance}`;
      }
      return "Invalid amount";
    },
    withdraw: function(amount) {
      if (amount > 0 && amount <= balance) {
        balance -= amount;
        return `Withdrew ${amount}. Balance: ${balance}`;
      }
      return "Insufficient funds or invalid amount";
    },
    getBalance: function() {
      return balance;
    }
  };
}

const account = createBankAccount(1000);
console.log(account.getBalance());      // 1000
console.log(account.deposit(500));      // Deposited 500. Balance: 1500
console.log(account.withdraw(200));     // Withdrew 200. Balance: 1300
console.log(account.balance);           // undefined (truly private!)
```

The `balance` variable is inaccessible from outside. Only the `deposit`, `withdraw`, and `getBalance` methods can interact with it because they form closures over it. This provides true data encapsulation.

---

### Question 4: What are the disadvantages of closures?

**Model Answer:**

1. **Memory consumption**: Variables in closures are retained in memory as long as the closure exists. They are not garbage collected even after the outer function has finished executing. If many closures are created or they capture large data, this can lead to high memory usage.

2. **Memory leaks**: If a closure captures a reference to a large object or a DOM element, and the closure persists (e.g., as an event listener that is never removed), the captured data cannot be garbage collected, leading to memory leaks.

3. **Debugging difficulty**: Closed-over variables exist in a scope that is not immediately visible, making them harder to inspect during debugging.

However, modern JavaScript engines like V8 mitigate some of these issues by only retaining variables that are actually referenced by the inner function. Unreferenced variables from the outer scope may be garbage collected even if a closure exists.

---

### Question 5: Explain the difference between a closure and a regular function.

**Model Answer:**

Technically, every function in JavaScript is a closure because every function has access to variables from its outer scope (the lexical environment in which it was defined). However, the term "closure" is commonly used to refer to a function that continues to access variables from an outer scope after that outer scope's execution context has been removed from the call stack.

A "regular" function (one that does not access any free variables from its enclosing scope, or whose enclosing scope is still active) is technically still a closure, but it does not demonstrate the interesting behavior that makes closures notable.

The key distinction in practice:

```js
// "Regular" function -- does not utilize closure behavior
function add(a, b) {
  return a + b;
}

// Function that demonstrates closure behavior
function makeAdder(a) {
  return function(b) {  // Uses 'a' from outer scope after outer has returned
    return a + b;
  };
}

const add5 = makeAdder(5);
add5(3);  // 8 -- 'a' is accessed from closure even though makeAdder() is done
```

---

## Key Takeaways

- A **closure** is a function bundled with its lexical environment. It "remembers" variables from the scope where it was created.
- Closures are formed every time a function is created. They are a fundamental part of JavaScript, not an optional feature.
- Closures hold **references** to variables, not copies of their values. If the variable changes after the closure is formed, the closure sees the updated value.
- Even after the outer function finishes executing and its execution context is gone from the call stack, the inner function retains access to the outer function's variables through closure.
- **Uses of closures**: Module pattern, currying, `once` functions, memoization, maintaining state in async code (setTimeout, promises), iterators, data hiding / private variables.
- **Disadvantages**: Memory over-consumption, potential memory leaks, harder debugging.
- Modern JS engines like **V8** optimize closures by only retaining variables that the inner function actually references, allowing unused variables to be garbage collected.
- Closures are foundational to many JavaScript patterns and frameworks (React hooks like `useState` and `useEffect` rely on closures internally).
- The classic interview trap is closures inside loops with `var`. Always understand why `var` produces unexpected results and how `let` or IIFEs fix it (covered in depth in Episode 11).
