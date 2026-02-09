# 15. Deep Clone vs Shallow Clone in JavaScript

## Concept Summary

**Cloning** means creating a copy of an object or array so that modifying the copy does not affect the original. JavaScript has two fundamentally different depths of cloning:

- **Shallow Clone:** Copies only the **first level** of properties. Nested objects/arrays inside the clone still **share the same reference** as the original -- mutating them in the clone **mutates the original too**.
- **Deep Clone:** Copies **every level** recursively. The original and clone are **completely independent** -- no shared references exist at any depth.

Understanding the difference is critical for avoiding some of the most subtle bugs in JavaScript, and it is an extremely common interview topic.

---

## Table of Contents

1. [Shallow Clone - How It Works](#1-shallow-clone---how-it-works)
2. [Shallow Clone Methods](#2-shallow-clone-methods)
3. [The Shallow Clone Problem (Shared References)](#3-the-shallow-clone-problem-shared-references)
4. [Deep Clone - How It Works](#4-deep-clone---how-it-works)
5. [Deep Clone Methods](#5-deep-clone-methods)
6. [Comparison Table of All Methods](#6-comparison-table-of-all-methods)
7. [Circular Reference Handling](#7-circular-reference-handling)
8. [When to Use Which Method](#8-when-to-use-which-method)
9. [Edge Cases & Gotchas](#9-edge-cases--gotchas)
10. [Performance Considerations](#10-performance-considerations)
11. [Interview Questions with Model Answers](#11-interview-questions-with-model-answers)
12. [Key Takeaways](#12-key-takeaways)

---

## 1. Shallow Clone - How It Works

A shallow clone creates a **new object** and copies all the **top-level** properties from the original into it. However, if any of those properties hold a **reference** to another object (arrays, objects, functions), the clone gets the **same reference** -- not a new copy of that nested object.

### ASCII Diagram: Shallow Clone Memory Model

```
BEFORE cloning:

original -----> +---------------------------+
                | name: "Akshay"  (string)  |    Primitives are stored
                | age: 25         (number)  |    directly in the object.
                | address: --------+        |
                +------------------+--------+
                                   |
                                   v
                          +------------------+
                          | city: "Bangalore"|    Nested object stored
                          | zip: 560001      |    separately in heap.
                          +------------------+

AFTER shallow clone:

original -----> +---------------------------+
                | name: "Akshay"  (string)  |
                | age: 25         (number)  |
                | address: --------+        |
                +------------------+--------+
                                   |
                                   v
                          +------------------+
                          | city: "Bangalore"|  <---- SAME object!
                          | zip: 560001      |        Both point here.
                          +------------------+
                                   ^
                                   |
shallow  -----> +------------------+--------+
                | name: "Akshay"  (string)  |   New object, but the
                | age: 25         (number)  |   address property still
                | address: --------+        |   points to the SAME
                +---------------------------+   nested object.
```

**Key insight:** Primitives (string, number, boolean, null, undefined, symbol, bigint) are **copied by value**. Objects and arrays are **copied by reference**.

---

## 2. Shallow Clone Methods

### Method 1: Object.assign()

```js
const original = {
  name: "Akshay",
  age: 25,
  address: { city: "Bangalore", zip: 560001 },
};

const shallow = Object.assign({}, original);

console.log(shallow);
// Output: { name: "Akshay", age: 25, address: { city: "Bangalore", zip: 560001 } }

console.log(shallow === original);
// Output: false  (different top-level object)

console.log(shallow.address === original.address);
// Output: true   (SAME nested object -- shared reference!)
```

**How Object.assign works:**
- First argument is the **target** (empty object `{}`)
- Subsequent arguments are **sources** to copy from
- Copies **own enumerable** properties from sources to target
- Returns the target object

```js
// Object.assign with multiple sources (merging)
const defaults = { theme: "light", lang: "en" };
const userPrefs = { theme: "dark" };
const config = Object.assign({}, defaults, userPrefs);
console.log(config);
// Output: { theme: "dark", lang: "en" }
// Later sources overwrite earlier ones for the same key
```

### Method 2: Spread Operator ({ ...obj })

```js
const original = {
  name: "Akshay",
  address: { city: "Bangalore" },
};

const shallow = { ...original };

console.log(shallow);
// Output: { name: "Akshay", address: { city: "Bangalore" } }

console.log(shallow === original);           // false (new object)
console.log(shallow.address === original.address); // true (shared reference!)

// Spread can override properties:
const modified = { ...original, name: "John" };
console.log(modified.name); // "John"
console.log(original.name); // "Akshay" (unchanged, because name is a primitive)
```

### Method 3: Array Shallow Clone Methods

```js
const original = [1, 2, { x: 10 }];

// Method A: Spread
const clone1 = [...original];

// Method B: Array.from()
const clone2 = Array.from(original);

// Method C: slice()
const clone3 = original.slice();

// Method D: concat()
const clone4 = [].concat(original);

// Method E: map (identity)
const clone5 = original.map((item) => item);

// All of these are shallow clones:
console.log(clone1 === original);       // false (different array)
console.log(clone1[2] === original[2]); // true  (same object reference!)

// Mutating the nested object affects all clones AND the original:
clone1[2].x = 999;
console.log(original[2].x);  // 999 -- BUG! Original was mutated
console.log(clone2[2].x);    // 999 -- Also affected (same reference)
console.log(clone3[2].x);    // 999 -- Same
```

---

## 3. The Shallow Clone Problem (Shared References)

This is the most important thing to understand and demonstrate in interviews.

```js
const original = {
  name: "Akshay",
  address: {
    city: "Bangalore",
    country: "India",
  },
  hobbies: ["coding", "reading"],
};

const shallow = { ...original };

// ---- Modifying PRIMITIVE values ----
shallow.name = "John";
console.log(original.name); // "Akshay"  -- NOT affected (primitive copied by value)
console.log(shallow.name);  // "John"

// ---- Modifying NESTED OBJECT ----
shallow.address.city = "Delhi";
console.log(original.address.city); // "Delhi"  -- AFFECTED! Shared reference!
console.log(shallow.address.city);  // "Delhi"

// ---- Modifying NESTED ARRAY ----
shallow.hobbies.push("gaming");
console.log(original.hobbies); // ["coding", "reading", "gaming"]  -- AFFECTED!
console.log(shallow.hobbies);  // ["coding", "reading", "gaming"]
```

### ASCII Diagram: The Bug in Action

```
BEFORE mutation:

original ──> { name: "Akshay", address: ──> { city: "Bangalore" } }
shallow  ──> { name: "Akshay", address: ──> }  (points to SAME object)

                               (ONE shared object)

AFTER: shallow.address.city = "Delhi"

original ──> { name: "Akshay", address: ──> { city: "Delhi" } }   <-- CHANGED!
shallow  ──> { name: "John",   address: ──> }  (still SAME object)

Both see "Delhi" because they share the same address object!
```

### Why Does This Happen?

```
JavaScript Value Types:

Primitive types (copied by VALUE):     Reference types (copied by REFERENCE):
  - string                               - Object {}
  - number                               - Array []
  - boolean                              - Function
  - null                                 - Date
  - undefined                            - RegExp
  - symbol                               - Map, Set
  - bigint                               - any custom object

When you do { ...original }, each property is copied:
  name: "Akshay"           --> string, copied by VALUE (independent)
  age: 25                  --> number, copied by VALUE (independent)
  address: { city: "..." } --> object, copied by REFERENCE (shared!)
  hobbies: [...]           --> array, copied by REFERENCE (shared!)
```

---

## 4. Deep Clone - How It Works

A deep clone creates a **completely independent** copy at **every level** of nesting. After deep cloning, the original and clone share **zero references**.

### ASCII Diagram: Deep Clone Memory Model

```
AFTER deep cloning:

original -----> +---------------------------+
                | name: "Akshay"  (string)  |
                | age: 25         (number)  |
                | address: --------+        |
                +------------------+--------+
                                   |
                                   v
                          +------------------+
                          | city: "Bangalore"|    ORIGINAL'S nested object
                          | zip: 560001      |
                          +------------------+

                   (COMPLETELY SEPARATE)

deepClone ----> +---------------------------+
                | name: "Akshay"  (string)  |
                | age: 25         (number)  |
                | address: --------+        |
                +------------------+--------+
                                   |
                                   v
                          +------------------+
                          | city: "Bangalore"|    CLONE'S OWN nested object
                          | zip: 560001      |    (NEW object in memory!)
                          +------------------+

Mutating deepClone.address.city does NOT affect original.address.city!
```

---

## 5. Deep Clone Methods

### Method 1: JSON.parse(JSON.stringify()) -- Quick and Dirty

```js
const original = {
  name: "Akshay",
  address: {
    city: "Bangalore",
    zip: 560001,
  },
  scores: [90, 85, 92],
};

const deep = JSON.parse(JSON.stringify(original));

// Verify independence:
deep.address.city = "Delhi";
deep.scores.push(100);

console.log(original.address.city); // "Bangalore" -- NOT affected!
console.log(original.scores);       // [90, 85, 92] -- NOT affected!
console.log(deep.address.city);     // "Delhi"
console.log(deep.scores);           // [90, 85, 92, 100]
```

**How it works:**

```
Step 1: JSON.stringify(original)
  Converts the object to a JSON string:
  '{"name":"Akshay","address":{"city":"Bangalore","zip":560001},"scores":[90,85,92]}'

Step 2: JSON.parse(...)
  Parses the string back into a BRAND NEW object.
  All nested objects/arrays are freshly created from scratch.
  No shared references with the original!
```

**LIMITATIONS -- This is critical to know for interviews:**

```js
const problematic = {
  date: new Date("2024-01-01"),       // Date object
  regex: /hello/gi,                    // RegExp
  func: function () { return 42; },    // Function
  undef: undefined,                    // undefined
  sym: Symbol("id"),                   // Symbol
  inf: Infinity,                       // Infinity
  nan: NaN,                            // NaN
  map: new Map([["a", 1]]),            // Map
  set: new Set([1, 2, 3]),             // Set
};

const cloned = JSON.parse(JSON.stringify(problematic));
console.log(cloned);
// Output:
// {
//   date: "2024-01-01T00:00:00.000Z",  <-- Date becomes a STRING!
//   regex: {},                           <-- RegExp becomes empty object!
//   // func is MISSING (undefined values and functions are DROPPED)
//   // undef is MISSING
//   // sym is MISSING
//   inf: null,                           <-- Infinity becomes null!
//   nan: null,                           <-- NaN becomes null!
//   map: {},                             <-- Map becomes empty object!
//   set: {},                             <-- Set becomes empty object!
// }
```

**Circular reference error:**

```js
const circular = { name: "test" };
circular.self = circular;  // circular reference

// JSON.stringify(circular);
// TypeError: Converting circular structure to JSON

// This is a hard crash -- no graceful fallback!
```

### Summary of JSON Method Losses

```
+--------------------+---------------------------+
| Type               | What happens              |
+--------------------+---------------------------+
| Date               | Becomes ISO string        |
| RegExp             | Becomes empty object {}   |
| Function           | DROPPED entirely          |
| undefined          | DROPPED entirely          |
| Symbol             | DROPPED entirely          |
| Infinity           | Becomes null              |
| -Infinity          | Becomes null              |
| NaN                | Becomes null              |
| Map                | Becomes empty object {}   |
| Set                | Becomes empty object {}   |
| BigInt             | THROWS TypeError          |
| Circular reference | THROWS TypeError          |
+--------------------+---------------------------+
```

---

### Method 2: structuredClone() -- Modern Built-in (Recommended)

Available in all modern browsers and Node.js 17+.

```js
const original = {
  name: "Akshay",
  date: new Date("2024-01-01"),
  regex: /hello/gi,
  nested: {
    deep: {
      value: 42,
    },
  },
  scores: [90, 85, 92],
  map: new Map([["key", "value"]]),
  set: new Set([1, 2, 3]),
};

const deep = structuredClone(original);

// Verify independence:
deep.nested.deep.value = 999;
deep.scores.push(100);
deep.map.set("key", "changed");

console.log(original.nested.deep.value); // 42       -- NOT affected
console.log(original.scores);            // [90, 85, 92] -- NOT affected
console.log(original.map.get("key"));    // "value"  -- NOT affected

// Verify type preservation:
console.log(deep.date instanceof Date);   // true  (Date is preserved!)
console.log(deep.regex instanceof RegExp); // true  (RegExp is preserved!)
console.log(deep.map instanceof Map);     // true  (Map is preserved!)
console.log(deep.set instanceof Set);     // true  (Set is preserved!)
```

**structuredClone handles circular references!**

```js
const circular = { name: "test" };
circular.self = circular;

const cloned = structuredClone(circular);
console.log(cloned.self === cloned);      // true  (circular ref preserved!)
console.log(cloned.self === circular);    // false (it is the CLONE'S self-ref)
console.log(cloned === circular);         // false (independent objects)
```

**What structuredClone CANNOT handle:**

```js
// Functions
const withFunc = { greet: () => "hello" };
// structuredClone(withFunc);
// DOMException: () => "hello" could not be cloned.

// DOM Nodes
// const div = document.getElementById("app");
// structuredClone(div);  // DOMException

// Symbols
const withSymbol = { [Symbol("id")]: 42 };
const clonedSym = structuredClone(withSymbol);
console.log(Object.getOwnPropertySymbols(clonedSym).length);
// 0 -- Symbol keys are NOT cloned

// Prototype chain is NOT preserved
class Person {
  constructor(name) { this.name = name; }
  greet() { return `Hi, I am ${this.name}`; }
}
const person = new Person("Akshay");
const clonedPerson = structuredClone(person);
console.log(clonedPerson instanceof Person); // false -- prototype lost!
console.log(clonedPerson.name);              // "Akshay" -- data preserved
// clonedPerson.greet();                     // TypeError: not a function
```

### Types Supported by structuredClone

```
+---------------------+------------+
| Type                | Supported? |
+---------------------+------------+
| Primitive types     | YES        |
| Plain objects       | YES        |
| Arrays              | YES        |
| Date                | YES        |
| RegExp              | YES        |
| Map                 | YES        |
| Set                 | YES        |
| ArrayBuffer         | YES        |
| TypedArrays         | YES        |
| Blob                | YES        |
| File                | YES        |
| ImageData           | YES        |
| Circular references | YES        |
| null / undefined    | YES        |
| NaN / Infinity      | YES        |
+---------------------+------------+
| Functions           | NO         |
| DOM Nodes           | NO         |
| Symbols (as keys)   | NO         |
| Prototype chain     | NO         |
| Error objects       | Partial    |
| Property descriptors| NO         |
| Getters / Setters   | NO         |
+---------------------+------------+
```

---

### Method 3: Recursive Implementation from Scratch

This is the **most common deep clone interview question**. You must be able to write this from memory.

```js
function deepClone(obj, seen = new WeakMap()) {
  // 1. Handle primitives and null (base case)
  if (obj === null || typeof obj !== "object") {
    return obj;
    // Primitives (string, number, boolean, undefined, symbol, bigint)
    // are returned as-is because they are already independent values.
  }

  // 2. Handle Date
  if (obj instanceof Date) {
    return new Date(obj.getTime());
    // Create a brand new Date with the same timestamp
  }

  // 3. Handle RegExp
  if (obj instanceof RegExp) {
    return new RegExp(obj.source, obj.flags);
    // Create a brand new RegExp with the same pattern and flags
  }

  // 4. Handle circular references
  if (seen.has(obj)) {
    return seen.get(obj);
    // If we have already cloned this object, return the existing clone
    // This prevents infinite recursion
  }

  // 5. Create the clone container (array or plain object)
  const clone = Array.isArray(obj) ? [] : {};

  // 6. Register in the "seen" map BEFORE recursing
  //    (so circular refs found during recursion will find this clone)
  seen.set(obj, clone);

  // 7. Recursively clone each property
  for (let key in obj) {
    if (obj.hasOwnProperty(key)) {
      clone[key] = deepClone(obj[key], seen);
    }
  }

  return clone;
}
```

**Testing the implementation:**

```js
// ---- Basic test ----
const original = {
  name: "Akshay",
  address: {
    city: "Bangalore",
    coords: { lat: 12.97, lng: 77.59 },
  },
  hobbies: ["coding", "reading"],
};

const cloned = deepClone(original);

cloned.address.city = "Delhi";
cloned.address.coords.lat = 28.61;
cloned.hobbies.push("gaming");

console.log(original.address.city);        // "Bangalore" -- NOT affected!
console.log(original.address.coords.lat);  // 12.97       -- NOT affected!
console.log(original.hobbies);             // ["coding", "reading"] -- NOT affected!

// ---- Date test ----
const withDate = { created: new Date("2024-01-01") };
const clonedDate = deepClone(withDate);
clonedDate.created.setFullYear(2025);
console.log(withDate.created.getFullYear());    // 2024 -- NOT affected!
console.log(clonedDate.created.getFullYear());  // 2025

// ---- Circular reference test ----
const circular = { name: "test", friends: [] };
circular.self = circular;
circular.friends.push(circular);

const clonedCircular = deepClone(circular);
console.log(clonedCircular.self === clonedCircular);          // true (self-ref preserved)
console.log(clonedCircular.self === circular);                // false (independent!)
console.log(clonedCircular.friends[0] === clonedCircular);    // true
console.log(clonedCircular.friends[0] === circular);          // false

// ---- Array of objects test ----
const arr = [{ a: 1 }, { b: 2 }, [3, 4, { c: 5 }]];
const clonedArr = deepClone(arr);
clonedArr[0].a = 999;
clonedArr[2][2].c = 888;
console.log(arr[0].a);     // 1 -- NOT affected!
console.log(arr[2][2].c);  // 5 -- NOT affected!
```

**Step-by-step trace of circular reference handling:**

```
deepClone(circular)  where circular = { name: "test", self: <circular> }

Call 1: obj = circular, seen = WeakMap{}
  - Not primitive, not Date, not RegExp
  - Not in "seen" yet
  - clone = {}
  - seen.set(circular, clone)  =>  seen = { circular -> clone }
  - key = "name":
      deepClone("test") -> "test" (primitive, returned as-is)
      clone.name = "test"
  - key = "self":
      deepClone(circular, seen)
        -> seen.has(circular) is TRUE!
        -> return seen.get(circular) which is clone
      clone.self = clone  (self-references the clone itself!)
  - return clone

Result: clone = { name: "test", self: [Circular *1] }
                                       ^--- points back to clone itself
```

### Enhanced deepClone with Map and Set Support

```js
function deepCloneEnhanced(obj, seen = new WeakMap()) {
  // Primitives and null
  if (obj === null || typeof obj !== "object") return obj;

  // Circular reference check
  if (seen.has(obj)) return seen.get(obj);

  // Date
  if (obj instanceof Date) return new Date(obj.getTime());

  // RegExp
  if (obj instanceof RegExp) return new RegExp(obj.source, obj.flags);

  // Map
  if (obj instanceof Map) {
    const mapClone = new Map();
    seen.set(obj, mapClone);
    obj.forEach((value, key) => {
      mapClone.set(
        deepCloneEnhanced(key, seen),
        deepCloneEnhanced(value, seen)
      );
    });
    return mapClone;
  }

  // Set
  if (obj instanceof Set) {
    const setClone = new Set();
    seen.set(obj, setClone);
    obj.forEach((value) => {
      setClone.add(deepCloneEnhanced(value, seen));
    });
    return setClone;
  }

  // Array or plain Object
  const clone = Array.isArray(obj) ? [] : {};
  seen.set(obj, clone);

  for (let key in obj) {
    if (obj.hasOwnProperty(key)) {
      clone[key] = deepCloneEnhanced(obj[key], seen);
    }
  }

  // Also clone Symbol-keyed properties
  const symbolKeys = Object.getOwnPropertySymbols(obj);
  for (const sym of symbolKeys) {
    clone[sym] = deepCloneEnhanced(obj[sym], seen);
  }

  return clone;
}

// ---------- Testing ----------
const complex = {
  map: new Map([
    ["key1", { nested: true }],
    ["key2", [1, 2, 3]],
  ]),
  set: new Set([{ a: 1 }, { b: 2 }]),
};

const clonedComplex = deepCloneEnhanced(complex);

// Verify Map independence:
clonedComplex.map.get("key1").nested = false;
console.log(complex.map.get("key1").nested); // true -- NOT affected!

// Verify Set is a new instance:
console.log(clonedComplex.set === complex.set); // false
console.log(clonedComplex.set.size);            // 2
```

---

### Method 4: Lodash _.cloneDeep()

```js
// npm install lodash
const _ = require("lodash");

const original = {
  name: "Akshay",
  address: { city: "Bangalore" },
  date: new Date(),
  regex: /test/gi,
};

const deep = _.cloneDeep(original);

deep.address.city = "Delhi";
console.log(original.address.city); // "Bangalore" -- NOT affected

// Lodash handles:
// - Date, RegExp, Map, Set, Buffer, TypedArray
// - Circular references
// - Prototype chain (partially)
// - Symbol-keyed properties
// - Arguments objects
// It is the most battle-tested deep clone in the ecosystem.
```

**When to use Lodash:**
- Production applications where correctness matters
- When you have many edge-case data types to handle
- When lodash is already in your dependency tree

---

## 6. Comparison Table of All Methods

```
+----------------------+--------+--------+-------+------+-----+-----+-----+----------+
| Feature              | Spread/| JSON   |struct-| Recur-| Lo- |     |     |          |
|                      | assign | method |Clone  | sive  | dash|     |     |          |
+----------------------+--------+--------+-------+-------+-----+-----+-----+----------+
| Shallow or Deep?     |Shallow | Deep   | Deep  | Deep  | Deep|     |     |          |
| Primitives           | YES    | YES    | YES   | YES   | YES |     |     |          |
| Nested Objects       | NO*    | YES    | YES   | YES   | YES |     |     |          |
| Arrays               | YES**  | YES    | YES   | YES   | YES |     |     |          |
| Date                 | ref    | STRING | YES   | YES***| YES |     |     |          |
| RegExp               | ref    | {}     | YES   | YES***| YES |     |     |          |
| Functions            | ref    | LOST   | ERROR | ref   | ref |     |     |          |
| undefined            | YES    | LOST   | YES   | YES   | YES |     |     |          |
| Symbol keys          | NO     | LOST   | NO    | YES***| YES |     |     |          |
| Map / Set            | ref    | {}     | YES   | YES***| YES |     |     |          |
| NaN / Infinity       | YES    | null   | YES   | YES   | YES |     |     |          |
| Circular references  | N/A    | ERROR  | YES   | YES***| YES |     |     |          |
| Prototype chain      | NO     | NO     | NO    | NO    | Par.|     |     |          |
| Performance          | Fast   | Medium | Fast  | Medium| Med.|     |     |          |
+----------------------+--------+--------+-------+-------+-----+-----+-----+----------+

 * Nested objects are copied by reference (shared), not cloned
** Arrays are shallow-copied (nested elements are still references)
*** Only if explicitly handled in the implementation
```

---

## 7. Circular Reference Handling

### The Problem

```js
const obj = { name: "root" };
obj.self = obj;  // obj.self points back to obj itself

// Naive recursion will loop forever:
function naiveDeepClone(obj) {
  if (obj === null || typeof obj !== "object") return obj;
  const clone = {};
  for (let key in obj) {
    clone[key] = naiveDeepClone(obj[key]);  // When key="self", recurse infinitely!
  }
  return clone;
}
// naiveDeepClone(obj);  // RangeError: Maximum call stack size exceeded
```

### The Solution: WeakMap

```js
function deepClone(obj, seen = new WeakMap()) {
  if (obj === null || typeof obj !== "object") return obj;

  // CHECK: Have we already cloned this exact object?
  if (seen.has(obj)) {
    return seen.get(obj);  // Return the already-created clone
  }

  const clone = Array.isArray(obj) ? [] : {};

  // REGISTER the clone BEFORE recursing into its properties
  // This is crucial! If any property leads back to obj,
  // the recursive call will find obj in "seen" and return clone.
  seen.set(obj, clone);

  for (let key in obj) {
    if (obj.hasOwnProperty(key)) {
      clone[key] = deepClone(obj[key], seen);
    }
  }
  return clone;
}
```

### Why WeakMap Instead of Map or Set?

```
WeakMap vs Map for tracking visited objects:

+------------------+-------------------------------------------+
| WeakMap          | Map                                       |
+------------------+-------------------------------------------+
| Keys must be     | Keys can be any value                     |
| objects          |                                           |
+------------------+-------------------------------------------+
| Keys are held    | Keys are held STRONGLY --                 |
| WEAKLY --        | prevents garbage collection               |
| allows garbage   | of the original objects                   |
| collection       | even after cloning is done                |
+------------------+-------------------------------------------+
| PREFERRED for    | Can cause memory leaks                    |
| clone tracking   | if not manually cleared                   |
+------------------+-------------------------------------------+

WeakMap does not prevent the original objects from being garbage collected
after the cloning operation is complete. This is why it is the right choice.
```

### Complex Circular Reference Scenario

```js
const a = { name: "A" };
const b = { name: "B" };
a.friend = b;      // a -> b
b.friend = a;      // b -> a  (mutual circular reference)
a.self = a;         // a -> a  (self-reference)

const clonedA = deepClone(a);

// Verify structure is preserved:
console.log(clonedA.name);                   // "A"
console.log(clonedA.friend.name);            // "B"
console.log(clonedA.friend.friend === clonedA); // true  (circular ref maintained!)
console.log(clonedA.self === clonedA);          // true  (self-ref maintained!)

// Verify independence:
console.log(clonedA === a);                  // false
console.log(clonedA.friend === b);           // false
```

---

## 8. When to Use Which Method

### Decision Flowchart

```
Do you need a deep copy?
|
+-- NO --> Use shallow clone:
|          - { ...obj } for objects
|          - [...arr] for arrays
|          - Object.assign({}, obj) for merging
|
+-- YES --> Does it contain functions, Symbols, or DOM nodes?
            |
            +-- YES --> Use custom deepClone() or Lodash _.cloneDeep()
            |
            +-- NO --> Does it contain Date, RegExp, Map, Set, or circular refs?
                       |
                       +-- YES --> Use structuredClone() (or custom deepClone)
                       |
                       +-- NO --> Is it simple JSON-safe data?
                                  |
                                  +-- YES --> JSON.parse(JSON.stringify()) is fine
                                  |           (fastest to type, reasonable performance)
                                  |
                                  +-- NO --> (unlikely if you got here)
                                             Use structuredClone()
```

### Quick Reference

```
Scenario                                    | Best Method
--------------------------------------------+------------------------
Simple config object, flat or 1 level deep  | { ...obj }
API response data (JSON-safe)               | JSON.parse(JSON.stringify())
Complex data with Dates, Maps, Sets         | structuredClone()
Data with circular references               | structuredClone() or custom
Data with functions that must be preserved  | Custom deepClone or Lodash
Production app with many edge cases         | Lodash _.cloneDeep()
Interview: "implement deep clone"           | Custom recursive + WeakMap
```

---

## 9. Edge Cases & Gotchas

### Gotcha 1: typeof null === "object"

```js
// This is a well-known JavaScript bug that has existed since the beginning.
console.log(typeof null); // "object"

// When writing deepClone, you MUST check for null explicitly:
function deepClone(obj) {
  if (obj === null || typeof obj !== "object") return obj;
  // Without the null check, you would try to iterate over null
  // and get a TypeError: Cannot read properties of null
}
```

### Gotcha 2: Sparse Arrays (Holes)

```js
const sparse = [1, , , 4];  // Indexes 1 and 2 are "holes" (empty slots)
console.log(sparse.length); // 4

// Shallow clone behavior varies:
const spread = [...sparse];
console.log(spread);   // [1, undefined, undefined, 4]
// Spread converts holes to explicit undefined values!

const sliced = sparse.slice();
console.log(sliced);   // [1, empty x 2, 4]
// Slice preserves holes!

// JSON method:
console.log(JSON.parse(JSON.stringify(sparse)));
// [1, null, null, 4]  -- holes become null!
```

### Gotcha 3: Getters and Setters Are Lost

```js
const original = {
  _name: "Akshay",
  get name() {
    return this._name.toUpperCase();
  },
  set name(val) {
    this._name = val;
  },
};

console.log(original.name); // "AKSHAY" (getter runs)

const shallow = { ...original };
console.log(shallow.name);  // "AKSHAY" (just a plain string now!)
// The getter was INVOKED during spread, and only the RESULT was copied.
// shallow.name is now the string "AKSHAY", not a getter function.

const deep = JSON.parse(JSON.stringify(original));
console.log(deep.name); // "AKSHAY" (plain string, getter lost)

const cloned = structuredClone(original);
console.log(cloned.name); // "AKSHAY" (plain string, getter lost)

// All cloning methods lose getters/setters!
// To preserve them, you would need Object.getOwnPropertyDescriptors:
const properClone = Object.create(
  Object.getPrototypeOf(original),
  Object.getOwnPropertyDescriptors(original)
);
console.log(properClone.name); // "AKSHAY" (getter works!)
properClone.name = "John";
console.log(properClone.name); // "JOHN"  (setter works!)
```

### Gotcha 4: Prototype Chain Is Lost

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    return `${this.name} makes a noise`;
  }
}

const dog = new Animal("Rex");
console.log(dog instanceof Animal);   // true
console.log(dog.speak());             // "Rex makes a noise"

// JSON method:
const jsonClone = JSON.parse(JSON.stringify(dog));
console.log(jsonClone instanceof Animal); // false
// jsonClone.speak();  // TypeError: jsonClone.speak is not a function

// structuredClone:
const structClone = structuredClone(dog);
console.log(structClone instanceof Animal); // false
// structClone.speak();  // TypeError: structClone.speak is not a function

// Custom clone preserving prototype:
function deepCloneWithProto(obj, seen = new WeakMap()) {
  if (obj === null || typeof obj !== "object") return obj;
  if (seen.has(obj)) return seen.get(obj);

  // Use Object.create to preserve the prototype chain
  const clone = Array.isArray(obj)
    ? []
    : Object.create(Object.getPrototypeOf(obj));

  seen.set(obj, clone);
  for (let key of Object.keys(obj)) {
    clone[key] = deepCloneWithProto(obj[key], seen);
  }
  return clone;
}

const protoClone = deepCloneWithProto(dog);
console.log(protoClone instanceof Animal); // true!
console.log(protoClone.speak());           // "Rex makes a noise"
```

### Gotcha 5: Non-Enumerable Properties Are Skipped

```js
const obj = {};
Object.defineProperty(obj, "hidden", {
  value: 42,
  enumerable: false,  // Will NOT show up in for...in or Object.keys
});
obj.visible = "hello";

console.log(obj.hidden);  // 42
console.log(obj.visible); // "hello"

const shallow = { ...obj };
console.log(shallow.hidden);  // undefined -- LOST!
console.log(shallow.visible); // "hello"

// To clone non-enumerable properties:
const fullClone = Object.create(
  Object.getPrototypeOf(obj),
  Object.getOwnPropertyDescriptors(obj)
);
console.log(fullClone.hidden);  // 42 -- preserved!
```

### Gotcha 6: Symbols as Property Keys

```js
const sym = Symbol("id");
const obj = {
  [sym]: 42,
  name: "test",
};

// Spread copies Symbol keys:
const spreadClone = { ...obj };
console.log(spreadClone[sym]); // 42

// JSON loses them entirely:
const jsonClone = JSON.parse(JSON.stringify(obj));
console.log(jsonClone[sym]); // undefined -- LOST

// structuredClone loses them:
const structClone = structuredClone(obj);
console.log(structClone[sym]); // undefined -- LOST

// for...in SKIPS Symbol keys (they are not enumerable via for...in):
for (let key in obj) {
  console.log(key); // Only "name", not Symbol("id")
}

// To include Symbols in a custom deepClone, use Object.getOwnPropertySymbols():
const symbolKeys = Object.getOwnPropertySymbols(obj);
console.log(symbolKeys); // [Symbol(id)]
```

---

## 10. Performance Considerations

### Benchmarks (Relative, Not Absolute)

```
Operation: Clone a moderately nested object with ~1000 properties

+------------------------+-----------+--------------------+
| Method                 | Relative  | Notes              |
|                        | Speed     |                    |
+------------------------+-----------+--------------------+
| Spread / Object.assign | Fastest   | Shallow only       |
| structuredClone()      | Fast      | Engine-optimized   |
| Custom recursive       | Medium    | Depends on impl.   |
| JSON parse/stringify   | Medium    | Serialization cost |
| Lodash _.cloneDeep()   | Medium    | Most thorough      |
+------------------------+-----------+--------------------+
```

### Big-O Complexity

```
Shallow Clone:
  Time:  O(k) where k = number of top-level properties
  Space: O(k) for the new object
  Note: Nested objects are NOT traversed at all

Deep Clone:
  Time:  O(n) where n = TOTAL number of properties at ALL levels
  Space: O(n) for the cloned structure + O(d) for recursion stack
         where d = maximum depth of nesting

Example:
  { a: { b: { c: 1 } }, d: 2 }

  Shallow: visits 2 properties (a, d)         -> O(2)
  Deep:    visits 4 properties (a, b, c, d)   -> O(4)
```

### Memory Considerations

```js
// Deep cloning a large object DOUBLES memory usage!
const largeObject = {
  // imagine thousands of nested properties...
};

const clone = deepClone(largeObject);
// Now both largeObject and clone exist in memory.
// For very large structures, consider:
// 1. Immutable data libraries (Immer, Immutable.js) -- share unchanged parts
// 2. Copy-on-write strategies
// 3. Only clone the specific subtree you need to modify
```

---

## 11. Interview Questions with Model Answers

### Q1: "What is the difference between shallow clone and deep clone?"

**Model Answer:**

> A **shallow clone** creates a new object and copies only the first-level properties. If any property holds a reference to another object (like a nested object or array), the clone gets the **same reference** -- so modifying the nested data in the clone also modifies the original.
>
> A **deep clone** recursively copies **every level** of the object. The original and clone become completely independent -- no shared references exist at any depth. Modifying the deep clone never affects the original.
>
> For example:

```js
const original = { name: "Akshay", address: { city: "Bangalore" } };

// Shallow clone:
const shallow = { ...original };
shallow.address.city = "Delhi";
console.log(original.address.city); // "Delhi" -- AFFECTED!

// Deep clone:
const deep = structuredClone(original);
deep.address.city = "Mumbai";
console.log(original.address.city); // "Delhi" -- NOT affected
```

---

### Q2: "Implement a deepClone function from scratch"

**Model Answer:**

> I would use a recursive approach. The base case is primitives and null -- return them as-is. For objects and arrays, I create a new container and recursively clone each property. I use a WeakMap to handle circular references.

```js
function deepClone(obj, seen = new WeakMap()) {
  if (obj === null || typeof obj !== "object") return obj;
  if (obj instanceof Date) return new Date(obj);
  if (obj instanceof RegExp) return new RegExp(obj.source, obj.flags);
  if (seen.has(obj)) return seen.get(obj);

  const clone = Array.isArray(obj) ? [] : {};
  seen.set(obj, clone);

  for (let key in obj) {
    if (obj.hasOwnProperty(key)) {
      clone[key] = deepClone(obj[key], seen);
    }
  }
  return clone;
}
```

> The WeakMap stores every object we have already cloned. Before recursing into an object, I check if it has been seen before. If yes, I return the existing clone instead of recursing into it. This prevents infinite loops with circular references. I use WeakMap instead of Map because it allows garbage collection of the tracked objects after the cloning operation completes.

---

### Q3: "What are the limitations of JSON.parse(JSON.stringify()) for deep cloning?"

**Model Answer:**

> The JSON method works by serializing the object to a JSON string and parsing it back. This has several limitations:
>
> 1. **undefined** values are dropped entirely
> 2. **Functions** are dropped entirely
> 3. **Symbol** keys and values are dropped
> 4. **Date** objects become ISO strings (not reverted to Date)
> 5. **RegExp** becomes an empty object `{}`
> 6. **Map** and **Set** become empty objects
> 7. **NaN** and **Infinity** become `null`
> 8. **BigInt** throws a TypeError
> 9. **Circular references** throw a TypeError
> 10. **Prototype chain** is lost
>
> For simple JSON-safe data (strings, numbers, booleans, arrays, plain objects), it works fine. For anything more complex, use `structuredClone()` or a custom recursive implementation.

---

### Q4: "When would you use structuredClone() vs a custom implementation?"

**Model Answer:**

> **structuredClone()** is my default choice for deep cloning in modern JavaScript. It is built into the browser engine and Node.js 17+, handles most types (Date, RegExp, Map, Set, ArrayBuffer), handles circular references, and is optimized at the engine level for performance.
>
> I would reach for a **custom implementation** (or Lodash) when I need to:
> - Clone objects that contain **functions** (structuredClone throws on functions)
> - Preserve the **prototype chain** (structuredClone does not)
> - Clone **Symbol-keyed** properties
> - Run in an **older environment** that does not support structuredClone
> - Need **custom behavior** like transforming values during cloning
>
> In an interview context, I would always demonstrate the custom recursive approach because it shows understanding of the underlying algorithm, not just API knowledge.

---

### Q5: "How does the spread operator clone an object, and what are its limitations?"

**Model Answer:**

> The spread operator `{ ...obj }` creates a **shallow clone**. It iterates over the object's own enumerable properties and copies each one into the new object. For primitive values, this creates an independent copy. For reference values (nested objects, arrays), it copies the **reference pointer**, not the object itself.
>
> Limitations:
> 1. Only the **first level** is actually copied; nested objects remain shared
> 2. Does **not** copy non-enumerable properties
> 3. Does **not** preserve getters/setters -- it invokes the getter and copies the result
> 4. Does **not** copy the prototype chain
> 5. For arrays, `[...arr]` similarly creates a shallow copy
>
> It is best used when you have a flat object (no nesting) or when you intentionally want to share nested references. For example, in React state updates where you only need to change a top-level property:

```js
setState((prev) => ({ ...prev, name: "newName" }));
```

> This is efficient because it only creates a new outer object while reusing the unchanged nested objects (which is exactly what React's reconciliation wants).

---

## 12. Key Takeaways

- **Shallow clone** copies only the first level. Methods: `{ ...obj }`, `Object.assign({}, obj)`, `[...arr]`, `arr.slice()`. Nested objects are still shared references.

- **Deep clone** creates a fully independent copy at every level. No shared references.

- **JSON.parse(JSON.stringify())** is the quickest deep clone to type, but it loses `undefined`, functions, Symbols, Dates (become strings), RegExp, Map, Set, and cannot handle circular references. Never use it blindly.

- **structuredClone()** is the modern, recommended approach for deep cloning (ES2022+). It handles Date, RegExp, Map, Set, circular references, and more. It cannot clone functions, DOM nodes, or Symbol keys.

- **Custom recursive deepClone** is the most important one for interviews. Use a `WeakMap` to track visited objects and handle circular references. Always check for `null` separately because `typeof null === "object"`.

- **Lodash _.cloneDeep()** is the most battle-tested solution for production use. Use it when you need maximum reliability across edge cases.

- **The key interview trap** is showing that you understand why `shallow.address.city = "X"` mutates the original -- because both share the same nested object reference.

- **Performance:** Shallow clone is O(k) for k top-level properties. Deep clone is O(n) for n total properties across all levels. Deep cloning doubles memory usage, so only deep clone when truly needed.

- **Always ask in interviews:** "Do I need to handle circular references? Functions? Dates? What environment (modern browser vs. legacy)?" This shows you understand the nuances and trade-offs of each approach.
