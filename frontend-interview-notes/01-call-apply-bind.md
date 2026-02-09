# call(), apply(), and bind() in JavaScript

## Concept Summary

`call()`, `apply()`, and `bind()` are three methods available on **`Function.prototype`**. Every function in JavaScript inherits them. Their sole purpose is to let you **explicitly control what `this` refers to** when a function executes. Without them, the value of `this` is determined by _how_ a function is called (implicit binding, default binding, etc.). These methods give you direct, explicit control.

```
Function.prototype
    |
    |--- call(thisArg, arg1, arg2, ...)   --> invokes immediately
    |--- apply(thisArg, [argsArray])      --> invokes immediately
    |--- bind(thisArg, arg1, arg2, ...)   --> returns a NEW function
```

---

## Core Concepts

### 1. `call(thisArg, arg1, arg2, ...)`

`call()` **invokes the function immediately** and sets `this` to the provided `thisArg`. Additional arguments are passed **individually, comma-separated**.

```js
function greet(greeting, punctuation) {
  console.log(greeting + ", " + this.name + punctuation);
}

const person = { name: "Akshay" };

greet.call(person, "Hello", "!");
// Output: "Hello, Akshay!"
```

**How it works internally (simplified mental model):**

```
 greet.call(person, "Hello", "!")
    |
    v
 1. Set this = person
 2. Execute greet("Hello", "!")
 3. Inside greet: this.name --> person.name --> "Akshay"
 4. Return the result of greet (here, undefined since greet only logs)
```

#### Function Borrowing with `call()`

One object can "borrow" a method defined on another object:

```js
const person1 = {
  name: "Akshay",
  introduce: function (city) {
    console.log(this.name + " is from " + city);
  },
};

const person2 = { name: "Deepika" };

// person2 does NOT have an 'introduce' method,
// but it can borrow person1's method using call()
person1.introduce.call(person2, "Mumbai");
// Output: "Deepika is from Mumbai"
```

This is extremely common in real-world JS -- you borrow `Array.prototype` methods for array-like objects, borrow `toString` for type checking, etc.

```js
// Classic example: borrowing Array.prototype.slice for the arguments object
function getArgs() {
  // 'arguments' is array-like but NOT an array
  // Borrow slice to convert it to a real array
  const args = Array.prototype.slice.call(arguments);
  console.log(args); // Now it is a real array
}

getArgs(1, 2, 3); // [1, 2, 3]
```

---

### 2. `apply(thisArg, [argsArray])`

`apply()` is **identical to `call()`** in every way except one: arguments are passed as an **array** (or array-like object) instead of individually.

**Mnemonic: Apply = Array**

```js
function greet(greeting, punctuation) {
  console.log(greeting + ", " + this.name + punctuation);
}

const person = { name: "Akshay" };

greet.apply(person, ["Hello", "!"]);
// Output: "Hello, Akshay!"
```

#### Why `apply()` Exists -- The Array Argument Advantage

Before the spread operator (`...`) existed, `apply()` was the only way to pass an array of arguments to a function that expected individual parameters.

```js
const numbers = [5, 3, 9, 1, 7];

// Problem: Math.max expects individual args: Math.max(5, 3, 9, 1, 7)
// But we have an array.

// Solution with apply:
const max = Math.max.apply(null, numbers);
console.log(max); // 9

// null is used as thisArg because Math.max doesn't use 'this'

// Modern equivalent with spread:
const max2 = Math.max(...numbers);
console.log(max2); // 9
```

Another practical example:

```js
// Appending one array to another (pre-ES6)
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

// push expects individual args, not an array
// arr1.push(arr2) would push the whole array as one element
Array.prototype.push.apply(arr1, arr2);
console.log(arr1); // [1, 2, 3, 4, 5, 6]
```

---

### 3. `bind(thisArg, arg1, arg2, ...)`

`bind()` does **NOT** invoke the function immediately. Instead, it **returns a brand-new function** with `this` permanently bound to `thisArg`. The bound function can be invoked later, stored in a variable, or passed as a callback.

```js
function greet(greeting, punctuation) {
  console.log(greeting + ", " + this.name + punctuation);
}

const person = { name: "Akshay" };

const boundGreet = greet.bind(person, "Hi");
// Nothing logged yet -- bind does NOT invoke

boundGreet("!");
// Output: "Hi, Akshay!"
// "Hi" was pre-filled at bind-time, "!" was passed at call-time
```

```
 greet.bind(person, "Hi")
    |
    v
 Returns: new function boundGreet(punctuation) {
              // this is permanently set to person
              // first arg "Hi" is permanently pre-filled
              return greet.call(person, "Hi", punctuation);
          }
    |
    v
 boundGreet("!")
    |
    v
 greet is invoked with this=person, greeting="Hi", punctuation="!"
 Output: "Hi, Akshay!"
```

#### Partial Application with `bind()`

`bind()` supports **partial application**: you can pre-fill some arguments at bind-time and supply the rest at call-time.

```js
function multiply(a, b) {
  return a * b;
}

const double = multiply.bind(null, 2); // 'a' is pre-filled with 2
console.log(double(5));  // 10  (2 * 5)
console.log(double(10)); // 20  (2 * 10)

const triple = multiply.bind(null, 3); // 'a' is pre-filled with 3
console.log(triple(5));  // 15  (3 * 5)
```

#### `bind()` with `setTimeout` (Most Common Real-World Use)

```js
const user = {
  name: "Akshay",
  greet: function () {
    console.log("Hello, " + this.name);
  },
};

// BUG: 'this' will be lost inside setTimeout
setTimeout(user.greet, 1000);
// Output after 1s: "Hello, undefined"
// Because setTimeout calls user.greet as a plain function, 'this' defaults to window/global

// FIX: use bind to lock 'this'
setTimeout(user.greet.bind(user), 1000);
// Output after 1s: "Hello, Akshay"
```

---

## Comparison Table

```
+--------+---------------------+------------------+---------------------------+
| Method | Invokes Immediately | Argument Format  | Returns                   |
+--------+---------------------+------------------+---------------------------+
| call   | Yes                 | Comma-separated  | Result of function call   |
| apply  | Yes                 | Array            | Result of function call   |
| bind   | No                  | Comma-separated  | New bound function        |
+--------+---------------------+------------------+---------------------------+
```

**ASCII Decision Flowchart:**

```
  Do you want to invoke the function NOW?
           |                |
          YES               NO
           |                |
   Do you have args         Use bind()
   as an array?             (returns new fn)
     |          |
    YES         NO
     |          |
  apply()     call()
```

---

## Real-World Use Cases

### 1. Function Borrowing Between Objects

```js
const calculator = {
  value: 0,
  add: function (num) {
    this.value += num;
    return this.value;
  },
};

const myCounter = { value: 10 };

// Borrow 'add' from calculator and use it with myCounter
console.log(calculator.add.call(myCounter, 5)); // 15
console.log(myCounter.value);                    // 15
```

### 2. Setting `this` in Event Handlers / Callbacks

```js
class Button {
  constructor(label) {
    this.label = label;
  }

  handleClick() {
    console.log("Clicked: " + this.label);
  }

  attach(element) {
    // Without bind, 'this' inside handleClick would refer to the DOM element
    element.addEventListener("click", this.handleClick.bind(this));
  }
}
```

### 3. Using `apply()` with Variadic Functions

```js
function sum() {
  // Using arguments object (old-style)
  return Array.prototype.reduce.call(arguments, (acc, val) => acc + val, 0);
}

const nums = [1, 2, 3, 4, 5];
console.log(sum.apply(null, nums)); // 15
```

### 4. Converting `arguments` to a Real Array (Legacy Pattern)

```js
function legacy() {
  // Pre-ES6: arguments is array-like, not a real array
  var args = Array.prototype.slice.call(arguments);
  // Now 'args' is a real array with map, filter, forEach, etc.
  return args.map((x) => x * 2);
}

console.log(legacy(1, 2, 3)); // [2, 4, 6]

// Modern equivalent:
function modern(...args) {
  return args.map((x) => x * 2);
}
```

### 5. Type-Checking with `Object.prototype.toString`

```js
function getType(value) {
  return Object.prototype.toString.call(value);
}

console.log(getType([]));        // "[object Array]"
console.log(getType({}));        // "[object Object]"
console.log(getType("hello"));   // "[object String]"
console.log(getType(42));        // "[object Number]"
console.log(getType(null));      // "[object Null]"
console.log(getType(undefined)); // "[object Undefined]"
```

---

## Edge Cases & Gotchas

### 1. What Happens When `thisArg` Is `null` or `undefined`?

```js
function showThis() {
  console.log(this);
}

// NON-STRICT MODE:
// null/undefined gets replaced with the global object (window in browser, global in Node)
showThis.call(null);      // Window {...}  (in browser)
showThis.call(undefined); // Window {...}

// STRICT MODE:
("use strict");
showThis.call(null);      // null (kept as-is)
showThis.call(undefined); // undefined (kept as-is)
```

### 2. `bind()` Cannot Be Re-bound

Once a function is bound with `bind()`, calling `bind()` again on the result does **NOT** change `this`. The first bind wins.

```js
function sayName() {
  console.log(this.name);
}

const obj1 = { name: "Akshay" };
const obj2 = { name: "Deepika" };

const bound1 = sayName.bind(obj1);
const bound2 = bound1.bind(obj2); // Trying to re-bind

bound2(); // "Akshay" -- NOT "Deepika"!
// The first bind() permanently locked 'this' to obj1
```

### 3. Arrow Functions Ignore `call`, `apply`, `bind`

Arrow functions **do not have their own `this`**. They inherit `this` from their lexical scope. You cannot override it.

```js
const arrowFn = () => {
  console.log(this.name);
};

const person = { name: "Akshay" };

arrowFn.call(person);              // undefined (this is still the outer scope's this)
arrowFn.apply(person);             // undefined
const boundArrow = arrowFn.bind(person);
boundArrow();                      // undefined
```

### 4. Primitives as `thisArg` Get Auto-Boxed (Non-Strict Mode)

```js
function showThis() {
  console.log(typeof this);
  console.log(this);
}

showThis.call(42);       // "object", Number {42}  -- auto-boxed to Number object
showThis.call("hello");  // "object", String {"hello"} -- auto-boxed to String object
showThis.call(true);     // "object", Boolean {true} -- auto-boxed
```

In strict mode, primitives are passed as-is without boxing.

### 5. `bind()` with `new` Operator

When a bound function is used as a constructor with `new`, the bound `this` is **ignored** -- `new` always creates a fresh object.

```js
function Person(name) {
  this.name = name;
}

const BoundPerson = Person.bind({ name: "IGNORED" });
const p = new BoundPerson("Akshay");
console.log(p.name); // "Akshay" -- bind's thisArg is ignored with new
```

### 6. `call()` / `apply()` on Non-Functions Throws TypeError

```js
const notAFunction = 42;

try {
  Function.prototype.call.call(notAFunction);
} catch (e) {
  console.log(e.message); // "notAFunction is not a function"
}
```

---

## Interview Questions with Model Answers

### Q1: What is the difference between `call()`, `apply()`, and `bind()`?

**Model Answer:**

All three are methods on `Function.prototype` used to explicitly set the `this` context of a function.

- **`call()`** invokes the function immediately, with arguments passed individually as comma-separated values.
- **`apply()`** also invokes the function immediately, but arguments are passed as a single array. The mnemonic "Apply = Array" helps remember this.
- **`bind()`** does NOT invoke the function. It returns a new function with `this` permanently bound. It also supports partial application -- you can pre-fill arguments.

A key difference is that `call` and `apply` are for **immediate invocation** while `bind` is for **deferred invocation**. Also, once `bind()` sets `this`, it cannot be overridden -- not even by another `bind()`, `call()`, or `apply()`.

---

### Q2: Output-based question -- What does this code log?

```js
const obj = {
  name: "Akshay",
  greet: function () {
    console.log(this.name);
  },
};

const greetFn = obj.greet;
greetFn();              // ?
greetFn.call(obj);      // ?

setTimeout(obj.greet, 0);              // ?
setTimeout(obj.greet.bind(obj), 0);    // ?
```

**Model Answer:**

```
greetFn();                          // undefined
// 'greetFn' is a plain function reference. 'this' defaults to global/window.
// window.name is undefined (or "" in some browsers).

greetFn.call(obj);                  // "Akshay"
// call explicitly sets this = obj, so this.name = "Akshay"

setTimeout(obj.greet, 0);          // undefined
// setTimeout receives a reference to the function.
// When it executes, 'this' is window (not obj).

setTimeout(obj.greet.bind(obj), 0); // "Akshay"
// bind locks 'this' to obj, so even when setTimeout calls it, this = obj.
```

---

### Q3: How would you use `apply()` to find the maximum value in an array?

**Model Answer:**

```js
const nums = [10, 5, 25, 3, 18];

// Math.max expects individual arguments, not an array
// apply lets us "spread" the array as individual arguments
const max = Math.max.apply(null, nums);
console.log(max); // 25

// null is used as thisArg because Math.max doesn't use 'this'

// Modern alternative (ES6):
const max2 = Math.max(...nums); // 25
```

This was one of the most common uses of `apply()` before the spread operator was introduced in ES6.

---

### Q4: Can you override `this` in an arrow function using `call`, `apply`, or `bind`?

**Model Answer:**

No. Arrow functions do not have their own `this` binding. They **lexically inherit** `this` from the enclosing scope at the time they are defined. Using `call()`, `apply()`, or `bind()` on an arrow function has no effect on the value of `this` -- it will always use the enclosing scope's `this`. The methods will still invoke the function (in the case of `call`/`apply`) or return a bound function (in the case of `bind`), but `this` will remain unchanged.

```js
const obj = { name: "Akshay" };

const arrow = () => console.log(this);
arrow.call(obj); // Logs the outer 'this', NOT obj
```

---

### Q5: Write a function that uses `bind()` for partial application to create a reusable tax calculator.

**Model Answer:**

```js
function calculatePrice(taxRate, price) {
  return price + price * taxRate;
}

// Create specialized versions using bind for partial application
const withGST = calculatePrice.bind(null, 0.18);       // 18% GST
const withServiceTax = calculatePrice.bind(null, 0.12); // 12% service tax
const noTax = calculatePrice.bind(null, 0);             // 0% tax

console.log(withGST(100));        // 118
console.log(withGST(500));        // 590
console.log(withServiceTax(100)); // 112
console.log(noTax(100));          // 100

// The taxRate is "baked in" via bind, so we only need to pass the price.
// This avoids repeating the tax rate every time.
```

---

## Key Takeaways

- **`call()`** and **`apply()`** invoke the function immediately; `bind()` returns a new function for later use.
- The only difference between `call()` and `apply()` is argument format: individual vs. array. **Mnemonic: Apply = Array**.
- **`bind()`** supports **partial application** -- pre-filling arguments at bind-time.
- Once bound with `bind()`, the `this` context **cannot be overridden** by subsequent `bind()`, `call()`, or `apply()` calls.
- **Arrow functions** completely ignore `call`, `apply`, and `bind` for `this` -- they always use lexical `this`.
- When `thisArg` is `null` or `undefined` in **non-strict mode**, `this` defaults to the global object. In **strict mode**, it stays `null`/`undefined`.
- Primitive values passed as `thisArg` get **auto-boxed** into wrapper objects in non-strict mode.
- **Function borrowing** (using one object's method with another object's data) is one of the most practical uses of `call()` and `apply()`.
- The `new` operator overrides `bind()` -- if a bound function is used as a constructor, the bound `this` is ignored.
- In modern JavaScript, the **spread operator (`...`)** has largely replaced `apply()` for spreading arrays into arguments, but understanding `apply()` remains important for interviews and legacy code.
