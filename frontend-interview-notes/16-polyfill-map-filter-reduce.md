# 16. Polyfill for Array.prototype.map, filter, and reduce

## Concept Summary

A **polyfill** is a piece of code that provides the functionality of a newer API on older environments that do not natively support it. Writing polyfills for `map`, `filter`, and `reduce` is one of the most frequently asked frontend interview questions because it tests your understanding of:

- How JavaScript higher-order functions work internally
- The `this` keyword in method calls
- Callback signatures and the role of each argument
- Sparse arrays and the `in` operator
- Immutability (returning new arrays vs. mutating)
- The difference between `thisArg` in map/filter vs. its absence in reduce

Interviewers love this topic because a correct polyfill proves you truly understand the language, not just its surface API.

---

## Why Polyfills Matter

1. **Deep understanding** -- You move from "I know how to use `.map()`" to "I know how `.map()` is implemented."
2. **Tested in almost every frontend interview** -- Companies like Google, Amazon, Flipkart, and startups alike ask this question.
3. **Teaches fundamentals** -- You learn about `this`, callbacks, sparse arrays, and array iteration internals.
4. **Foundation for custom utilities** -- Libraries like Lodash started as polyfills and utility extensions.

---

## Core Concepts

### How Array Methods Work Internally

```
  arr.map(callback, thisArg)
    |
    v
  +------------------------------------------+
  | 1. Validate callback is a function       |
  | 2. Create empty result array             |
  | 3. Loop from i = 0 to arr.length - 1     |
  |    a. Check if index i EXISTS (sparse)   |
  |    b. Call callback.call(thisArg,         |
  |         arr[i], i, arr)                   |
  |    c. Store return value in result[i]     |
  | 4. Return result                          |
  +------------------------------------------+
```

### The Three Callback Signatures

```
  map    callback(element, index, array)          --> returns transformed element
  filter callback(element, index, array)          --> returns boolean (truthy/falsy)
  reduce callback(accumulator, element, index, array) --> returns new accumulator
                    ^
                    |
            Extra first argument!
```

### Sparse Arrays -- Why `i in this` Matters

```js
const sparse = [1, , 3]; // Index 1 does not exist (hole)

// sparse.length === 3
// 0 in sparse === true
// 1 in sparse === false   <-- the hole
// 2 in sparse === true

// Native .map() SKIPS holes:
sparse.map(x => x * 2); // [2, empty, 6]  -- the hole is preserved
```

A correct polyfill must replicate this behavior using the `in` operator.

---

## Polyfill for Array.prototype.map

### Full Implementation

```js
Array.prototype.myMap = function (callback, thisArg) {
  // 1. Type check -- native map throws TypeError if callback is not a function
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }

  // 2. Create a new array to hold results (map NEVER mutates the original)
  const result = [];

  // 3. Iterate over every index from 0 to this.length - 1
  for (let i = 0; i < this.length; i++) {
    // 4. Only process indices that actually exist (skip sparse holes)
    //    `i in this` returns false for holes in sparse arrays
    if (i in this) {
      // 5. Call the callback with:
      //    - thisArg as the `this` context (or undefined if not provided)
      //    - this[i]  = current element
      //    - i        = current index
      //    - this     = the original array being mapped
      // 6. Assign the return value to the SAME index in result
      //    (this preserves holes: result will also be sparse if input is sparse)
      result[i] = callback.call(thisArg, this[i], i, this);
    }
  }

  // 7. Return the new array
  return result;
};
```

### Line-by-Line Explanation

| Line | Purpose |
|------|---------|
| `this` | Refers to the array on which `.myMap()` was called (e.g., `[1,2,3].myMap(...)` -- `this` is `[1,2,3]`) |
| `typeof callback !== "function"` | Matches native behavior: `[1].map(123)` throws `TypeError: 123 is not a function` |
| `const result = []` | map always returns a **new** array; it does not mutate the original |
| `i in this` | The `in` operator checks if the property (index) exists on the object -- returns `false` for sparse holes |
| `callback.call(thisArg, ...)` | `.call()` lets us set the `this` inside the callback to `thisArg`. If `thisArg` is `undefined`, `this` inside callback is `undefined` (strict mode) or `globalThis` (sloppy mode) |
| `result[i] = ...` | We assign by index, NOT push. This preserves sparse holes in the output |

### Why `thisArg` Exists

```js
const multiplier = {
  factor: 3,
};

const nums = [1, 2, 3];

// Without thisArg -- must use arrow function or .bind()
const tripled1 = nums.map(function (n) {
  return n * this.factor; // `this` is undefined in strict mode!
});
// TypeError or NaN

// With thisArg -- the second argument to .map() sets `this` inside the callback
const tripled2 = nums.map(function (n) {
  return n * this.factor; // `this` is `multiplier` --> this.factor is 3
}, multiplier);
console.log(tripled2); // [3, 6, 9]

// Using our polyfill:
const tripled3 = nums.myMap(function (n) {
  return n * this.factor;
}, multiplier);
console.log(tripled3); // [3, 6, 9] -- identical behavior!
```

### Testing Against Native Behavior

```js
// Test 1: Basic transformation
console.log([1, 2, 3].myMap(x => x * 2));
// [2, 4, 6] -- same as [1, 2, 3].map(x => x * 2)

// Test 2: Callback receives all three arguments
[10, 20, 30].myMap((elem, idx, arr) => {
  console.log(elem, idx, arr);
});
// 10 0 [10, 20, 30]
// 20 1 [10, 20, 30]
// 30 2 [10, 20, 30]

// Test 3: Sparse array handling
const sparse = [1, , 3];
console.log(sparse.myMap(x => x * 2));
// [2, empty, 6] -- hole at index 1 is preserved

// Test 4: Does not mutate original
const original = [1, 2, 3];
const mapped = original.myMap(x => x + 10);
console.log(original); // [1, 2, 3] -- unchanged
console.log(mapped);   // [11, 12, 13]

// Test 5: thisArg with regular function
const result = [1, 2].myMap(function (x) {
  return x + this.bonus;
}, { bonus: 100 });
console.log(result); // [101, 102]

// Test 6: TypeError for non-function callback
try {
  [1, 2].myMap("not a function");
} catch (e) {
  console.log(e.message); // "not a function is not a function"
}
```

---

## Polyfill for Array.prototype.filter

### Full Implementation

```js
Array.prototype.myFilter = function (callback, thisArg) {
  // 1. Type check
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }

  // 2. Create a new array for elements that pass the test
  const result = [];

  // 3. Iterate over every index
  for (let i = 0; i < this.length; i++) {
    // 4. Skip holes in sparse arrays
    if (i in this) {
      // 5. Call the callback -- if it returns a TRUTHY value, include the element
      if (callback.call(thisArg, this[i], i, this)) {
        // 6. PUSH (not assign by index) -- filter does NOT preserve original indices
        result.push(this[i]);
      }
    }
  }

  // 7. Return the new filtered array
  return result;
};
```

### Key Difference from map: `push` vs. Index Assignment

This is a critical distinction interviewers look for:

```
  map:    result[i] = callback(...)    --> preserves indices, preserves holes
  filter: result.push(element)         --> re-indexes, creates dense array

  Example with sparse array [1, , 3, , 5]:

  .map(x => x):
    result = [1, empty, 3, empty, 5]   // indices: 0, _, 2, _, 4
    result.length === 5

  .filter(x => x > 2):
    result = [3, 5]                     // indices: 0, 1
    result.length === 2                 // re-indexed, no holes
```

Why? Because filter is about **selecting a subset** -- the output is a new dense array of elements that passed the test. Maintaining the original indices would create confusing gaps.

### Testing Against Native Behavior

```js
// Test 1: Basic filtering
console.log([1, 2, 3, 4, 5].myFilter(x => x > 3));
// [4, 5]

// Test 2: Filter with index
console.log([10, 20, 30, 40].myFilter((elem, idx) => idx % 2 === 0));
// [10, 30] -- elements at even indices

// Test 3: Truthy/falsy -- filter keeps elements where callback returns TRUTHY
console.log([0, 1, "", "hello", null, undefined, false, true, NaN].myFilter(Boolean));
// [1, "hello", true] -- only truthy values survive

// Test 4: Sparse array -- holes are skipped, result is dense
const sparse = [1, , 3, , 5];
console.log(sparse.myFilter(x => x > 0));
// [1, 3, 5] -- no holes in output

// Test 5: thisArg
const threshold = { min: 10 };
const filtered = [5, 10, 15, 20].myFilter(function (x) {
  return x >= this.min;
}, threshold);
console.log(filtered); // [10, 15, 20]

// Test 6: Does not mutate
const original = [1, 2, 3];
const result = original.myFilter(x => x !== 2);
console.log(original); // [1, 2, 3]
console.log(result);   // [1, 3]
```

---

## Polyfill for Array.prototype.reduce

### Full Implementation

```js
Array.prototype.myReduce = function (callback, initialValue) {
  // 1. Type check
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }

  let accumulator;
  let startIndex = 0;

  // 2. Handle the presence or absence of initialValue
  if (initialValue !== undefined) {
    // initialValue provided -- use it as the starting accumulator
    accumulator = initialValue;
  } else {
    // No initialValue -- we must use the first existing element
    // But first, check: is the array empty?
    if (this.length === 0) {
      throw new TypeError("Reduce of empty array with no initial value");
    }

    // Find the first index that actually exists (skip holes in sparse arrays)
    while (startIndex < this.length && !(startIndex in this)) {
      startIndex++;
    }

    // If we went past the end, the array has only holes -- treat as empty
    if (startIndex >= this.length) {
      throw new TypeError("Reduce of empty array with no initial value");
    }

    // Use the first existing element as the accumulator
    accumulator = this[startIndex];
    startIndex++; // Iteration starts from the NEXT index
  }

  // 3. Iterate from startIndex to the end
  for (let i = startIndex; i < this.length; i++) {
    // 4. Skip holes
    if (i in this) {
      // 5. Call callback with 4 arguments:
      //    accumulator, currentValue, currentIndex, array
      accumulator = callback(accumulator, this[i], i, this);
    }
  }

  // 6. Return the final accumulated value
  return accumulator;
};
```

### Reduce Callback -- 4 Arguments (Not 3!)

```
  callback(accumulator, currentValue, currentIndex, array)
              ^
              |
      This is the EXTRA argument that map/filter don't have
```

### Flow Diagram: How Reduce Works

```
  Array:  [10, 20, 30]
  Call:   arr.myReduce((acc, cur) => acc + cur, 0)

  +-------+-----+-----+--------+
  | Step  | acc | cur | Result |
  +-------+-----+-----+--------+
  | init  |  0  |  -- |   0    |  <-- initialValue = 0
  | i = 0 |  0  | 10  |  10    |  <-- 0 + 10
  | i = 1 | 10  | 20  |  30    |  <-- 10 + 20
  | i = 2 | 30  | 30  |  60    |  <-- 30 + 30
  +-------+-----+-----+--------+
  Return: 60
```

```
  Array:  [10, 20, 30]
  Call:   arr.myReduce((acc, cur) => acc + cur)   // NO initialValue!

  +-------+-----+-----+--------+
  | Step  | acc | cur | Result |
  +-------+-----+-----+--------+
  | init  | 10  |  -- |  10    |  <-- first element becomes accumulator
  | i = 1 | 10  | 20  |  30    |  <-- starts from index 1!
  | i = 2 | 30  | 30  |  60    |  <-- 30 + 30
  +-------+-----+-----+--------+
  Return: 60
```

### Critical: reduce Does NOT Accept `thisArg`

Unlike `map` and `filter`, the native `reduce` does **not** have a `thisArg` parameter. This is a subtle but important difference:

```js
// map:    arr.map(callback, thisArg)       <-- has thisArg
// filter: arr.filter(callback, thisArg)    <-- has thisArg
// reduce: arr.reduce(callback, initialValue)  <-- second arg is initialValue, NOT thisArg!
```

If you need a specific `this` inside a reduce callback, you must use `.bind()` or an arrow function.

### Handling Edge Cases

```js
// Edge Case 1: Empty array with no initialValue --> TypeError
try {
  [].myReduce((acc, cur) => acc + cur);
} catch (e) {
  console.log(e.message); // "Reduce of empty array with no initial value"
}

// Edge Case 2: Empty array WITH initialValue --> returns initialValue directly
console.log([].myReduce((acc, cur) => acc + cur, 42));
// 42 -- callback is never called, initialValue is returned as-is

// Edge Case 3: Single element, no initialValue --> returns that element
console.log([99].myReduce((acc, cur) => acc + cur));
// 99 -- callback is never called

// Edge Case 4: Sparse array without initialValue
const sparse = [, , 5, , 10];
// First existing element (index 2, value 5) becomes accumulator
// Iteration starts from index 3, skips hole at 3, processes 10 at index 4
console.log(sparse.myReduce((acc, cur) => acc + cur));
// 15 -- (5 + 10)

// Edge Case 5: initialValue of undefined vs. no initialValue
//   These are DIFFERENT! But our simple check `initialValue !== undefined`
//   cannot distinguish them. A production polyfill would check arguments.length.
```

### Production-Quality initialValue Check

```js
// The check `initialValue !== undefined` has a flaw:
// What if someone intentionally passes undefined as the initial value?
//   arr.reduce(callback, undefined)  <-- should use undefined as accumulator
//   arr.reduce(callback)             <-- should use first element
//
// A bulletproof check uses arguments.length:
Array.prototype.myReduceV2 = function (callback) {
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }

  const hasInitialValue = arguments.length >= 2;
  let accumulator;
  let startIndex = 0;

  if (hasInitialValue) {
    accumulator = arguments[1]; // Could be undefined, null, 0, etc.
  } else {
    if (this.length === 0) {
      throw new TypeError("Reduce of empty array with no initial value");
    }
    while (startIndex < this.length && !(startIndex in this)) {
      startIndex++;
    }
    if (startIndex >= this.length) {
      throw new TypeError("Reduce of empty array with no initial value");
    }
    accumulator = this[startIndex];
    startIndex++;
  }

  for (let i = startIndex; i < this.length; i++) {
    if (i in this) {
      accumulator = callback(accumulator, this[i], i, this);
    }
  }
  return accumulator;
};
```

### Testing Against Native Behavior

```js
// Test 1: Sum
console.log([1, 2, 3, 4].myReduce((acc, cur) => acc + cur, 0));
// 10

// Test 2: Flatten
console.log([[1, 2], [3, 4], [5]].myReduce((acc, cur) => acc.concat(cur), []));
// [1, 2, 3, 4, 5]

// Test 3: Count occurrences
const fruits = ["apple", "banana", "apple", "cherry", "banana", "apple"];
const count = fruits.myReduce((acc, fruit) => {
  acc[fruit] = (acc[fruit] || 0) + 1;
  return acc;
}, {});
console.log(count);
// { apple: 3, banana: 2, cherry: 1 }

// Test 4: Find max
console.log([3, 7, 2, 9, 1].myReduce((max, cur) => (cur > max ? cur : max)));
// 9 -- no initialValue, first element (3) is used as initial max

// Test 5: Pipe/compose functions
const pipe = (...fns) => (input) =>
  fns.myReduce((acc, fn) => fn(acc), input);

const transform = pipe(
  x => x + 1,
  x => x * 2,
  x => x - 3
);
console.log(transform(5)); // ((5 + 1) * 2) - 3 = 9
```

---

## Side-by-Side Comparison of All Three

```
  +-------------------+-------------------+-------------------+-------------------+
  | Feature           | myMap             | myFilter          | myReduce          |
  +-------------------+-------------------+-------------------+-------------------+
  | Returns           | New array (same   | New array (fewer  | Single value      |
  |                   | length*)          | or equal elems)   | (any type)        |
  +-------------------+-------------------+-------------------+-------------------+
  | Callback args     | (elem, idx, arr)  | (elem, idx, arr)  | (acc, elem,       |
  |                   |                   |                   |  idx, arr)        |
  +-------------------+-------------------+-------------------+-------------------+
  | Callback returns  | Transformed value | Boolean (truthy/  | New accumulator   |
  |                   |                   | falsy)            |                   |
  +-------------------+-------------------+-------------------+-------------------+
  | Has thisArg?      | YES (2nd param)   | YES (2nd param)   | NO (2nd param is  |
  |                   |                   |                   | initialValue)     |
  +-------------------+-------------------+-------------------+-------------------+
  | Sparse array      | Preserves holes   | Skips holes,      | Skips holes       |
  | behavior          | (assigns by idx)  | result is dense   |                   |
  |                   |                   | (pushes)          |                   |
  +-------------------+-------------------+-------------------+-------------------+
  | Mutates original? | No                | No                | No                |
  +-------------------+-------------------+-------------------+-------------------+

  * Same length only when there are no sparse holes; holes in input create holes in output.
```

---

## Chaining Polyfills Together

One of the beauties of these methods is chaining. Since `myMap` and `myFilter` return arrays, they can be chained:

```js
const data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Chain: get even numbers, double them, then sum
const result = data
  .myFilter(x => x % 2 === 0)   // [2, 4, 6, 8, 10]
  .myMap(x => x * 2)             // [4, 8, 12, 16, 20]
  .myReduce((acc, cur) => acc + cur, 0); // 60

console.log(result); // 60

// Equivalent with native methods:
const native = data
  .filter(x => x % 2 === 0)
  .map(x => x * 2)
  .reduce((acc, cur) => acc + cur, 0);

console.log(native); // 60
console.log(result === native); // true
```

---

## Edge Cases & Gotchas

### 1. Sparse Arrays Are Tricky

```js
const sparse = new Array(3); // [empty x 3] -- all holes, no values
console.log(sparse.myMap(x => 1));
// [empty x 3] -- callback is NEVER called!
// NOT [1, 1, 1] -- a common mistake

// But this is DIFFERENT:
const notSparse = [undefined, undefined, undefined];
console.log(notSparse.myMap(x => 1));
// [1, 1, 1] -- these indices exist, they just hold undefined
```

### 2. Callback Can Modify the Original Array (But Shouldn't)

```js
const arr = [1, 2, 3];
arr.myMap((elem, idx, array) => {
  if (idx === 0) array.push(4); // Mutating during iteration!
  return elem;
});
// The loop uses the ORIGINAL length (3), so element 4 is never visited.
// This matches native behavior.
```

### 3. Returning Undefined from map

```js
console.log([1, 2, 3].myMap(() => {}));
// [undefined, undefined, undefined]
// If callback returns nothing (undefined), map stores undefined -- NOT a hole!
```

### 4. filter with 0, "", and false

```js
console.log([0, 1, 2, 3].myFilter(x => x));
// [1, 2, 3] -- 0 is falsy!

console.log(["", "a", "b"].myFilter(x => x));
// ["a", "b"] -- empty string is falsy!

console.log([false, true, true].myFilter(x => x));
// [true, true]
```

### 5. reduce with Boolean Accumulator

```js
// Common bug: forgetting that reduce returns the last accumulator value
const hasNegative = [1, -2, 3].myReduce((acc, cur) => acc || cur < 0, false);
console.log(hasNegative); // true

// BUT if you forget initialValue:
const wrong = [1, -2, 3].myReduce((acc, cur) => acc || cur < 0);
console.log(wrong);
// 1 -- because acc starts as 1 (first element), which is truthy,
// so `1 || false` --> 1, `1 || true` --> 1
// The result is 1, not true/false! Always provide initialValue for non-sum use cases.
```

---

## Common Interview Mistakes

| Mistake | Why It's Wrong |
|---------|---------------|
| Forgetting `thisArg` in map/filter | Native methods support it; interviewer will ask about it |
| Using `result.push()` in map polyfill | Doesn't preserve sparse array holes; use index assignment |
| Using `result[i] = ...` in filter polyfill | Creates sparse output with wrong indices; use push |
| Not handling sparse arrays (`i in this`) | Holes should be skipped, not treated as `undefined` |
| Forgetting TypeError for non-function callback | Native methods throw; your polyfill should too |
| Adding `thisArg` to reduce | reduce doesn't have thisArg; its 2nd param is initialValue |
| Not handling empty array in reduce | Must throw TypeError when no initialValue provided |
| Using `initialValue !== undefined` in reduce | Fails when `undefined` is intentionally passed; use `arguments.length` |

---

## Interview Questions with Model Answers

### Q1: "Write a polyfill for Array.prototype.map."

**Model Answer:**

"Map takes a callback and optional thisArg, returns a new array of the same length where each element is transformed by the callback. Here's my implementation:"

```js
Array.prototype.myMap = function (callback, thisArg) {
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }
  const result = [];
  for (let i = 0; i < this.length; i++) {
    if (i in this) {
      result[i] = callback.call(thisArg, this[i], i, this);
    }
  }
  return result;
};
```

"Key points: I use `i in this` to handle sparse arrays, `callback.call(thisArg, ...)` to support the optional this context, and I assign by index rather than pushing to preserve the array structure."

---

### Q2: "What is the difference between map and filter in terms of their polyfill implementation?"

**Model Answer:**

"The core difference is in how they build the result array:

- **map** assigns the callback's return value at the same index: `result[i] = callback(...)`. This means sparse holes are preserved and the output has the same length as the input.
- **filter** only includes elements where the callback returns truthy, and it uses `result.push(element)`. This means the output is always a dense array with potentially fewer elements, and original indices are not preserved.

Both accept `thisArg` as a second parameter and both skip holes in sparse arrays."

---

### Q3: "Implement reduce. What happens if no initialValue is provided?"

**Model Answer:**

"When no initial value is provided, reduce uses the first element of the array as the accumulator and starts iteration from the second element. If the array is empty and no initial value is given, it throws a TypeError."

```js
Array.prototype.myReduce = function (callback, initialValue) {
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }
  const hasInit = arguments.length >= 2;
  let acc;
  let start = 0;
  if (hasInit) {
    acc = initialValue;
  } else {
    if (this.length === 0) throw new TypeError("Reduce of empty array with no initial value");
    while (start < this.length && !(start in this)) start++;
    if (start >= this.length) throw new TypeError("Reduce of empty array with no initial value");
    acc = this[start];
    start++;
  }
  for (let i = start; i < this.length; i++) {
    if (i in this) {
      acc = callback(acc, this[i], i, this);
    }
  }
  return acc;
};
```

---

### Q4: "Can you implement `flat` using reduce?"

**Model Answer:**

"Yes! `reduce` is powerful enough to implement many array methods:"

```js
// Single-level flatten
Array.prototype.myFlat = function () {
  return this.myReduce((acc, cur) => {
    return acc.concat(Array.isArray(cur) ? cur : [cur]);
  }, []);
};

console.log([1, [2, 3], [4, [5]]].myFlat());
// [1, 2, 3, 4, [5]] -- one level deep

// Deep flatten (recursive)
Array.prototype.myFlatDeep = function () {
  return this.myReduce((acc, cur) => {
    return acc.concat(Array.isArray(cur) ? cur.myFlatDeep() : [cur]);
  }, []);
};

console.log([1, [2, [3, [4]]]].myFlatDeep());
// [1, 2, 3, 4]
```

---

### Q5: "Why does reduce not have a thisArg parameter like map and filter?"

**Model Answer:**

"This is a design choice in the ECMAScript specification. The `reduce` method's second parameter is already reserved for `initialValue`, which serves a different and more critical purpose than `thisArg`. If you need a specific `this` context inside a reduce callback, you can use `.bind()`:

```js
const obj = { multiplier: 2 };

[1, 2, 3].reduce(function (acc, cur) {
  return acc + cur * this.multiplier;
}.bind(obj), 0);
// 12 -- (0 + 1*2 + 2*2 + 3*2)
```

Or simply use an arrow function that captures `this` from the surrounding scope. The absence of `thisArg` in reduce is one of those subtle details that shows you've actually read the spec."

---

## Key Takeaways

- **map** returns a new array of the same length; uses `result[i] = callback.call(thisArg, ...)`. Preserves sparse holes.
- **filter** returns a new dense array of elements that passed the truthy test; uses `result.push(this[i])`. Never preserves holes.
- **reduce** returns a single accumulated value; the callback receives `(accumulator, element, index, array)`. Does NOT have `thisArg`.
- All three skip holes in sparse arrays using the `i in this` check.
- All three throw `TypeError` if the callback is not a function.
- reduce additionally throws `TypeError` on an empty array when no `initialValue` is provided.
- For reduce, use `arguments.length >= 2` instead of `initialValue !== undefined` for a bulletproof check.
- None of these methods mutate the original array.
- These polyfills can be chained: `arr.myMap(...).myFilter(...).myReduce(...)`.
- In interviews, start with the basic structure, then mention edge cases (sparse arrays, thisArg, error handling) to stand out.
