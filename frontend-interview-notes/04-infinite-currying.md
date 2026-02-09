# Infinite Currying in JavaScript

## Concept Summary

**Infinite currying** (also called "recursive currying" or "indefinite-arity currying") is a pattern where a function can accept an **unlimited number of chained calls**, accumulating a result along the way. Unlike regular currying where the number of arguments is known in advance, infinite currying handles an arbitrary number of invocations.

The classic interview question:

```
sum(1)(2)(3)...(n)()  -->  should return 1 + 2 + 3 + ... + n
```

There is no `fn.length` to check against, so the function must use a **termination signal** (like an empty call `()`) or rely on **type coercion** (`valueOf`/`toString`) to resolve the accumulated value.

```
 sum(1)(2)(3)(4)()
    |   |   |   |  |
    v   v   v   v  v
   a=1 b=2 b=3 b=4 b=undefined  --> TERMINATE, return 10

 Each call returns a FUNCTION (not a value).
 The chain keeps going until the termination condition is met.

 Closure chain:
 +-----+     +-----+     +-----+     +-----+     +--------+
 | a=1 | --> | a=3 | --> | a=6 | --> | a=10| --> | return  |
 |     |     |     |     |     |     |     |     |   10    |
 +-----+     +-----+     +-----+     +-----+     +--------+
  sum(1)     sum(1)(2)  sum(1)(2)(3)  (3)(4)       (4)()
```

---

## Core Concepts

### Approach 1: Empty Call as Terminator

The simplest and most common approach. The function keeps returning a new function until it receives no argument (an empty call `()`), at which point it returns the accumulated value.

```js
function add(a) {
  return function (b) {
    if (b !== undefined) {
      return add(a + b); // Keep accumulating
    }
    return a; // Terminate and return the result
  };
}

console.log(add(1)(2)(3)());    // 6
console.log(add(5)(10)(15)());  // 30
console.log(add(1)());          // 1
console.log(add(0)(0)(0)());    // 0
```

**Step-by-step trace of `add(1)(2)(3)()`:**

```
 STEP 1: add(1)
 +----------------------------------+
 | a = 1                            |
 | Returns: function(b) { ... }     |
 |   This function has a=1 in its   |
 |   closure                        |
 +----------------------------------+
              |
              v
 STEP 2: (returned function)(2)    i.e., b = 2
 +----------------------------------+
 | b = 2                            |
 | b !== undefined --> true          |
 | return add(1 + 2) = add(3)       |
 +----------------------------------+
              |
              v
 STEP 3: add(3) returns function(b) { ... } with a=3 in closure
              |
              v
 STEP 4: (returned function)(3)    i.e., b = 3
 +----------------------------------+
 | b = 3                            |
 | b !== undefined --> true          |
 | return add(3 + 3) = add(6)       |
 +----------------------------------+
              |
              v
 STEP 5: add(6) returns function(b) { ... } with a=6 in closure
              |
              v
 STEP 6: (returned function)()     i.e., b = undefined
 +----------------------------------+
 | b = undefined                    |
 | b !== undefined --> false         |
 | return a --> return 6             |
 +----------------------------------+

 RESULT: 6
```

---

### Approach 2: Using `valueOf()` / `toString()` for Implicit Resolution

Sometimes interviewers want `add(1)(2)(3)` (without the final empty call) to resolve to the value `6`. This is possible through JavaScript's **type coercion** mechanism.

When JavaScript needs to convert an object (including a function) to a primitive value, it calls `valueOf()` (for numeric contexts) or `toString()` (for string contexts). By overriding these methods on the returned function, we can make the accumulated value accessible without an explicit termination call.

```js
function add(a) {
  function inner(b) {
    return add(a + b);
  }

  // When JS needs a primitive value, it calls valueOf
  inner.valueOf = function () {
    return a;
  };

  // When JS needs a string, it calls toString
  inner.toString = function () {
    return String(a);
  };

  return inner;
}

// These work because of implicit type coercion:
console.log(add(1)(2)(3) + 0);      // 6 (valueOf is called)
console.log(add(1)(2)(3) == 6);     // true (valueOf is called for ==)
console.log(`${add(1)(2)(3)}`);     // "6" (toString is called)
console.log(+add(1)(2)(3));         // 6 (unary + triggers valueOf)

// CAREFUL: strict equality does NOT trigger coercion
console.log(add(1)(2)(3) === 6);    // false (comparing function to number)

// To get the raw value, explicitly convert:
console.log(Number(add(1)(2)(3)));   // 6
console.log(add(1)(2)(3).valueOf()); // 6
```

```
 add(1)(2)(3)
    |
    v
 Returns a FUNCTION (inner) with:
   - inner.valueOf  = () => 6
   - inner.toString = () => "6"
    |
    v
 When used in an expression like  add(1)(2)(3) + 0:
   JS calls inner.valueOf() which returns 6
   Then computes 6 + 0 = 6
```

**Important:** The result of `add(1)(2)(3)` is still a **function**, not a number. It only becomes a number when JavaScript's type coercion kicks in (e.g., in arithmetic operations, `==` comparison, template literals, etc.).

---

### Approach 3: Named Recursive Pattern

A cleaner way to write the empty-call terminator pattern:

```js
function sum(a) {
  // Base case: if called with no arguments, return 0
  if (a === undefined) return 0;

  return function next(b) {
    // Termination: empty call
    if (b === undefined) return a;
    // Recursion: accumulate and continue
    return sum(a + b);
  };
}

console.log(sum(1)(2)(3)(4)(5)()); // 15
console.log(sum(100)(200)());       // 300
console.log(sum(42)());             // 42
console.log(sum());                 // 0
```

---

## Variations

### Variation 1: Infinite Multiplication

```js
function multiply(a) {
  return function (b) {
    if (b !== undefined) {
      return multiply(a * b);
    }
    return a;
  };
}

console.log(multiply(2)(3)(4)());   // 24
console.log(multiply(5)(5)());      // 25
console.log(multiply(1)(2)(3)(4)(5)()); // 120
```

### Variation 2: Multiple Arguments Per Call

A trickier variant where each call can receive multiple arguments:

```
sum(1, 2)(3)(4, 5)()  -->  15
```

```js
function sum(...args) {
  // Calculate the sum of all arguments in this call
  const total = args.reduce((acc, val) => acc + val, 0);

  return function (...nextArgs) {
    if (nextArgs.length === 0) {
      // Termination: empty call
      return total;
    }
    // Recursion: add current total to the next call's arguments
    return sum(total, ...nextArgs);
  };
}

console.log(sum(1, 2)(3)(4, 5)());     // 15
console.log(sum(1)(2)(3)(4)(5)());      // 15
console.log(sum(1, 2, 3, 4, 5)());      // 15
console.log(sum(10, 20)(30, 40)());     // 100
```

**Trace of `sum(1, 2)(3)(4, 5)()`:**

```
 STEP 1: sum(1, 2)
   args = [1, 2]
   total = 1 + 2 = 3
   Returns function(...nextArgs) with total=3 in closure

 STEP 2: (returned function)(3)
   nextArgs = [3]
   nextArgs.length > 0, so call sum(3, 3) = sum(total, ...nextArgs)

   sum(3, 3):
     args = [3, 3]
     total = 3 + 3 = 6
     Returns function(...nextArgs) with total=6 in closure

 STEP 3: (returned function)(4, 5)
   nextArgs = [4, 5]
   nextArgs.length > 0, so call sum(6, 4, 5)

   sum(6, 4, 5):
     args = [6, 4, 5]
     total = 6 + 4 + 5 = 15
     Returns function(...nextArgs) with total=15 in closure

 STEP 4: (returned function)()
   nextArgs = []
   nextArgs.length === 0 --> TERMINATE
   return total --> return 15

 RESULT: 15
```

### Variation 3: Currying with Different Operations

```js
function operate(operation) {
  // Returns a curried function for any binary operation
  return function chain(initial) {
    return function next(value) {
      if (value === undefined) return initial;
      return chain(operation(initial, value));
    };
  };
}

const addChain = operate((a, b) => a + b);
const mulChain = operate((a, b) => a * b);
const maxChain = operate((a, b) => Math.max(a, b));

console.log(addChain(1)(2)(3)(4)());  // 10
console.log(mulChain(1)(2)(3)(4)());  // 24
console.log(maxChain(3)(7)(2)(9)());  // 9
```

### Variation 4: Collect Arguments and Apply at the End

Instead of accumulating a result, collect all arguments and apply a function at termination:

```js
function collect(fn) {
  const args = [];

  return function accumulator(...newArgs) {
    if (newArgs.length === 0) {
      // Terminate: apply the function to all collected arguments
      return fn(...args);
    }
    args.push(...newArgs);
    return accumulator;
  };
}

const sumAll = collect((...args) => args.reduce((a, b) => a + b, 0));
console.log(sumAll(1)(2)(3)(4)()); // 10

const joinAll = collect((...args) => args.join("-"));
console.log(joinAll("a")("b")("c")()); // "a-b-c"

const maxAll = collect((...args) => Math.max(...args));
console.log(maxAll(3)(7)(2)(9)()); // 9
```

**Warning:** This particular implementation uses a **shared mutable array**, which means you cannot reuse `sumAll` after calling it with `()`. Each instance should be freshly created. A cleaner version uses pure recursion:

```js
function collect(fn) {
  function accumulator(args) {
    return function (...newArgs) {
      if (newArgs.length === 0) {
        return fn(...args);
      }
      return accumulator([...args, ...newArgs]);
    };
  }
  return accumulator([]);
}

// Now each call creates a new array, so there are no side effects.
const sumAll = collect((...args) => args.reduce((a, b) => a + b, 0));
console.log(sumAll(1)(2)(3)()); // 6
console.log(sumAll(10)(20)());  // 30 -- works correctly on reuse!
```

---

## How It Works Internally: The Closure Chain

Each invocation in the chain creates a new closure that captures the accumulated value. The chain is essentially a linked list of closures:

```
 add(1)(2)(3)(4)()

 +----------+      +----------+       +----------+       +----------+
 | CLOSURE 1|      | CLOSURE 2|       | CLOSURE 3|       | CLOSURE 4|
 |          |      |          |       |          |       |          |
 | a = 1    | ---> | a = 3    | --->  | a = 6    | --->  | a = 10   |
 | returns  |      | returns  |       | returns  |       | returns  |
 | function |      | function |       | function |       | function |
 +----------+      +----------+       +----------+       +----------+
   add(1)          (1)(2)=add(3)     (3)(3)=add(6)      (6)(4)=add(10)
                                                              |
                                                              v
                                                         ()  b=undefined
                                                              |
                                                              v
                                                           return 10
```

Each closure is **independent** and **immutable** (in the sense that `a` is never modified within a closure; instead, a new closure is created with a new value). This is what makes the pattern work -- no shared mutable state.

---

## Complete Interview-Ready Examples

### Example 1: The Classic `sum` Question

```js
// Q: Write a function sum such that sum(1)(2)(3)...(n)() returns the total.

function sum(a) {
  return function (b) {
    if (b !== undefined) return sum(a + b);
    return a;
  };
}

// Test cases:
console.log(sum(1)(2)());             // 3
console.log(sum(1)(2)(3)());          // 6
console.log(sum(1)(2)(3)(4)(5)());    // 15
console.log(sum(10)());               // 10
console.log(sum(0)(0)(0)());          // 0
console.log(sum(-1)(1)());            // 0
console.log(sum(1.5)(2.5)());         // 4
```

### Example 2: Without the Empty Call (Using valueOf)

```js
// Q: Write add such that add(1)(2)(3) evaluates to 6 (no empty call at end).

function add(a) {
  function inner(b) {
    return add(a + b);
  }
  inner.valueOf = () => a;
  inner.toString = () => `${a}`;
  return inner;
}

// Works in contexts that trigger type coercion:
console.log(+add(1)(2)(3));          // 6
console.log(add(1)(2)(3) + 0);       // 6
console.log(add(1)(2)(3) == 6);      // true
console.log(`Result: ${add(1)(2)(3)}`); // "Result: 6"

// Explicit conversion:
console.log(Number(add(10)(20)(30)));    // 60
console.log(add(5)(5)(5).valueOf());     // 15
console.log(add(2)(3)(4).toString());    // "9"
```

### Example 3: Composing Both Patterns

```js
// A version that supports BOTH termination styles:
// sum(1)(2)(3)()      --> 6 (empty call)
// +sum(1)(2)(3)       --> 6 (unary plus / valueOf)

function sum(a) {
  function next(b) {
    if (b === undefined) return a;
    return sum(a + b);
  }
  next.valueOf = () => a;
  next.toString = () => String(a);
  return next;
}

console.log(sum(1)(2)(3)());    // 6  (empty-call termination)
console.log(+sum(1)(2)(3));     // 6  (valueOf coercion)
console.log(`${sum(1)(2)(3)}`); // "6" (toString coercion)
```

### Example 4: Currying with Chained Method Syntax

```js
// Q: Create a calculator that supports chaining:
// calc(10).add(5).subtract(3).multiply(2).value()  --> 24

function calc(initial) {
  return {
    value: () => initial,
    add: (n) => calc(initial + n),
    subtract: (n) => calc(initial - n),
    multiply: (n) => calc(initial * n),
    divide: (n) => calc(initial / n),
  };
}

console.log(calc(10).add(5).subtract(3).multiply(2).value());
// (10 + 5) = 15, (15 - 3) = 12, (12 * 2) = 24
// Output: 24

console.log(calc(100).divide(2).add(10).multiply(3).value());
// (100 / 2) = 50, (50 + 10) = 60, (60 * 3) = 180
// Output: 180
```

This is related to infinite currying because each method returns a new object (similar to how each curried call returns a new function), enabling indefinite chaining.

---

## Edge Cases & Gotchas

### 1. Empty Call at the Start

```js
function sum(a) {
  if (a === undefined) return 0;
  return function (b) {
    if (b !== undefined) return sum(a + b);
    return a;
  };
}

console.log(sum());   // 0 -- handled by the guard clause
```

Without the guard clause, `sum()` would return a function (with `a = undefined`), and subsequent operations would produce `NaN`.

### 2. Passing `0` as an Argument

```js
function add(a) {
  return function (b) {
    if (b) {             // BUG! 0 is falsy!
      return add(a + b);
    }
    return a;
  };
}

console.log(add(1)(2)(0)()); // 3 -- WRONG! Should be 3, but (0) terminates early!
// The (0) call: b = 0, which is falsy, so it returns a=3 immediately.
// The final () never executes because (0) already returned 3.
// But wait -- we expected (0) to add 0 and ()  to terminate.

// FIX: Use explicit undefined check
function addFixed(a) {
  return function (b) {
    if (b !== undefined) { // Correct check
      return addFixed(a + b);
    }
    return a;
  };
}

console.log(addFixed(1)(2)(0)()); // 3 -- Correct: 1+2+0 = 3
```

The lesson: **never use truthiness checks** (`if (b)`) for the termination condition. Always use **`b !== undefined`** or **`arguments.length === 0`** or **`nextArgs.length === 0`**.

### 3. Strict Equality Does Not Trigger valueOf

```js
function add(a) {
  function inner(b) { return add(a + b); }
  inner.valueOf = () => a;
  return inner;
}

console.log(add(1)(2)(3) == 6);  // true  (== triggers coercion)
console.log(add(1)(2)(3) === 6); // false (=== does NOT coerce)

// typeof add(1)(2)(3) is "function", not "number"
console.log(typeof add(1)(2)(3)); // "function"
```

### 4. Type Coercion Pitfalls

```js
function add(a) {
  function inner(b) { return add(a + b); }
  inner.valueOf = () => a;
  inner.toString = () => String(a);
  return inner;
}

// String concatenation calls toString:
console.log("Sum: " + add(1)(2)(3)); // "Sum: 6"

// But what about console.log directly?
console.log(add(1)(2)(3));
// In Node.js: [Function: inner] (does NOT call valueOf/toString)
// In Chrome console: function inner(b) { ... }
// It is still a function! console.log does not trigger coercion.

// To see the value in console.log:
console.log(+add(1)(2)(3));     // 6
console.log(`${add(1)(2)(3)}`); // "6"
```

### 5. NaN Propagation

```js
function add(a) {
  return function (b) {
    if (b !== undefined) return add(a + b);
    return a;
  };
}

console.log(add(1)("hello")(3)());
// 1 + "hello" = "1hello" (string concatenation)
// "1hello" + 3 = "1hello3" (string concatenation)
// Result: "1hello3"

console.log(add(1)(NaN)(3)());
// 1 + NaN = NaN
// NaN + 3 = NaN
// Result: NaN
```

### 6. Single Argument Case

```js
function add(a) {
  return function (b) {
    if (b !== undefined) return add(a + b);
    return a;
  };
}

console.log(add(42)()); // 42 -- single value, immediately terminated
```

---

## Interview Questions with Model Answers

### Q1: Write a function `sum` that works like `sum(1)(2)(3)()` returning 6.

**Model Answer:**

```js
function sum(a) {
  return function (b) {
    if (b !== undefined) {
      return sum(a + b);
    }
    return a;
  };
}

console.log(sum(1)(2)(3)());       // 6
console.log(sum(5)(5)(5)(5)());    // 20
```

The key idea is that each call returns a new function that captures the running total in a closure. The recursion continues until an empty call is made (`b === undefined`), which triggers the base case and returns the accumulated sum.

---

### Q2: How can you make `add(1)(2)(3)` evaluate to 6 without a final empty call?

**Model Answer:**

By overriding `valueOf` and/or `toString` on the returned function. JavaScript calls these methods when it needs to convert the function to a primitive value (e.g., in arithmetic operations, template literals, or loose equality checks).

```js
function add(a) {
  function inner(b) {
    return add(a + b);
  }
  inner.valueOf = function () {
    return a;
  };
  inner.toString = function () {
    return String(a);
  };
  return inner;
}

console.log(+add(1)(2)(3));       // 6
console.log(add(1)(2)(3) == 6);   // true
console.log(`${add(1)(2)(3)}`);   // "6"
```

However, it is important to note that `add(1)(2)(3)` by itself is still a function -- the coercion only happens in specific contexts. `add(1)(2)(3) === 6` is `false` because strict equality does not trigger type coercion.

---

### Q3: Modify the infinite currying function to handle multiple arguments per call: `sum(1, 2)(3)(4, 5)()` should return 15.

**Model Answer:**

```js
function sum(...args) {
  const total = args.reduce((acc, val) => acc + val, 0);

  return function (...nextArgs) {
    if (nextArgs.length === 0) {
      return total;
    }
    return sum(total, ...nextArgs);
  };
}

console.log(sum(1, 2)(3)(4, 5)()); // 15
console.log(sum(1, 2, 3, 4, 5)()); // 15
console.log(sum(1)(2)(3)(4)(5)()); // 15
```

The modification is to use rest parameters (`...args`) and `reduce` to sum all arguments in a single call, then pass the running total forward. The termination condition checks if `nextArgs.length === 0` (empty call).

---

### Q4: Explain the closure chain in infinite currying. Why doesn't it cause memory leaks?

**Model Answer:**

Each call in the chain creates a new closure that captures the accumulated value. For example, `add(1)(2)(3)()` creates four closures:

1. First closure: `a = 1`
2. Second closure: `a = 3` (1+2)
3. Third closure: `a = 6` (3+3)
4. Final call: returns `6`

These closures form a chain, but it is NOT a memory leak because:

1. Each closure only references the **accumulated value** (a single number), not the entire chain of previous closures.
2. Once `add(a + b)` is called, the previous closure's function reference is no longer needed -- it was only used to call the next step.
3. JavaScript's garbage collector can free unreachable closures. After `add(1)(2)` returns `add(3)`, the closure with `a=1` is no longer referenced and can be garbage collected.
4. The chain is linear (each step replaces the previous), not accumulating like a tree structure.

In practical terms, even a very long chain like `add(1)(2)(3)...(1000)()` uses O(1) memory at any given point because old closures become eligible for GC as the chain progresses.

---

### Q5: What is the difference between regular currying, partial application, and infinite currying?

**Model Answer:**

| Aspect | Regular Currying | Partial Application | Infinite Currying |
|---|---|---|---|
| **Definition** | Transform `f(a,b,c)` into `f(a)(b)(c)` | Fix some args, return function for rest | Accumulate values across unlimited calls |
| **Arity** | Known in advance (`fn.length`) | Known in advance | Unknown / unlimited |
| **Termination** | Automatically when all args received | Automatically when all args received | Explicitly via `()` or type coercion |
| **Implementation** | Tracks args vs `fn.length` | Uses `bind()` or closures | Recursive function returning function |
| **Example** | `curry(add)(1)(2)(3)` | `add.bind(null, 1)(2, 3)` | `sum(1)(2)(3)()` |

Regular currying knows the expected argument count and invokes the function when all arguments are collected. Partial application fixes some arguments upfront. Infinite currying has no predetermined argument count and requires an explicit termination signal.

---

## Advanced: Combining Infinite Currying with Memoization

```js
function memoizedSum(memo = {}) {
  return function sum(a) {
    return function (b) {
      if (b !== undefined) {
        const key = `${a},${b}`;
        if (!(key in memo)) {
          memo[key] = a + b;
        }
        return sum(memo[key]);
      }
      return a;
    };
  };
}

// Not commonly asked, but demonstrates combining patterns.
```

---

## Advanced: Infinite Currying with Async Functions

```js
function asyncSum(a) {
  return function (b) {
    if (b !== undefined) {
      return asyncSum(a + b);
    }
    // Terminate: return a promise that resolves to the sum
    return Promise.resolve(a);
  };
}

// Usage:
asyncSum(1)(2)(3)().then((result) => {
  console.log(result); // 6
});

// Or with async/await:
async function main() {
  const result = await asyncSum(10)(20)(30)();
  console.log(result); // 60
}
```

---

## Summary: Patterns at a Glance

```
 PATTERN 1: Empty-call termination
 ---------------------------------
 function add(a) {
   return function(b) {
     if (b !== undefined) return add(a + b);
     return a;
   };
 }
 add(1)(2)(3)()  -->  6


 PATTERN 2: valueOf/toString coercion
 ------------------------------------
 function add(a) {
   function inner(b) { return add(a + b); }
   inner.valueOf = () => a;
   return inner;
 }
 +add(1)(2)(3)  -->  6


 PATTERN 3: Multi-argument per call
 -----------------------------------
 function sum(...args) {
   const total = args.reduce((a, b) => a + b, 0);
   return function(...next) {
     if (next.length === 0) return total;
     return sum(total, ...next);
   };
 }
 sum(1, 2)(3)(4, 5)()  -->  15
```

---

## Key Takeaways

- Infinite currying returns a **function** from each call, accumulating a value in the closure, until a **termination condition** is met.
- The two main termination strategies are: **(1) empty call** (`()` where `b === undefined` or `args.length === 0`) and **(2) type coercion** (overriding `valueOf`/`toString`).
- **Never use truthiness checks** (`if (b)`) for termination -- this breaks on falsy values like `0`, `""`, and `null`. Always use `b !== undefined` or `args.length === 0`.
- Each call creates a **new closure** with the updated accumulated value. Previous closures are eligible for garbage collection, so the pattern is memory-efficient.
- The `valueOf`/`toString` approach still returns a **function**, not a primitive. It only resolves to a value in contexts that trigger type coercion (arithmetic, template literals, `==`). **Strict equality (`===`)** does NOT trigger coercion.
- Multi-argument variants use **rest parameters** and `reduce` to handle any number of arguments per call.
- Infinite currying is a popular interview question because it tests **recursion**, **closures**, **type coercion**, and **higher-order functions** all at once.
- The pattern is conceptually related to method chaining (like jQuery or builder patterns) -- each step returns something callable, enabling indefinite composition.
