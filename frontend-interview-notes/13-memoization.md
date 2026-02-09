# 13 - Memoization in JavaScript

## Title & Concept Summary

**Memoization** is an optimization technique that speeds up programs by **caching the results** of expensive function calls and returning the cached result when the same inputs occur again. It trades **space (memory) for time (computation)**.

The word comes from the Latin "memorandum" (to be remembered). The idea is simple: if a function is **pure** (same inputs always produce the same outputs, no side effects), we can safely store its results keyed by the arguments. On subsequent calls with the same arguments, we skip the computation entirely and return the stored result.

Memoization is a classic interview topic. You will be asked to implement a `memoize` utility, apply it to problems like Fibonacci, and discuss when memoization is and is not appropriate.

---

## Core Concepts

### 1. How Memoization Works

```
MEMOIZATION FLOW:
=================

  memoize(fn) returns a new function that:

  Call with args ──► Is result in cache?
                        |
                   ┌────┴────┐
                   |         |
                  YES        NO
                   |         |
            Return cached    Call fn(args)
            result           Store result in cache
            (instant!)       Return result
```

```
BEFORE MEMOIZATION:
  factorial(100) ──► compute ──► result    (slow, every time)
  factorial(100) ──► compute ──► result    (slow, again)
  factorial(100) ──► compute ──► result    (slow, again)

AFTER MEMOIZATION:
  factorial(100) ──► compute ──► result    (slow, first time)
  factorial(100) ──► cache hit ──► result  (instant!)
  factorial(100) ──► cache hit ──► result  (instant!)
```

### 2. Requirements for Memoization

For memoization to work correctly, the function must be:

1. **Pure**: Same inputs must always produce the same output. No randomness, no reading from external state.
2. **Deterministic**: No side effects (no DOM manipulation, no API calls, no logging that matters).
3. **Referentially transparent**: You can replace the function call with its return value without changing program behavior.

### 3. Basic Implementation Using Plain Object

```js
function memoize(fn) {
  const cache = {};

  return function (...args) {
    const key = JSON.stringify(args);

    if (cache[key] !== undefined) {
      console.log("Cache hit for:", key);
      return cache[key];
    }

    console.log("Computing for:", key);
    const result = fn.apply(this, args);
    cache[key] = result;
    return result;
  };
}
```

**How it works step by step:**

```js
const add = (a, b) => a + b;
const memoizedAdd = memoize(add);

memoizedAdd(1, 2);
// key = "[1,2]"
// cache = {} --> not found
// compute: add(1, 2) = 3
// cache = { "[1,2]": 3 }
// return 3

memoizedAdd(1, 2);
// key = "[1,2]"
// cache = { "[1,2]": 3 } --> FOUND!
// return 3 (no computation)

memoizedAdd(3, 4);
// key = "[3,4]"
// cache = { "[1,2]": 3 } --> not found
// compute: add(3, 4) = 7
// cache = { "[1,2]": 3, "[3,4]": 7 }
// return 7
```

### 4. Implementation Using `Map` (Better)

A `Map` is preferred over a plain object because:
- Objects coerce all keys to strings
- `Map` preserves key type and handles any key efficiently
- `Map` has better performance for frequent additions/deletions

```js
function memoize(fn) {
  const cache = new Map();

  return function (...args) {
    const key = JSON.stringify(args);

    if (cache.has(key)) {
      return cache.get(key);
    }

    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}
```

### 5. The Cache Key Problem

`JSON.stringify` is the most common approach for generating cache keys, but it has significant limitations:

```js
// Problem 1: Object key ordering
JSON.stringify({ a: 1, b: 2 }); // '{"a":1,"b":2}'
JSON.stringify({ b: 2, a: 1 }); // '{"b":2,"a":1}'
// These are semantically identical objects but produce different keys!

// Problem 2: Circular references
const obj = {};
obj.self = obj;
// JSON.stringify(obj); // TypeError: Converting circular structure to JSON

// Problem 3: Functions and undefined are lost
JSON.stringify({ fn: () => {}, x: undefined }); // '{}'

// Problem 4: Special values
JSON.stringify(NaN);       // 'null'
JSON.stringify(Infinity);  // 'null'
JSON.stringify(undefined); // undefined (not a string!)

// Problem 5: Identical output for different types
JSON.stringify([1, 2, 3]); // '[1,2,3]'
JSON.stringify("1,2,3");   // '"1,2,3"'  -- actually different, but worth noting
```

**Alternative key strategies:**

```js
// Simple but limited: toString
const simpleKey = (...args) => args.map(String).join(",");
// simpleKey(1, "hello", true) = "1,hello,true"

// For single primitive arguments (fastest):
function memoizeSingleArg(fn) {
  const cache = new Map();
  return function (arg) {
    if (cache.has(arg)) return cache.get(arg);
    const result = fn.call(this, arg);
    cache.set(arg, result);
    return result;
  };
}

// Custom key function:
function memoizeWithKeyFn(fn, keyFn) {
  const cache = new Map();
  return function (...args) {
    const key = keyFn(...args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

// Usage: cache by user ID only (ignoring other params)
const getUserData = memoizeWithKeyFn(
  (userId, options) => fetchUser(userId, options),
  (userId) => userId // only cache by userId
);
```

### 6. WeakMap for Object Arguments (Prevent Memory Leaks)

When memoizing functions that take objects as arguments, `JSON.stringify` is expensive and the cache holds strong references (preventing garbage collection). `WeakMap` solves this for single-object-argument functions:

```js
function memoizeWithWeakMap(fn) {
  const cache = new WeakMap();

  return function (obj) {
    if (cache.has(obj)) {
      return cache.get(obj);
    }

    const result = fn.call(this, obj);
    cache.set(obj, result);
    return result;
  };
}

// Usage:
const processData = memoizeWithWeakMap((data) => {
  console.log("Processing...");
  return data.values.reduce((sum, v) => sum + v, 0);
});

const dataset = { values: [1, 2, 3, 4, 5] };
processData(dataset); // "Processing..." -> 15
processData(dataset); // 15 (cached, no "Processing..." log)

// When `dataset` is garbage collected, the cache entry is automatically removed
// No memory leak!
```

**Limitation**: `WeakMap` keys must be objects (not primitives), and it only works well for single-argument functions with object arguments.

---

## Code Examples

### Example 1: Fibonacci with Memoization (Classic Interview Example)

```js
// Without memoization -- exponential time O(2^n)
function fibSlow(n) {
  if (n <= 1) return n;
  return fibSlow(n - 1) + fibSlow(n - 2);
}

console.time("fibSlow(35)");
console.log(fibSlow(35)); // 9227465
console.timeEnd("fibSlow(35)"); // ~100-200ms (very slow!)

// With memoization -- linear time O(n)
function fibFast(n, memo = {}) {
  if (n <= 1) return n;
  if (memo[n] !== undefined) return memo[n];

  memo[n] = fibFast(n - 1, memo) + fibFast(n - 2, memo);
  return memo[n];
}

console.time("fibFast(35)");
console.log(fibFast(35)); // 9227465
console.timeEnd("fibFast(35)"); // <1ms (instant!)

// Using our generic memoize utility:
const memoize = (fn) => {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
};

// IMPORTANT: For recursive memoization, the recursive calls must also
// go through the memoized version:
const fib = memoize(function (n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2); // calls `fib` (memoized), not the raw function
});

console.time("fib(100)");
console.log(fib(100)); // 354224848179262000000 (handles n=100 easily!)
console.timeEnd("fib(100)"); // <1ms
```

```
FIBONACCI CALL TREE WITHOUT MEMOIZATION (exponential):
======================================================

                    fib(5)
                  /        \
              fib(4)        fib(3)
             /     \        /    \
          fib(3)  fib(2)  fib(2) fib(1)
          /   \   /   \   /   \
       fib(2) fib(1) fib(1) fib(0) fib(1) fib(0)
       /   \
    fib(1) fib(0)

  Total calls: 15 (many redundant -- fib(3) computed twice, fib(2) three times!)


FIBONACCI WITH MEMOIZATION (linear):
=====================================

  fib(5) -> compute, calls fib(4) and fib(3)
  fib(4) -> compute, calls fib(3) and fib(2)
  fib(3) -> compute, calls fib(2) and fib(1)
  fib(2) -> compute, calls fib(1) and fib(0)
  fib(1) -> compute (base case)
  fib(0) -> compute (base case)
  fib(2) -> CACHE HIT (already computed)
  fib(3) -> CACHE HIT (already computed)

  Total unique computations: 6 (each value computed exactly once!)
```

### Example 2: Memoizing an Expensive Calculation (Beginner)

```js
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      console.log(`  [cache hit] args: ${key}`);
      return cache.get(key);
    }
    console.log(`  [computing] args: ${key}`);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

// Expensive calculation: factorial
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}

const memoizedFactorial = memoize(factorial);

console.log(memoizedFactorial(10));
// [computing] args: [10]
// 3628800

console.log(memoizedFactorial(10));
// [cache hit] args: [10]
// 3628800 (instant, no recomputation)

console.log(memoizedFactorial(5));
// [computing] args: [5]
// 120 (different argument, needs computation)
```

### Example 3: Memoizing API Calls (Intermediate)

```js
function memoizeAsync(fn) {
  const cache = new Map();

  return async function (...args) {
    const key = JSON.stringify(args);

    if (cache.has(key)) {
      console.log("Returning cached result for:", key);
      return cache.get(key);
    }

    console.log("Fetching data for:", key);
    const result = await fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

// Simulate an API call
async function fetchUserById(id) {
  // Simulating network delay
  await new Promise((resolve) => setTimeout(resolve, 1000));
  return { id, name: `User_${id}`, fetchedAt: Date.now() };
}

const cachedFetchUser = memoizeAsync(fetchUserById);

// First call: waits 1 second
const user1 = await cachedFetchUser(42);
console.log(user1); // { id: 42, name: "User_42", fetchedAt: ... }

// Second call: instant (cached)
const user2 = await cachedFetchUser(42);
console.log(user2); // Same result, no delay

// Different user: waits 1 second
const user3 = await cachedFetchUser(99);
console.log(user3); // { id: 99, name: "User_99", fetchedAt: ... }
```

### Example 4: Memoize with Cache Size Limit -- LRU-Style (Advanced)

Unbounded caches can cause memory leaks. Here is a memoizer with a maximum cache size (evicts the oldest entry):

```js
function memoizeWithLimit(fn, maxSize = 100) {
  const cache = new Map();

  return function (...args) {
    const key = JSON.stringify(args);

    if (cache.has(key)) {
      // Move to end (most recently used) by deleting and re-inserting
      const value = cache.get(key);
      cache.delete(key);
      cache.set(key, value);
      return value;
    }

    const result = fn.apply(this, args);

    // Evict oldest entry if cache is full
    if (cache.size >= maxSize) {
      // Map iterates in insertion order -- first key is the oldest
      const oldestKey = cache.keys().next().value;
      cache.delete(oldestKey);
    }

    cache.set(key, result);
    return result;
  };
}

// Usage:
const memoizedFn = memoizeWithLimit((x) => x * x, 3); // max 3 entries

memoizedFn(1); // compute, cache: {1: 1}
memoizedFn(2); // compute, cache: {1: 1, 2: 4}
memoizedFn(3); // compute, cache: {1: 1, 2: 4, 3: 9}
memoizedFn(4); // compute, evict 1, cache: {2: 4, 3: 9, 4: 16}
memoizedFn(1); // compute AGAIN (was evicted), evict 2, cache: {3: 9, 4: 16, 1: 1}
memoizedFn(3); // cache hit, cache: {4: 16, 1: 1, 3: 9} (3 moved to end)
```

```
LRU CACHE EVICTION:
====================

  maxSize = 3

  State after each call:
  memoize(1): [1]
  memoize(2): [1, 2]
  memoize(3): [1, 2, 3]       <-- full
  memoize(4): [2, 3, 4]       <-- 1 evicted (oldest)
  memoize(1): [3, 4, 1]       <-- 2 evicted, 1 recomputed
  memoize(3): [4, 1, 3]       <-- cache hit, 3 moved to end (most recent)
```

### Example 5: Memoize with `this` Context (Intermediate)

```js
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args); // preserves `this` context
    cache.set(key, result);
    return result;
  };
}

const mathHelper = {
  multiplier: 10,
  multiply: memoize(function (x) {
    console.log("computing...");
    return x * this.multiplier; // `this` refers to mathHelper
  }),
};

console.log(mathHelper.multiply(5)); // computing... -> 50
console.log(mathHelper.multiply(5)); // 50 (cached, no "computing..." log)
console.log(mathHelper.multiply(3)); // computing... -> 30
```

### Example 6: Memoize That Returns Cache Stats (Advanced)

```js
function memoizeWithStats(fn) {
  const cache = new Map();
  let hits = 0;
  let misses = 0;

  const memoized = function (...args) {
    const key = JSON.stringify(args);

    if (cache.has(key)) {
      hits++;
      return cache.get(key);
    }

    misses++;
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };

  // Expose cache management methods
  memoized.getStats = () => ({
    hits,
    misses,
    hitRate: hits + misses > 0 ? (hits / (hits + misses) * 100).toFixed(1) + "%" : "N/A",
    cacheSize: cache.size,
  });

  memoized.clearCache = () => {
    cache.clear();
    hits = 0;
    misses = 0;
  };

  memoized.deleteFromCache = (...args) => {
    const key = JSON.stringify(args);
    return cache.delete(key);
  };

  return memoized;
}

// Usage:
const expensiveCalc = memoizeWithStats((n) => {
  let result = 0;
  for (let i = 0; i < n * 1000000; i++) result += Math.random();
  return result;
});

expensiveCalc(10);
expensiveCalc(20);
expensiveCalc(10); // cache hit
expensiveCalc(10); // cache hit
expensiveCalc(30);

console.log(expensiveCalc.getStats());
// { hits: 2, misses: 3, hitRate: "40.0%", cacheSize: 3 }
```

---

## Memoization in React

### `React.memo()` -- Memoize Components

```jsx
// Without React.memo: re-renders on EVERY parent render
function ExpensiveList({ items }) {
  console.log("ExpensiveList rendered");
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}

// With React.memo: only re-renders when `items` prop changes (shallow comparison)
const MemoizedExpensiveList = React.memo(ExpensiveList);

// With custom comparison:
const MemoizedWithCustomCompare = React.memo(
  ExpensiveList,
  (prevProps, nextProps) => {
    // Return true to SKIP re-render, false to allow re-render
    return prevProps.items.length === nextProps.items.length;
  }
);
```

### `useMemo()` -- Memoize Computed Values

```jsx
function Dashboard({ data }) {
  // Without useMemo: recalculates on EVERY render
  // const processedData = expensiveProcess(data);

  // With useMemo: only recalculates when `data` changes
  const processedData = useMemo(() => {
    console.log("Processing data...");
    return data.map((item) => ({
      ...item,
      score: calculateScore(item), // expensive computation
    }));
  }, [data]); // dependency array: recompute only when `data` changes

  return <Chart data={processedData} />;
}
```

### `useCallback()` -- Memoize Functions

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // Without useCallback: new function reference on every render
  // const handleClick = () => setCount(c => c + 1);

  // With useCallback: same function reference between renders
  const handleClick = useCallback(() => {
    setCount((c) => c + 1);
  }, []); // empty deps = function never changes

  // This prevents ExpensiveChild from re-rendering unnecessarily
  // (assuming ExpensiveChild is wrapped in React.memo)
  return <ExpensiveChild onClick={handleClick} />;
}
```

```
REACT MEMOIZATION SUMMARY:
===========================

  React.memo(Component)  -->  Memoizes the COMPONENT itself
                              Skips re-render if props haven't changed

  useMemo(() => value, [deps]) --> Memoizes a COMPUTED VALUE
                                   Recomputes only when deps change

  useCallback(() => fn, [deps]) --> Memoizes a FUNCTION REFERENCE
                                    Returns same reference between renders
                                    (useCallback(fn, deps) === useMemo(() => fn, deps))
```

---

## When NOT to Memoize

Memoization is not always beneficial. Here are cases where you should avoid it:

### 1. Functions with Side Effects

```js
// DO NOT memoize -- side effects make caching incorrect
function logAndAdd(a, b) {
  console.log(`Adding ${a} + ${b}`);  // side effect
  sendAnalytics("add", a, b);        // side effect
  return a + b;
}
// If memoized, the side effects would be skipped on cache hits
```

### 2. Functions Rarely Called with Same Arguments

```js
// DO NOT memoize -- each call has unique arguments
function generateId() {
  return Math.random().toString(36).substr(2, 9);
}
// Cache would grow indefinitely with no hits
```

### 3. Trivial Computations

```js
// DO NOT memoize -- computation is cheaper than cache lookup
const add = (a, b) => a + b;
// JSON.stringify + Map.has + Map.get is slower than just adding two numbers
```

### 4. Functions with Large Return Values

```js
// BE CAREFUL -- caching large objects consumes significant memory
function generateLargeReport(userId) {
  return { /* megabytes of data */ };
}
// Each cached entry could consume significant memory
```

### 5. Non-Pure Functions (External State)

```js
// DO NOT memoize -- result depends on external state, not just arguments
let tax = 0.08;
function calculateTotal(price) {
  return price * (1 + tax); // `tax` can change externally
}
// Memoized result would be stale if `tax` changes
```

---

## Edge Cases & Gotchas

1. **`JSON.stringify` key collisions with different types:**
   ```js
   const memoized = memoize((x) => typeof x);
   memoized(1);       // key: "[1]"    -> "number"
   memoized("1");     // key: '["1"]'  -> "string"  (different key -- OK in this case)
   memoized(true);    // key: "[true]" -> "boolean"
   memoized(null);    // key: "[null]" -> "object"

   // But:
   memoized(NaN);        // key: "[null]"  (NaN becomes null in JSON!)
   memoized(undefined);  // key: "[null]"  (undefined becomes null in JSON!)
   // NaN and undefined would collide with null!
   ```

2. **Cache grows unboundedly by default:** Without eviction, the cache grows forever. For long-running applications, this is a memory leak.

3. **Memoizing recursive functions requires care:**
   ```js
   // WRONG: inner recursive calls bypass the memoized version
   const factorial = memoize(function (n) {
     if (n <= 1) return 1;
     return n * factorial(n - 1); // This calls the RAW function if `factorial`
                                  // was defined before memoization!
   });

   // CORRECT: ensure the memoized reference is used in recursion
   const factorial = memoize(function (n) {
     if (n <= 1) return 1;
     return n * factorial(n - 1); // Works IF `factorial` variable was assigned
                                  // the memoized version BEFORE this function runs
   });
   // OR: define and memoize in one statement
   ```

4. **`this` context matters:** If you memoize a method, the same arguments with different `this` contexts will return the first cached result (which may be wrong). The cache key should include the context if needed.

5. **Return value `undefined`:** If the function legitimately returns `undefined`, using `cache[key] !== undefined` as the check will fail to recognize it as cached. Use `Map.has()` or `key in cache` instead.
   ```js
   // Bug:
   const cache = {};
   if (cache[key] !== undefined) { /* ... */ }
   // If fn returns undefined, this check fails and recomputes every time

   // Fix:
   const cache = new Map();
   if (cache.has(key)) { /* ... */ }
   // Map.has correctly identifies undefined values
   ```

6. **Cache invalidation is hard:** If the underlying data changes, the cached result becomes stale. You need manual cache clearing or TTL (time-to-live) policies.

7. **Concurrent calls with Promises:** If two callers request the same key before the first computation finishes, both will compute. To avoid this, cache the Promise itself:
   ```js
   function memoizeAsync(fn) {
     const cache = new Map();
     return function (...args) {
       const key = JSON.stringify(args);
       if (cache.has(key)) return cache.get(key);
       const promise = fn.apply(this, args); // cache the PROMISE, not the result
       cache.set(key, promise);
       return promise;
     };
   }
   ```

---

## Interview Questions with Model Answers

### Q1: What is memoization? Implement a `memoize` function.

**Model Answer:**

Memoization is an optimization technique where we cache the results of expensive function calls. When the function is called again with the same arguments, we return the cached result instead of recomputing it.

```js
function memoize(fn) {
  const cache = new Map();
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}
```

Key design decisions:
- `Map` is used instead of a plain object for better key handling and performance
- `JSON.stringify(args)` creates a unique string key from the arguments
- `fn.apply(this, args)` preserves the `this` context
- The cache is enclosed in a closure, private to the memoized function

### Q2: When would you use memoization and when would you avoid it?

**Model Answer:**

**Use memoization when:**
- The function is **pure** (same inputs always produce the same output)
- The function is **computationally expensive** (complex algorithms, heavy data processing)
- The function is called **frequently with the same arguments** (high cache hit rate)
- Examples: Fibonacci, path-finding algorithms, complex data transformations, expensive DOM calculations

**Avoid memoization when:**
- The function has **side effects** (API calls, DOM manipulation, logging)
- The function is **rarely called with repeated arguments** (cache grows with no hits)
- The function is **trivially fast** (cache overhead exceeds computation cost)
- The function returns **very large objects** (cache consumes too much memory)
- The function depends on **external mutable state** (cached results become stale)

### Q3: What are the downsides of memoization?

**Model Answer:**

1. **Memory consumption**: The cache grows with each unique set of arguments. Without eviction, it can cause memory leaks in long-running applications.
2. **Cache key complexity**: `JSON.stringify` is not perfect -- it fails with circular references, loses `undefined`/`function` values, and is itself computationally expensive for large objects.
3. **Stale data**: If the real-world data changes, cached results are outdated. There is no automatic invalidation.
4. **Not suitable for impure functions**: Memoizing functions with side effects skips those side effects on cache hits, which can cause bugs.
5. **Overhead for cheap operations**: For simple calculations, the overhead of key generation and cache lookup can exceed the original computation time.

### Q4: Explain `React.memo`, `useMemo`, and `useCallback`. How do they relate to memoization?

**Model Answer:**

All three are React's built-in memoization tools for optimizing re-renders:

- **`React.memo(Component)`**: A higher-order component that memoizes the rendered output. If the props have not changed (shallow comparison), React skips re-rendering and reuses the last rendered result.

- **`useMemo(() => value, [deps])`**: A Hook that memoizes a computed value. The expensive computation only re-runs when one of the dependencies changes. Useful for expensive calculations, filtered/sorted lists, or complex derived state.

- **`useCallback(fn, [deps])`**: A Hook that memoizes a function reference. Returns the same function instance between renders unless dependencies change. It is equivalent to `useMemo(() => fn, [deps])`. Useful when passing callbacks to `React.memo`-wrapped children to prevent unnecessary re-renders.

Rule of thumb: Only use these when you have a measurable performance problem. Premature memoization adds complexity without benefit and can even hurt performance due to the comparison overhead.

### Q5: Implement a memoized Fibonacci function and explain the performance improvement.

**Model Answer:**

```js
// Naive recursive: O(2^n) time, O(n) space (call stack)
function fibNaive(n) {
  if (n <= 1) return n;
  return fibNaive(n - 1) + fibNaive(n - 2);
}

// Memoized: O(n) time, O(n) space (cache + call stack)
function fibMemoized(n, memo = {}) {
  if (n <= 1) return n;
  if (memo[n] !== undefined) return memo[n];
  memo[n] = fibMemoized(n - 1, memo) + fibMemoized(n - 2, memo);
  return memo[n];
}
```

**Performance improvement**: Without memoization, `fib(n)` makes approximately `2^n` recursive calls because it recomputes the same subproblems repeatedly. For example, `fib(40)` makes over 300 million calls.

With memoization, each unique value of `n` is computed exactly once and then cached. Subsequent requests for the same value are instant lookups. This reduces the complexity from `O(2^n)` (exponential) to `O(n)` (linear) -- a massive improvement. `fib(40)` goes from 300+ million calls to just 40 unique computations.

This is a specific instance of **dynamic programming** (top-down approach with memoization).

---

## Key Takeaways

- **Memoization** caches function results to avoid redundant computation -- it trades **space for time**.
- Only memoize **pure functions** -- same inputs must always produce the same output, with no side effects.
- Basic implementation: use a **`Map`** for the cache, **`JSON.stringify(args)`** for the cache key, and **`fn.apply(this, args)`** to preserve context.
- **`JSON.stringify`** as a cache key has limitations: fails with circular references, loses `undefined`/functions, and `NaN`/`undefined` collide with `null`.
- **`Map`** is preferred over plain objects for caches: better key handling, preserves insertion order, has `.has()` for checking `undefined` values.
- **`WeakMap`** prevents memory leaks when caching by object keys, since entries are garbage collected when the key object is unreferenced.
- **Unbounded caches are memory leaks** -- implement cache size limits (LRU eviction) for production use.
- **Recursive memoization** requires the recursive calls to go through the memoized version, not the raw function.
- **React memoization**: `React.memo` for components, `useMemo` for computed values, `useCallback` for function references.
- **Fibonacci** is the classic example: memoization reduces `O(2^n)` to `O(n)`.
- **Do NOT memoize** functions with side effects, trivial computations, functions called with unique arguments, or functions depending on external mutable state.
- **Cache invalidation** is one of the hardest problems in computer science -- consider TTL (time-to-live) policies or manual cache clearing for data that can become stale.
