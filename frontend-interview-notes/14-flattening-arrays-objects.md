# 14. Flattening Arrays & Objects in JavaScript

## Concept Summary

**Flattening** is the process of transforming a nested (multi-dimensional) data structure into a single, flat (one-dimensional) structure. This is one of the most commonly asked interview topics because it tests your understanding of **recursion**, **iteration**, **data traversal**, and your ability to handle edge cases. Flattening applies to both **arrays** (converting nested arrays into a single-level array) and **objects** (converting deeply nested objects into flat key-value pairs with dot-notation keys).

---

## Table of Contents

1. [Array Flattening - The Problem](#1-array-flattening---the-problem)
2. [Built-in: Array.prototype.flat()](#2-built-in-arrayprototypeflat)
3. [Custom Implementations - Array Flattening](#3-custom-implementations---array-flattening)
4. [Object Flattening - The Problem](#4-object-flattening---the-problem)
5. [Object Flattening Implementation](#5-object-flattening-implementation)
6. [Unflattening (Reverse Operation)](#6-unflattening-reverse-operation)
7. [Edge Cases & Gotchas](#7-edge-cases--gotchas)
8. [Performance Considerations](#8-performance-considerations)
9. [Interview Questions with Model Answers](#9-interview-questions-with-model-answers)
10. [Key Takeaways](#10-key-takeaways)

---

## 1. Array Flattening - The Problem

Given a nested array of arbitrary depth, produce a single flat array containing all elements in order.

```
Input:  [1, [2, [3, [4]], 5]]
Output: [1, 2, 3, 4, 5]
```

### Visual: What Flattening Does

```
BEFORE (nested):
+---+-------------------+
| 1 | [2, [3, [4]], 5]  |
+---+---+-------------+-+
        | 2 | [3, [4]] | 5 |
        +---+---+----+-+---+
                | 3 | [4] |
                +---+---+--+
                      | 4 |
                      +---+

AFTER (flat):
+---+---+---+---+---+
| 1 | 2 | 3 | 4 | 5 |
+---+---+---+---+---+
```

### Why Is This Important?

- APIs sometimes return nested data that needs to be processed linearly
- Tree-to-list conversions in UI rendering (e.g., nested menus to flat lists)
- Combining results from recursive operations
- Extremely popular interview question that tests recursion fundamentals

---

## 2. Built-in: Array.prototype.flat()

ES2019 (ES10) introduced `Array.prototype.flat()` which flattens arrays natively.

### Syntax

```js
arr.flat();          // depth = 1 (default)
arr.flat(depth);     // flatten up to 'depth' levels
arr.flat(Infinity);  // flatten ALL levels, no matter how deep
```

### Examples

```js
// ---- Flat with default depth (1 level) ----
const arr1 = [1, [2, 3], [4, [5]]];
console.log(arr1.flat());
// Output: [1, 2, 3, 4, [5]]
// Explanation: Only the first level of nesting is removed.
// [2, 3] becomes 2, 3 but [5] remains nested because it was at depth 2.

// ---- Flat with depth = 2 ----
const arr2 = [1, [2, [3, [4]]]];
console.log(arr2.flat(2));
// Output: [1, 2, 3, [4]]
// Explanation: Two levels of nesting removed. [4] was at depth 3, so it survives.

// ---- Flat with Infinity ----
const arr3 = [1, [2, [3, [4, [5, [6]]]]]];
console.log(arr3.flat(Infinity));
// Output: [1, 2, 3, 4, 5, 6]
// Explanation: ALL nesting removed, regardless of depth.

// ---- flat() also removes empty slots (holes) ----
const arr4 = [1, , 3, , 5];  // sparse array with holes
console.log(arr4.flat());
// Output: [1, 3, 5]
// Explanation: Empty slots are removed during flattening.
```

### How flat() Handles Depth

```
Original: [1, [2, [3, [4]]]]

flat(0) => [1, [2, [3, [4]]]]     // no change (depth 0 = do nothing)
flat(1) => [1, 2, [3, [4]]]       // remove 1 level
flat(2) => [1, 2, 3, [4]]         // remove 2 levels
flat(3) => [1, 2, 3, 4]           // remove 3 levels (fully flat)
flat(Infinity) => [1, 2, 3, 4]    // remove ALL levels
```

---

## 3. Custom Implementations - Array Flattening

Interviewers will almost always ask you to implement `flat()` from scratch. Here are five approaches, from most common to most creative.

---

### Approach 1: Recursion + concat (Most Common Interview Answer)

```js
function flatten(arr) {
  let result = [];
  for (let item of arr) {
    if (Array.isArray(item)) {
      // If the item is an array, recursively flatten it
      // and concatenate the results
      result = result.concat(flatten(item));
    } else {
      // If the item is a primitive, push it directly
      result.push(item);
    }
  }
  return result;
}

// ---------- Testing ----------
console.log(flatten([1, [2, [3, [4]], 5]]));
// Output: [1, 2, 3, 4, 5]

console.log(flatten([1, [2, 3], 4, [5, [6, [7]]]]));
// Output: [1, 2, 3, 4, 5, 6, 7]

console.log(flatten([]));
// Output: []

console.log(flatten([1, 2, 3]));
// Output: [1, 2, 3]  (already flat, no change)
```

**How it works - step-by-step trace:**

```
flatten([1, [2, [3]]])

Step 1: item = 1
  - Not an array, push to result
  - result = [1]

Step 2: item = [2, [3]]
  - Is an array! Recurse: flatten([2, [3]])
    Step 2a: item = 2
      - Not an array, push to result
      - inner result = [2]
    Step 2b: item = [3]
      - Is an array! Recurse: flatten([3])
        Step 2b-i: item = 3
          - Not an array, push to result
          - innermost result = [3]
        Return [3]
      - concat [3] -> inner result = [2, 3]
    Return [2, 3]
  - concat [2, 3] -> result = [1, 2, 3]

Final: [1, 2, 3]
```

**Time Complexity:** O(n) where n is the total number of elements across all levels.
**Space Complexity:** O(n) for the result array + O(d) for the recursion stack where d is the max depth.

---

### Approach 2: Using reduce (Elegant & Concise)

```js
function flatten(arr) {
  return arr.reduce((acc, item) => {
    return acc.concat(Array.isArray(item) ? flatten(item) : item);
  }, []);
}

// ---------- Testing ----------
console.log(flatten([1, [2, [3, [4]], 5]]));
// Output: [1, 2, 3, 4, 5]

// Even more concise with arrow function:
const flattenOneLiner = (arr) =>
  arr.reduce((acc, item) =>
    acc.concat(Array.isArray(item) ? flattenOneLiner(item) : item), []);

console.log(flattenOneLiner([[1, 2], [3, [4, [5]]]]));
// Output: [1, 2, 3, 4, 5]
```

**How reduce works here:**

```
flatten([1, [2, [3]]])

reduce starts with acc = []

Iteration 1: acc = [],      item = 1       => [].concat(1)         => [1]
Iteration 2: acc = [1],     item = [2,[3]] => [1].concat(flatten([2,[3]]))
  Inner flatten([2, [3]]):
    Iteration A: acc = [],   item = 2       => [].concat(2)        => [2]
    Iteration B: acc = [2],  item = [3]     => [2].concat(flatten([3]))
      Inner flatten([3]):
        Iteration i: acc = [], item = 3     => [].concat(3)        => [3]
      Returns [3]
    => [2].concat([3]) => [2, 3]
  Returns [2, 3]
=> [1].concat([2, 3]) => [1, 2, 3]

Final: [1, 2, 3]
```

**Pros:** Very clean, functional style.
**Cons:** Creates many intermediate arrays due to `concat` (less memory-efficient for huge arrays).

---

### Approach 3: Using a Stack (Iterative, No Recursion)

```js
function flatten(arr) {
  const stack = [...arr];   // Copy array elements onto the stack
  const result = [];

  while (stack.length) {
    const item = stack.pop();  // Take from the END of the stack (LIFO)

    if (Array.isArray(item)) {
      // If it is an array, spread its elements back onto the stack
      stack.push(...item);
    } else {
      // If it is a primitive, add to the FRONT of result
      // (because we are popping from the end, order is reversed)
      result.unshift(item);
    }
  }

  return result;
}

// ---------- Testing ----------
console.log(flatten([1, [2, [3, [4]], 5]]));
// Output: [1, 2, 3, 4, 5]

console.log(flatten([[1, 2], [3, [4, [5, [6]]]]]));
// Output: [1, 2, 3, 4, 5, 6]
```

**How the stack approach works:**

```
flatten([1, [2, [3]]])

Initial stack (copied from arr): [1, [2, [3]]]

Iteration 1: pop() => [2, [3]]  (it is an array)
  stack.push(...[2, [3]]) => stack = [1, 2, [3]]
  result = []

Iteration 2: pop() => [3]       (it is an array)
  stack.push(...[3]) => stack = [1, 2, 3]
  result = []

Iteration 3: pop() => 3         (primitive)
  result.unshift(3) => result = [3]
  stack = [1, 2]

Iteration 4: pop() => 2         (primitive)
  result.unshift(2) => result = [2, 3]
  stack = [1]

Iteration 5: pop() => 1         (primitive)
  result.unshift(1) => result = [1, 2, 3]
  stack = []

Stack is empty. Done!
Final: [1, 2, 3]
```

**Why use a stack?**
- Avoids recursion entirely, so no risk of stack overflow on deeply nested arrays
- Interviewers love seeing iterative alternatives to recursive solutions
- Note: `result.unshift()` is O(n), making this less optimal. An alternative is to push and reverse at the end.

**Optimized stack version (avoids unshift):**

```js
function flatten(arr) {
  // Reverse the initial array so we process left-to-right with pop()
  const stack = [...arr].reverse();
  const result = [];

  while (stack.length) {
    const item = stack.pop();

    if (Array.isArray(item)) {
      // Push sub-elements in REVERSE order so they come out in correct order
      for (let i = item.length - 1; i >= 0; i--) {
        stack.push(item[i]);
      }
    } else {
      result.push(item);  // push instead of unshift -> O(1) amortized
    }
  }

  return result;
}

console.log(flatten([1, [2, [3, [4]], 5]]));
// Output: [1, 2, 3, 4, 5]
```

---

### Approach 4: The toString() Hack (Only for Numbers/Strings)

```js
const arr = [1, [2, [3, [4, [5]]]]];

// toString() on an array joins ALL elements with commas, flattening them
const flat = arr.toString().split(",").map(Number);

console.log(flat);
// Output: [1, 2, 3, 4, 5]

// How it works:
// Step 1: arr.toString()       => "1,2,3,4,5"
// Step 2: .split(",")          => ["1", "2", "3", "4", "5"]
// Step 3: .map(Number)         => [1, 2, 3, 4, 5]
```

**WARNING: This approach has severe limitations:**

```js
// PROBLEM 1: Only works with numbers (or simple strings)
const mixed = [1, [2, ["hello", [true]]]];
console.log(mixed.toString().split(",").map(Number));
// Output: [1, 2, NaN, NaN]  -- BROKEN for non-numbers

// PROBLEM 2: All values become strings, then must be converted back
const strArr = ["a", ["b", ["c"]]];
console.log(strArr.toString().split(","));
// Output: ["a", "b", "c"]  -- Works, but every value is a string

// PROBLEM 3: Loses type information entirely
const withNull = [1, [null, [undefined, [2]]]];
console.log(withNull.toString());
// Output: "1,,,2"  -- null and undefined become empty strings
```

**Verdict:** Never use this in production. Mention it in interviews only to show awareness, then explain why it is unreliable.

---

### Approach 5: With depth Parameter (Mimics Native flat(depth))

```js
function flattenDepth(arr, depth = 1) {
  // Base case: if depth is 0 or less, return a shallow copy
  if (depth <= 0) return arr.slice();

  return arr.reduce((acc, item) => {
    if (Array.isArray(item)) {
      // Recurse with depth - 1
      return acc.concat(flattenDepth(item, depth - 1));
    } else {
      return acc.concat(item);
    }
  }, []);
}

// ---------- Testing ----------
const nested = [1, [2, [3, [4, [5]]]]];

console.log(flattenDepth(nested, 0));
// Output: [1, [2, [3, [4, [5]]]]]
// Explanation: depth 0 means no flattening at all

console.log(flattenDepth(nested, 1));
// Output: [1, 2, [3, [4, [5]]]]
// Explanation: only 1 level removed

console.log(flattenDepth(nested, 2));
// Output: [1, 2, 3, [4, [5]]]
// Explanation: 2 levels removed

console.log(flattenDepth(nested, Infinity));
// Output: [1, 2, 3, 4, 5]
// Explanation: Infinity means flatten everything
```

**How depth tracking works:**

```
flattenDepth([1, [2, [3]]], 1)

depth = 1

item = 1:     not an array -> concat(1)       => [1]
item = [2, [3]]: IS an array -> flattenDepth([2, [3]], 0)
  depth = 0 -> return [2, [3]].slice() => [2, [3]]   <-- STOP HERE
-> concat([2, [3]]) => [1, 2, [3]]

Final: [1, 2, [3]]    (only 1 level flattened, as expected)
```

---

### Approach 6: Using Generator Functions (Advanced)

```js
function* flattenGen(arr) {
  for (const item of arr) {
    if (Array.isArray(item)) {
      yield* flattenGen(item);  // delegate to recursive generator
    } else {
      yield item;
    }
  }
}

// ---------- Testing ----------
const nested = [1, [2, [3, [4]], 5]];

// Convert generator to array
console.log([...flattenGen(nested)]);
// Output: [1, 2, 3, 4, 5]

// Lazy evaluation - process one item at a time
const gen = flattenGen([1, [2, [3]]]);
console.log(gen.next()); // { value: 1, done: false }
console.log(gen.next()); // { value: 2, done: false }
console.log(gen.next()); // { value: 3, done: false }
console.log(gen.next()); // { value: undefined, done: true }
```

**Why generators are powerful here:** They are lazy. You do not need to build the entire flat array at once. Useful for very large datasets where you want to process elements one by one.

---

## 4. Object Flattening - The Problem

Given a deeply nested object, produce a flat object where nested keys are joined with a dot separator.

```
Input:
{
  a: {
    b: {
      c: 1
    },
    d: 2
  },
  e: 3
}

Output:
{
  "a.b.c": 1,
  "a.d": 2,
  "e": 3
}
```

### Visual

```
BEFORE (nested):                    AFTER (flat):
{                                   {
  a: {                                "a.b.c": 1,
    b: {                              "a.d": 2,
      c: 1    -----> "a.b.c"         "e": 3
    },                              }
    d: 2      -----> "a.d"
  },
  e: 3        -----> "e"
}

Key construction:
  prefix=""  + key="a"  => "a"
  prefix="a" + key="b"  => "a.b"
  prefix="a.b" + key="c" => "a.b.c"  (value is primitive -> STORE)
```

---

## 5. Object Flattening Implementation

### Basic Implementation

```js
function flattenObject(obj, prefix = "", result = {}) {
  for (let key in obj) {
    if (obj.hasOwnProperty(key)) {
      const newKey = prefix ? `${prefix}.${key}` : key;

      if (
        typeof obj[key] === "object" &&
        obj[key] !== null &&
        !Array.isArray(obj[key])
      ) {
        // Value is a nested object (not null, not array) -> recurse deeper
        flattenObject(obj[key], newKey, result);
      } else {
        // Value is a primitive, array, or null -> store as-is
        result[newKey] = obj[key];
      }
    }
  }
  return result;
}

// ---------- Testing ----------
const nested = {
  a: {
    b: {
      c: 1,
    },
    d: 2,
  },
  e: 3,
  f: {
    g: {
      h: {
        i: "deep",
      },
    },
  },
};

console.log(flattenObject(nested));
// Output:
// {
//   "a.b.c": 1,
//   "a.d": 2,
//   "e": 3,
//   "f.g.h.i": "deep"
// }
```

**Step-by-step trace:**

```
flattenObject({ a: { b: { c: 1 }, d: 2 }, e: 3 })

Call 1: prefix = "", obj = { a: {...}, e: 3 }
  key = "a": newKey = "a", obj["a"] is object -> RECURSE
    Call 2: prefix = "a", obj = { b: { c: 1 }, d: 2 }
      key = "b": newKey = "a.b", obj["b"] is object -> RECURSE
        Call 3: prefix = "a.b", obj = { c: 1 }
          key = "c": newKey = "a.b.c", value 1 is primitive -> STORE
          result["a.b.c"] = 1
      key = "d": newKey = "a.d", value 2 is primitive -> STORE
      result["a.d"] = 2
  key = "e": newKey = "e", value 3 is primitive -> STORE
  result["e"] = 3

Final result: { "a.b.c": 1, "a.d": 2, "e": 3 }
```

### Handling Arrays Inside Objects

```js
function flattenObjectWithArrays(obj, prefix = "", result = {}) {
  for (let key in obj) {
    if (!obj.hasOwnProperty(key)) continue;

    const newKey = prefix ? `${prefix}.${key}` : key;
    const value = obj[key];

    if (Array.isArray(value)) {
      // Option 1: Treat arrays as leaf values (keep them as-is)
      result[newKey] = value;

      // Option 2: Flatten arrays too (use index as key)
      // value.forEach((item, index) => {
      //   const arrayKey = `${newKey}[${index}]`;
      //   if (typeof item === "object" && item !== null) {
      //     flattenObjectWithArrays(item, arrayKey, result);
      //   } else {
      //     result[arrayKey] = item;
      //   }
      // });
    } else if (typeof value === "object" && value !== null) {
      flattenObjectWithArrays(value, newKey, result);
    } else {
      result[newKey] = value;
    }
  }
  return result;
}

// ---------- Testing ----------
const data = {
  user: {
    name: "Akshay",
    hobbies: ["coding", "reading"],
    address: {
      city: "Bangalore",
      zip: 560001,
    },
  },
};

// With arrays kept as-is:
console.log(flattenObjectWithArrays(data));
// Output:
// {
//   "user.name": "Akshay",
//   "user.hobbies": ["coding", "reading"],
//   "user.address.city": "Bangalore",
//   "user.address.zip": 560001
// }
```

### Flatten with Array Index Keys (Full Flatten)

```js
function flattenDeep(obj, prefix = "", result = {}) {
  for (let key in obj) {
    if (!obj.hasOwnProperty(key)) continue;

    const newKey = prefix ? `${prefix}.${key}` : key;
    const value = obj[key];

    if (typeof value === "object" && value !== null) {
      // Recurse into BOTH objects and arrays
      flattenDeep(value, newKey, result);
    } else {
      result[newKey] = value;
    }
  }
  return result;
}

// ---------- Testing ----------
const complex = {
  a: [1, 2, { b: 3 }],
  c: { d: [4, 5] },
};

console.log(flattenDeep(complex));
// Output:
// {
//   "a.0": 1,
//   "a.1": 2,
//   "a.2.b": 3,
//   "c.d.0": 4,
//   "c.d.1": 5
// }
// Explanation: Arrays are treated like objects with numeric keys (0, 1, 2, ...)
```

---

## 6. Unflattening (Reverse Operation)

Convert a flat dot-notation object back into a nested object.

```js
function unflattenObject(obj) {
  const result = {};

  for (let key in obj) {
    const keys = key.split(".");  // ["a", "b", "c"]
    let current = result;

    for (let i = 0; i < keys.length; i++) {
      const k = keys[i];

      if (i === keys.length - 1) {
        // Last key -> assign the value
        current[k] = obj[key];
      } else {
        // Intermediate key -> create nested object if it does not exist
        if (!current[k] || typeof current[k] !== "object") {
          // Check if the next key is a number (array index) or string (object key)
          current[k] = isNaN(keys[i + 1]) ? {} : [];
        }
        current = current[k];
      }
    }
  }

  return result;
}

// ---------- Testing ----------
const flat = {
  "a.b.c": 1,
  "a.d": 2,
  "e": 3,
};

console.log(unflattenObject(flat));
// Output:
// {
//   a: {
//     b: { c: 1 },
//     d: 2
//   },
//   e: 3
// }

// Round-trip test: flatten then unflatten
const original = { x: { y: { z: 42 } }, w: 10 };
const flattened = flattenObject(original);
const restored = unflattenObject(flattened);
console.log(JSON.stringify(original) === JSON.stringify(restored));
// Output: true
```

**Trace through unflattenObject:**

```
unflattenObject({ "a.b.c": 1, "a.d": 2, "e": 3 })

Processing "a.b.c": 1
  keys = ["a", "b", "c"]
  i=0: k="a", not last -> result["a"] = {}       current = result["a"]
  i=1: k="b", not last -> result["a"]["b"] = {}  current = result["a"]["b"]
  i=2: k="c", last     -> result["a"]["b"]["c"] = 1

Processing "a.d": 2
  keys = ["a", "d"]
  i=0: k="a", not last -> result["a"] already exists, current = result["a"]
  i=1: k="d", last     -> result["a"]["d"] = 2

Processing "e": 3
  keys = ["e"]
  i=0: k="e", last     -> result["e"] = 3

Final: { a: { b: { c: 1 }, d: 2 }, e: 3 }
```

---

## 7. Edge Cases & Gotchas

### Array Flattening Edge Cases

```js
// 1. Empty arrays
console.log(flatten([]));           // []
console.log(flatten([[], [[]]]));   // []

// 2. Mixed types
console.log(flatten([1, "hello", [true, [null, [undefined]]]]));
// [1, "hello", true, null, undefined]

// 3. Already flat
console.log(flatten([1, 2, 3]));    // [1, 2, 3]

// 4. Single deeply nested element
console.log(flatten([[[[[[42]]]]]]));  // [42]

// 5. Objects inside arrays (should NOT be flattened further)
console.log(flatten([1, [{ a: 2 }], [[3]]]));
// [1, { a: 2 }, 3]
// The object { a: 2 } is a leaf value, not an array

// 6. Sparse arrays with flat()
console.log([1, , , 4].flat());     // [1, 4] -- holes removed!

// 7. toString() hack fails with non-numeric values
console.log([1, [null, [undefined]]].toString());
// "1,,"  -- information lost!
```

### Object Flattening Edge Cases

```js
// 1. null values (should be treated as leaf, not recursed into)
console.log(flattenObject({ a: null }));
// { "a": null }
// NOT an error! typeof null === "object" is a JS bug, so we check !== null

// 2. Empty nested objects
console.log(flattenObject({ a: { b: {} } }));
// {}
// The empty object has no keys, so nothing is added to result.
// This might be unexpected! You may want to handle this:
function flattenObjectPreserveEmpty(obj, prefix = "", result = {}) {
  const keys = Object.keys(obj);
  if (keys.length === 0 && prefix) {
    result[prefix] = {};  // preserve empty objects
    return result;
  }
  for (let key of keys) {
    const newKey = prefix ? `${prefix}.${key}` : key;
    if (typeof obj[key] === "object" && obj[key] !== null && !Array.isArray(obj[key])) {
      flattenObjectPreserveEmpty(obj[key], newKey, result);
    } else {
      result[newKey] = obj[key];
    }
  }
  return result;
}

// 3. Arrays inside objects
console.log(flattenObject({ a: [1, 2, 3] }));
// { "a": [1, 2, 3] }
// Arrays are kept as leaf values (not recursed)

// 4. Keys with dots already in them
const tricky = { "a.b": { c: 1 } };
console.log(flattenObject(tricky));
// { "a.b.c": 1 }
// AMBIGUOUS! Is "a.b" a key path or a literal key?
// You may need a different separator (e.g., "/") for such cases

// 5. Prototype pollution concern
const obj = Object.create({ inherited: true });
obj.own = "value";
// Make sure to use hasOwnProperty check to skip inherited properties
```

### Circular Reference Handling

```js
// This will cause infinite recursion with basic implementations!
const circular = { a: 1 };
circular.self = circular;

// flattenObject(circular);  // INFINITE LOOP! Stack overflow!

// Fix: Use a Set to track visited objects
function flattenObjectSafe(obj, prefix = "", result = {}, seen = new WeakSet()) {
  if (seen.has(obj)) return result;  // Already visited -> skip
  seen.add(obj);

  for (let key in obj) {
    if (!obj.hasOwnProperty(key)) continue;
    const newKey = prefix ? `${prefix}.${key}` : key;
    const value = obj[key];

    if (typeof value === "object" && value !== null && !Array.isArray(value)) {
      flattenObjectSafe(value, newKey, result, seen);
    } else {
      result[newKey] = value;
    }
  }
  return result;
}

const safe = { a: 1 };
safe.self = safe;
console.log(flattenObjectSafe(safe));
// Output: { "a": 1 }
// The circular reference is simply skipped
```

---

## 8. Performance Considerations

### Array Flattening Performance

```
+------------------+----------------+------------------+------------------------+
| Method           | Time           | Space            | Notes                  |
+------------------+----------------+------------------+------------------------+
| arr.flat(Inf)    | O(n)           | O(n)             | Optimized by engine    |
| Recursive concat | O(n * d)       | O(n) + O(d) call | concat creates copies  |
| Reduce + concat  | O(n * d)       | O(n) + O(d) call | Same as above          |
| Stack iterative  | O(n)           | O(n)             | No recursion overhead  |
| Generator        | O(n) lazy      | O(d) generator   | Best for streaming     |
| toString         | O(n)           | O(n)             | Only for primitives    |
+------------------+----------------+------------------+------------------------+

n = total elements across all nesting levels
d = maximum depth of nesting
```

### Deep Nesting and Stack Overflow

```js
// Create a VERY deeply nested array
let deepArray = [1];
for (let i = 0; i < 100000; i++) {
  deepArray = [deepArray];
}

// Recursive approaches will CRASH:
// flatten(deepArray);  // RangeError: Maximum call stack size exceeded

// Stack-based (iterative) approach handles this:
// flattenIterative(deepArray);  // Works fine, no recursion limit

// Native flat() handles it too:
// deepArray.flat(Infinity);  // Engine-optimized, usually works
```

**Rule of thumb:** For production code with unknown nesting depth, prefer the iterative stack approach or native `flat(Infinity)`.

### Object Flattening Performance

- Each property is visited exactly once: **O(n)** where n = total number of leaf properties
- The dot-key string construction is O(d) per property where d = depth
- Overall: **O(n * d)** in the worst case

---

## 9. Interview Questions with Model Answers

### Q1: "Flatten a nested array without using .flat()"

**Model Answer:**

> I would use a recursive approach with `reduce` and `concat`. For each element, I check if it is an array using `Array.isArray()`. If it is, I recursively flatten it and concatenate the result. If it is a primitive, I just concatenate it directly.

```js
function flatten(arr) {
  return arr.reduce((acc, item) => {
    return acc.concat(Array.isArray(item) ? flatten(item) : item);
  }, []);
}
```

> If the interviewer asks about supporting a depth parameter, I would add a depth counter that decrements on each recursive call, and return a shallow copy when depth reaches 0.

> If they are concerned about stack overflow for very deep nesting, I would switch to an iterative approach using an explicit stack data structure instead of recursion.

---

### Q2: "Flatten a nested object to dot-notation keys"

**Model Answer:**

> I would write a recursive function that builds up a prefix string as it descends into nested objects. When it encounters a non-object value (or null, or an array), it stores the value with the accumulated dot-separated key.

```js
function flattenObject(obj, prefix = "", result = {}) {
  for (let key in obj) {
    if (obj.hasOwnProperty(key)) {
      const newKey = prefix ? `${prefix}.${key}` : key;
      if (typeof obj[key] === "object" && obj[key] !== null && !Array.isArray(obj[key])) {
        flattenObject(obj[key], newKey, result);
      } else {
        result[newKey] = obj[key];
      }
    }
  }
  return result;
}
```

> I would be careful about three things: (1) `typeof null === "object"` in JavaScript, so I explicitly check for null. (2) I use `hasOwnProperty` to avoid inherited properties. (3) I treat arrays as leaf values unless the interviewer specifically wants them flattened too.

---

### Q3: "What is the time complexity of array flattening?"

**Model Answer:**

> The time complexity is O(n) where n is the total number of elements across all nesting levels -- every element is visited exactly once. However, if using `concat` in the recursive approach, each concat creates a new array, leading to O(n * d) in the worst case where d is the depth. The space complexity is O(n) for the result array plus O(d) for the recursion call stack. Using an iterative stack approach avoids recursion overhead and is true O(n) time and O(n) space.

---

### Q4: "How would you handle circular references when flattening an object?"

**Model Answer:**

> I would use a `WeakSet` (or `WeakMap`) to track objects that have already been visited. Before recursing into a nested object, I check if it is already in the set. If it is, I skip it to avoid infinite recursion. I prefer WeakSet over a regular Set because WeakSet allows garbage collection of objects when they are no longer referenced elsewhere.

```js
function flattenSafe(obj, prefix = "", result = {}, seen = new WeakSet()) {
  if (seen.has(obj)) return result;
  seen.add(obj);
  // ... rest of flattening logic
}
```

---

### Q5: "Can you implement unflatten -- convert `{ 'a.b.c': 1 }` back to `{ a: { b: { c: 1 } } }`?"

**Model Answer:**

> Yes. I would iterate over each key, split it by the dot separator, then walk through the result object creating nested objects as needed. For each key segment except the last, I create an empty object (or array if the next key is a number). For the last segment, I assign the value.

```js
function unflatten(obj) {
  const result = {};
  for (let key in obj) {
    const keys = key.split(".");
    let current = result;
    for (let i = 0; i < keys.length; i++) {
      if (i === keys.length - 1) {
        current[keys[i]] = obj[key];
      } else {
        current[keys[i]] = current[keys[i]] || {};
        current = current[keys[i]];
      }
    }
  }
  return result;
}
```

---

## 10. Key Takeaways

- **`Array.prototype.flat(depth)`** is the built-in solution (ES2019). Use `flat(Infinity)` to flatten all levels. Always know this exists, but be ready to implement it from scratch.

- **Recursion + concat** is the classic interview answer for array flattening. Be comfortable writing it from memory in under 2 minutes.

- **The reduce approach** is functionally elegant and preferred if you want to show familiarity with functional programming patterns.

- **The iterative stack approach** avoids recursion limits and is the safest for unknown/extreme nesting depths. Mention this to impress interviewers.

- **The `toString()` hack** only works for arrays of numbers. Never use it in production, but mentioning it shows breadth of knowledge.

- **Object flattening** uses a prefix-building recursive strategy. The key gotchas are: `typeof null === "object"` (always check for null), use `hasOwnProperty` to skip inherited properties, and decide upfront how to handle arrays.

- **Unflattening** is the reverse: split the dot-notation key, walk the path, and build nested objects. This is a less common but impressive interview topic.

- **Circular references** can cause infinite recursion. Use `WeakSet` to track visited objects and skip them.

- **Performance:** For arrays, native `flat()` is fastest. For custom solutions, iterative beats recursive for very deep nesting. For objects, every property is visited once (O(n)), but string concatenation for keys adds O(d) per property.

- **Always ask the interviewer** how to handle edge cases: What about null? Empty objects? Arrays inside objects? Circular references? This shows thoroughness and real-world thinking.
