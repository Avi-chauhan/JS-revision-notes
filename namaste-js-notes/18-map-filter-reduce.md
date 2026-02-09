# Episode 18: map, filter & reduce

## Concept Summary

`map`, `filter`, and `reduce` are the three most important higher-order functions on `Array.prototype`. They are the workhorses of functional programming in JavaScript:

| Method   | Purpose                              | Returns                    | Mutates Original? |
|----------|--------------------------------------|----------------------------|--------------------|
| `map`    | Transform each element               | New array (same length)    | No                 |
| `filter` | Select elements passing a test       | New array (same or fewer)  | No                 |
| `reduce` | Accumulate array into a single value | Any type (number, string, object, array) | No |

All three take a callback function, iterate over the array, and return a new value -- they **never mutate** the original array. They can also be **chained** together to build powerful data transformation pipelines.

---

## Core Concepts

### How They Work (Visual Overview)

```
  Original Array: [5, 1, 3, 2, 6]

  ============ MAP ============
  Transform each element (1-to-1 mapping)

  [5, 1, 3, 2, 6]
   |  |  |  |  |       callback: x => x * 2
   v  v  v  v  v
  [10, 2, 6, 4, 12]    always same length as input

  ============ FILTER ============
  Keep elements that pass the test

  [5, 1, 3, 2, 6]
   Y  Y  Y  N  N       callback: x => x % 2 !== 0 (is odd?)
   |  |  |              Y = keep, N = discard
   v  v  v
  [5, 1, 3]            length <= input length

  ============ REDUCE ============
  Reduce all elements to a single value

  [5, 1, 3, 2, 6]      callback: (acc, curr) => acc + curr
                        initialValue: 0
  Step 1: acc=0,  curr=5  -> 0+5  = 5
  Step 2: acc=5,  curr=1  -> 5+1  = 6
  Step 3: acc=6,  curr=3  -> 6+3  = 9
  Step 4: acc=9,  curr=2  -> 9+2  = 11
  Step 5: acc=11, curr=6  -> 11+6 = 17

  Result: 17             single value (any type)
```

### Callback Signatures

```
  map callback:    function(element, index, array) { return transformedElement; }
  filter callback: function(element, index, array) { return trueOrFalse; }
  reduce callback: function(accumulator, currentValue, index, array) { return newAccumulator; }
                   |___________|
                   extra param!

  +----------------------------------------------------------+
  |  PARAMETER    |  map     |  filter  |  reduce            |
  |---------------|----------|----------|--------------------|
  |  1st param    | element  | element  | accumulator        |
  |  2nd param    | index    | index    | currentValue       |
  |  3rd param    | array    | array    | index              |
  |  4th param    | --       | --       | array              |
  |  2nd arg      | thisArg  | thisArg  | initialValue       |
  +----------------------------------------------------------+
```

### Chaining Flow

```
  [5, 1, 3, 2, 6]
        |
        | .filter(x => x % 2 !== 0)
        v
     [5, 1, 3]
        |
        | .map(x => x * 2)
        v
    [10, 2, 6]
        |
        | .reduce((acc, curr) => acc + curr, 0)
        v
       18
```

---

## Code Examples

### Example 1: Basic `map` Usage

```js
const arr = [5, 1, 3, 2, 6];

// Double every element
const doubled = arr.map(function (x) {
  return x * 2;
});
console.log(doubled); // [10, 2, 6, 4, 12]

// Arrow function version (concise)
const tripled = arr.map((x) => x * 3);
console.log(tripled); // [15, 3, 9, 6, 18]

// Convert to strings
const strings = arr.map((x) => x.toString());
console.log(strings); // ["5", "1", "3", "2", "6"]

// Original array is UNCHANGED
console.log(arr); // [5, 1, 3, 2, 6]
```

### Example 2: `map` with Index and Array Parameters

```js
const arr = [5, 1, 3, 2, 6];

// Using index
const withIndex = arr.map((element, index) => {
  return `${index}: ${element}`;
});
console.log(withIndex);
// ["0: 5", "1: 1", "2: 3", "3: 2", "4: 6"]

// Using all three parameters
const info = arr.map((element, index, array) => {
  return {
    value: element,
    position: index,
    isLast: index === array.length - 1,
  };
});
console.log(info);
// [
//   { value: 5, position: 0, isLast: false },
//   { value: 1, position: 1, isLast: false },
//   ...
//   { value: 6, position: 4, isLast: true }
// ]
```

### Example 3: `map` vs `forEach` -- Key Difference

```js
const arr = [1, 2, 3];

// map RETURNS a new array
const mapResult = arr.map((x) => x * 2);
console.log(mapResult); // [2, 4, 6]

// forEach returns UNDEFINED
const forEachResult = arr.forEach((x) => x * 2);
console.log(forEachResult); // undefined

// forEach is used for SIDE EFFECTS (logging, DOM manipulation, etc.)
arr.forEach((x) => console.log(x)); // 1, 2, 3

// map is used for TRANSFORMATIONS (creating a new array from the old one)
// If you don't need the returned array, use forEach.
// If you need a new array, use map.
```

### Example 4: Basic `filter` Usage

```js
const arr = [5, 1, 3, 2, 6];

// Keep only odd numbers
const odd = arr.filter((x) => x % 2 !== 0);
console.log(odd); // [5, 1, 3]

// Keep only even numbers
const even = arr.filter((x) => x % 2 === 0);
console.log(even); // [2, 6]

// Keep numbers greater than 3
const greaterThan3 = arr.filter((x) => x > 3);
console.log(greaterThan3); // [5, 6]

// Original array is UNCHANGED
console.log(arr); // [5, 1, 3, 2, 6]
```

### Example 5: `filter` with Objects

```js
const users = [
  { firstName: "Akshay", lastName: "Saini", age: 26 },
  { firstName: "Donald", lastName: "Trump", age: 75 },
  { firstName: "Elon", lastName: "Musk", age: 50 },
  { firstName: "Deepika", lastName: "Padukone", age: 26 },
];

// Users whose age is less than 30
const youngUsers = users.filter((user) => user.age < 30);
console.log(youngUsers);
// [
//   { firstName: "Akshay", lastName: "Saini", age: 26 },
//   { firstName: "Deepika", lastName: "Padukone", age: 26 }
// ]

// Filter returns elements where callback returns TRUTHY
// Any truthy value works, not just `true`
const nonEmpty = ["hello", "", "world", "", "!"].filter((s) => s);
console.log(nonEmpty); // ["hello", "world", "!"]
// Empty string is falsy, so it is filtered out
```

### Example 6: Basic `reduce` Usage

```js
const arr = [5, 1, 3, 2, 6];

// Sum all elements
const sum = arr.reduce(function (accumulator, current) {
  return accumulator + current;
}, 0);
// Step-by-step:
// acc=0, curr=5 -> 5
// acc=5, curr=1 -> 6
// acc=6, curr=3 -> 9
// acc=9, curr=2 -> 11
// acc=11, curr=6 -> 17
console.log(sum); // 17

// Arrow function version
const sum2 = arr.reduce((acc, curr) => acc + curr, 0);
console.log(sum2); // 17

// Find maximum value
const max = arr.reduce((acc, curr) => {
  return curr > acc ? curr : acc;
}, -Infinity);
console.log(max); // 6

// Or simpler:
const max2 = arr.reduce((a, b) => Math.max(a, b));
console.log(max2); // 6
```

### Example 7: `reduce` Without Initial Value

```js
const arr = [5, 1, 3, 2, 6];

// When no initialValue is provided:
// - First element becomes the initial accumulator
// - Iteration starts from the SECOND element
const sum = arr.reduce((acc, curr) => acc + curr);
// Step-by-step:
// acc=5 (first element), curr=1 -> 6
// acc=6, curr=3 -> 9
// acc=9, curr=2 -> 11
// acc=11, curr=6 -> 17
console.log(sum); // 17

// DANGER: If array is empty and no initialValue, TypeError is thrown!
try {
  [].reduce((acc, curr) => acc + curr);
} catch (e) {
  console.log(e.message);
  // "Reduce of empty array with no initial value"
}

// With initialValue, empty array returns the initialValue
const result = [].reduce((acc, curr) => acc + curr, 0);
console.log(result); // 0

// BEST PRACTICE: Always provide an initialValue to avoid errors
```

### Example 8: `reduce` to Count Occurrences

```js
const names = ["Akshay", "Donald", "Elon", "Akshay", "Donald", "Akshay"];

// Count how many times each name appears
const nameCount = names.reduce((acc, name) => {
  // If name already exists in accumulator, increment
  // Otherwise, set it to 1
  acc[name] = (acc[name] || 0) + 1;
  return acc;
}, {}); // initialValue is an empty object {}

console.log(nameCount);
// { Akshay: 3, Donald: 2, Elon: 1 }

// reduce is incredibly versatile -- the accumulator can be ANY type:
// number (sum), string (concatenation), array (transformation),
// object (grouping/counting), boolean, Map, Set, etc.
```

### Example 9: `reduce` to Group Objects by Property

```js
const users = [
  { firstName: "Akshay", lastName: "Saini", age: 26 },
  { firstName: "Donald", lastName: "Trump", age: 75 },
  { firstName: "Elon", lastName: "Musk", age: 50 },
  { firstName: "Deepika", lastName: "Padukone", age: 26 },
];

// Group users by age: { age: [list of firstNames] }
const groupedByAge = users.reduce((acc, user) => {
  if (!acc[user.age]) {
    acc[user.age] = [];
  }
  acc[user.age].push(user.firstName);
  return acc;
}, {});

console.log(groupedByAge);
// {
//   26: ["Akshay", "Deepika"],
//   75: ["Donald"],
//   50: ["Elon"]
// }
```

### Example 10: `reduce` to Flatten Nested Arrays

```js
const nested = [[1, 2], [3, 4], [5, 6]];

const flat = nested.reduce((acc, curr) => acc.concat(curr), []);
console.log(flat); // [1, 2, 3, 4, 5, 6]

// Or with spread operator:
const flat2 = nested.reduce((acc, curr) => [...acc, ...curr], []);
console.log(flat2); // [1, 2, 3, 4, 5, 6]

// Deeply nested flattening (recursive reduce):
const deepNested = [[1, [2]], [3, [4, [5]]], [6]];

function deepFlatten(arr) {
  return arr.reduce((acc, curr) => {
    return acc.concat(Array.isArray(curr) ? deepFlatten(curr) : curr);
  }, []);
}

console.log(deepFlatten(deepNested)); // [1, 2, 3, 4, 5, 6]

// Note: Modern JS has Array.prototype.flat() and flat(Infinity) for this.
```

### Example 11: Chaining `map`, `filter`, and `reduce`

```js
const users = [
  { firstName: "Akshay", lastName: "Saini", age: 26 },
  { firstName: "Donald", lastName: "Trump", age: 75 },
  { firstName: "Elon", lastName: "Musk", age: 50 },
  { firstName: "Deepika", lastName: "Padukone", age: 26 },
];

// Task: Get the full names of users whose age is less than 30
const youngFullNames = users
  .filter((user) => user.age < 30)                    // keep young users
  .map((user) => user.firstName + " " + user.lastName); // get full names

console.log(youngFullNames);
// ["Akshay Saini", "Deepika Padukone"]

// Task: Sum the ages of users older than 30
const totalOlderAge = users
  .filter((user) => user.age > 30)
  .map((user) => user.age)
  .reduce((sum, age) => sum + age, 0);

console.log(totalOlderAge); // 75 + 50 = 125

// Can also do it with just reduce (more efficient, single pass):
const totalOlderAge2 = users.reduce((sum, user) => {
  if (user.age > 30) {
    return sum + user.age;
  }
  return sum;
}, 0);

console.log(totalOlderAge2); // 125
```

### Example 12: Implementing `reduce` with Just `reduce` (replacing map and filter)

```js
const arr = [5, 1, 3, 2, 6];

// map using reduce
const doubled = arr.reduce((acc, curr) => {
  acc.push(curr * 2);
  return acc;
}, []);
console.log(doubled); // [10, 2, 6, 4, 12]

// filter using reduce
const odds = arr.reduce((acc, curr) => {
  if (curr % 2 !== 0) {
    acc.push(curr);
  }
  return acc;
}, []);
console.log(odds); // [5, 1, 3]

// This shows that reduce is the MOST POWERFUL of the three.
// Both map and filter can be implemented using reduce,
// but reduce cannot be fully implemented using only map or filter.
```

---

## Polyfills (Custom Implementations)

Polyfills are custom implementations of built-in functions. **Very commonly asked in interviews.**

### Polyfill for `Array.prototype.map`

```js
Array.prototype.myMap = function (callback, thisArg) {
  // `this` refers to the array on which myMap is called
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }

  const result = [];
  for (let i = 0; i < this.length; i++) {
    // Skip holes in sparse arrays (like native map does)
    if (i in this) {
      result[i] = callback.call(thisArg, this[i], i, this);
    }
  }
  return result;
};

// Test
const arr = [1, 2, 3, 4, 5];
const doubled = arr.myMap((x) => x * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

const withIndex = arr.myMap((val, idx) => `${idx}:${val}`);
console.log(withIndex); // ["0:1", "1:2", "2:3", "3:4", "4:5"]
```

### Polyfill for `Array.prototype.filter`

```js
Array.prototype.myFilter = function (callback, thisArg) {
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }

  const result = [];
  for (let i = 0; i < this.length; i++) {
    if (i in this) {
      // callback must return a truthy value to include the element
      if (callback.call(thisArg, this[i], i, this)) {
        result.push(this[i]);
      }
    }
  }
  return result;
};

// Test
const arr = [5, 1, 3, 2, 6];
const odd = arr.myFilter((x) => x % 2 !== 0);
console.log(odd); // [5, 1, 3]

const greaterThan3 = arr.myFilter((x) => x > 3);
console.log(greaterThan3); // [5, 6]
```

### Polyfill for `Array.prototype.reduce`

```js
Array.prototype.myReduce = function (callback, initialValue) {
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }

  let accumulator;
  let startIndex;

  if (initialValue !== undefined) {
    accumulator = initialValue;
    startIndex = 0;
  } else {
    // No initialValue: use first element as accumulator
    if (this.length === 0) {
      throw new TypeError("Reduce of empty array with no initial value");
    }
    accumulator = this[0];
    startIndex = 1;
  }

  for (let i = startIndex; i < this.length; i++) {
    if (i in this) {
      accumulator = callback(accumulator, this[i], i, this);
    }
  }

  return accumulator;
};

// Test
const arr = [5, 1, 3, 2, 6];

const sum = arr.myReduce((acc, curr) => acc + curr, 0);
console.log(sum); // 17

const product = arr.myReduce((acc, curr) => acc * curr, 1);
console.log(product); // 180

// Without initial value
const sum2 = arr.myReduce((acc, curr) => acc + curr);
console.log(sum2); // 17

// Empty array with no initial value
try {
  [].myReduce((acc, curr) => acc + curr);
} catch (e) {
  console.log(e.message); // "Reduce of empty array with no initial value"
}
```

---

## Edge Cases & Gotchas

### Gotcha 1: `map` with `parseInt` -- A Classic Trap

```js
const arr = ["1", "2", "3"];

// You might expect [1, 2, 3]
const result = arr.map(parseInt);
console.log(result); // [1, NaN, NaN]

// WHY? Because map passes (element, index, array) to the callback.
// parseInt receives (string, radix)
// So it's called as:
//   parseInt("1", 0) -> 1   (radix 0 is treated as radix 10)
//   parseInt("2", 1) -> NaN (radix 1 is invalid)
//   parseInt("3", 2) -> NaN (3 is not a valid digit in base 2)

// FIX: wrap parseInt to only pass the element
const correct = arr.map((x) => parseInt(x));
console.log(correct); // [1, 2, 3]

// Or use Number:
const correct2 = arr.map(Number);
console.log(correct2); // [1, 2, 3]
```

### Gotcha 2: `filter` with Falsy Values

```js
// filter keeps elements where callback returns truthy
const mixed = [0, 1, "", "hello", null, undefined, false, true, NaN, 42];

// Remove all falsy values using Boolean as callback
const truthy = mixed.filter(Boolean);
console.log(truthy); // [1, "hello", true, 42]

// This works because Boolean(value) coerces value to true/false
// Falsy values: 0, "", null, undefined, false, NaN
// Everything else is truthy

// WATCH OUT: 0 and "" are falsy! If you want to keep zeros:
const keepZeros = mixed.filter((x) => x !== null && x !== undefined);
console.log(keepZeros); // [0, 1, "", "hello", false, true, NaN, 42]
```

### Gotcha 3: `reduce` Accumulator Type Mismatch

```js
const items = [
  { name: "Apple", price: 1.5 },
  { name: "Banana", price: 0.75 },
  { name: "Cherry", price: 2.0 },
];

// WRONG: no initialValue -- accumulator starts as the first OBJECT
const total = items.reduce((acc, item) => acc + item.price);
console.log(total);
// "[object Object]0.752"
// Because: first acc = {name:"Apple",price:1.5}, then acc + 0.75
// which does string concatenation on the object!

// CORRECT: provide initialValue of 0
const totalCorrect = items.reduce((acc, item) => acc + item.price, 0);
console.log(totalCorrect); // 4.25
```

### Gotcha 4: Sparse Arrays

```js
// Sparse arrays have "holes" -- indices with no value
const sparse = [1, , 3, , 5]; // length is 5, but indices 1 and 3 are empty

// map preserves holes
const mapped = sparse.map((x) => x * 2);
console.log(mapped);        // [2, empty, 6, empty, 10]
console.log(mapped.length); // 5

// filter removes holes
const filtered = sparse.filter((x) => true); // keep everything
console.log(filtered);        // [1, 3, 5] -- holes are gone!
console.log(filtered.length); // 3

// reduce skips holes
const sum = sparse.reduce((acc, curr) => acc + curr, 0);
console.log(sum); // 9 (1 + 3 + 5, holes skipped)
```

### Gotcha 5: map Returns Same Length but Can Contain `undefined`

```js
const arr = [1, 2, 3];

// If you forget to return in a non-arrow function, you get undefined
const result = arr.map(function (x) {
  x * 2; // missing `return`!
});
console.log(result); // [undefined, undefined, undefined]

// Arrow functions with concise body auto-return
const result2 = arr.map((x) => x * 2); // implicit return
console.log(result2); // [2, 4, 6]

// Arrow functions with curly braces need explicit return
const result3 = arr.map((x) => {
  return x * 2; // explicit return needed!
});
console.log(result3); // [2, 4, 6]

// Watch out for accidentally returning an object literal:
const result4 = arr.map((x) => { value: x }); // WRONG
console.log(result4); // [undefined, undefined, undefined]
// JS interprets { value: x } as a code block with a label!

// FIX: wrap object literal in parentheses
const result5 = arr.map((x) => ({ value: x })); // CORRECT
console.log(result5); // [{value:1}, {value:2}, {value:3}]
```

### Gotcha 6: Chaining Order Matters

```js
const arr = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Filter first, then map (more efficient -- fewer elements to map)
const result1 = arr
  .filter((x) => x > 5)   // [6, 7, 8, 9, 10] -- 5 elements
  .map((x) => x * 2);     // [12, 14, 16, 18, 20]

// Map first, then filter (less efficient -- maps all 10 elements)
const result2 = arr
  .map((x) => x * 2)      // [2,4,6,8,10,12,14,16,18,20] -- 10 elements
  .filter((x) => x > 10); // [12, 14, 16, 18, 20]

// Both produce the same result, but filtering first is more efficient
// because map processes fewer elements.

console.log(result1); // [12, 14, 16, 18, 20]
console.log(result2); // [12, 14, 16, 18, 20]
```

---

## Interview Questions & Model Answers

### Q1: Implement a polyfill for `Array.prototype.map`.

**Model Answer:**

```js
Array.prototype.myMap = function (callback, thisArg) {
  if (typeof callback !== "function") {
    throw new TypeError(callback + " is not a function");
  }
  const result = [];
  for (let i = 0; i < this.length; i++) {
    if (i in this) { // handle sparse arrays
      result[i] = callback.call(thisArg, this[i], i, this);
    }
  }
  return result;
};
```

Key points:
- `this` refers to the array the method is called on
- We use `callback.call(thisArg, ...)` to support the optional `thisArg`
- We check `i in this` to properly handle sparse arrays (skip holes)
- The callback receives `(element, index, array)` just like native `map`
- We always return a new array of the same length

---

### Q2: What is the difference between `map` and `forEach`?

**Model Answer:**

| Feature        | `map`                          | `forEach`                  |
|----------------|--------------------------------|----------------------------|
| Return value   | **New array** of same length   | **`undefined`**            |
| Chainable?     | Yes (returns array)            | No (returns undefined)     |
| Purpose        | Transform elements             | Execute side effects       |
| Mutates?       | No (creates new array)         | No (but callback can)      |

```js
const arr = [1, 2, 3];

// map: use when you need a new array
const doubled = arr.map(x => x * 2); // [2, 4, 6]

// forEach: use for side effects (logging, DOM updates, etc.)
arr.forEach(x => console.log(x)); // 1, 2, 3 (returns undefined)
```

Rule of thumb: If you need the result as a new array, use `map`. If you just want to "do something" with each element (log, save to DB, update DOM), use `forEach`.

---

### Q3: How can you implement `map` and `filter` using only `reduce`?

**Model Answer:**

```js
// map via reduce
function myMap(arr, callback) {
  return arr.reduce((acc, curr, index, array) => {
    acc.push(callback(curr, index, array));
    return acc;
  }, []);
}

// filter via reduce
function myFilter(arr, callback) {
  return arr.reduce((acc, curr, index, array) => {
    if (callback(curr, index, array)) {
      acc.push(curr);
    }
    return acc;
  }, []);
}

console.log(myMap([1, 2, 3], x => x * 2));     // [2, 4, 6]
console.log(myFilter([1, 2, 3], x => x > 1));  // [2, 3]
```

This demonstrates that `reduce` is the most general of the three. It can produce any output type (number, string, object, array), while `map` always produces an array of the same length, and `filter` always produces a subset array.

---

### Q4: Given an array of users, find the count of users with age less than 30 using `reduce`.

**Model Answer:**

```js
const users = [
  { firstName: "Akshay", lastName: "Saini", age: 26 },
  { firstName: "Donald", lastName: "Trump", age: 75 },
  { firstName: "Elon", lastName: "Musk", age: 50 },
  { firstName: "Deepika", lastName: "Padukone", age: 26 },
];

// Using reduce
const count = users.reduce((acc, user) => {
  if (user.age < 30) {
    acc++;
  }
  return acc;
}, 0);

console.log(count); // 2

// Alternative: filter + length
const count2 = users.filter(user => user.age < 30).length;
console.log(count2); // 2

// The reduce approach is slightly more efficient (single pass,
// no intermediate array), while the filter approach is more readable.
```

---

### Q5: What happens if you call `reduce` on an empty array? What if there is no initial value?

**Model Answer:**

```js
// Case 1: Empty array WITH initialValue -- returns initialValue
const result1 = [].reduce((acc, curr) => acc + curr, 42);
console.log(result1); // 42

// Case 2: Empty array WITHOUT initialValue -- throws TypeError
try {
  [].reduce((acc, curr) => acc + curr);
} catch (e) {
  console.log(e); // TypeError: Reduce of empty array with no initial value
}

// Case 3: Single-element array WITHOUT initialValue -- returns that element
const result3 = [10].reduce((acc, curr) => acc + curr);
console.log(result3); // 10 (callback is never called!)

// Case 4: Single-element array WITH initialValue
const result4 = [10].reduce((acc, curr) => acc + curr, 5);
console.log(result4); // 15 (callback called once: acc=5, curr=10)
```

**Best practice**: Always provide an `initialValue` to avoid TypeError on empty arrays and to make the code's intent clearer. The only exception is when you are certain the array is non-empty and the first element is a valid starting accumulator.

---

## Key Takeaways

- **`map`** transforms each element and returns a new array of the **same length**. It never mutates the original array. Use it when you want to convert/transform data.
- **`filter`** returns a new array containing only elements that pass the callback's test (return truthy). The resulting array length is **less than or equal to** the original.
- **`reduce`** is the most powerful and flexible -- it reduces an array to a **single value** of any type (number, string, object, array, boolean, etc.).
- All three return a **new value** and do **not mutate** the original array.
- They can be **chained** together: `arr.filter(...).map(...).reduce(...)`.
- **`reduce` can replace `map` and `filter`**, but not vice versa. `reduce` is the most general accumulator pattern.
- Always provide an **`initialValue`** for `reduce` to avoid `TypeError` on empty arrays and to prevent type-mismatch bugs.
- Writing **polyfills** for map, filter, and reduce is a very common interview question. The key details are: using `this`, checking `i in this` for sparse arrays, supporting `thisArg`, and throwing appropriate errors.
- Watch out for the **`map(parseInt)` trap** -- `map` passes `(element, index, array)` to the callback, which can cause unexpected behavior with functions that accept multiple parameters.
- **Chaining order can affect performance**: filter before map when possible to reduce the number of elements processed.
- `forEach` is NOT interchangeable with `map` -- `forEach` returns `undefined` and cannot be chained.
