# 10 - The `this` Keyword -- Complete Deep Dive

## Title & Concept Summary

The `this` keyword in JavaScript is one of the most confusing and most frequently asked topics in interviews. Unlike most languages where `this` always refers to the current instance, in JavaScript **`this` is NOT fixed** -- its value is determined entirely by **how and where a function is called** (the call-site), not where it is defined.

Understanding `this` requires knowing the four binding rules (in order of precedence), how arrow functions behave differently, and the many edge cases that trip up developers in interviews.

---

## Core Concepts

### The Four Rules of `this` (Ordered by Precedence)

```
PRECEDENCE ORDER (highest to lowest):
======================================

  1. new binding          -->  this = newly created object
  2. Explicit binding     -->  this = object passed to call/apply/bind
  3. Implicit binding     -->  this = object before the dot (method call)
  4. Default binding      -->  this = window (non-strict) / undefined (strict)

  Special: Arrow functions do NOT follow these rules.
           They INHERIT `this` from enclosing lexical scope.
```

---

### Rule 1: `new` Binding (Highest Precedence)

When a function is invoked with the `new` keyword, `this` inside that function refers to the newly created object.

```js
function Person(name) {
  // `this` = the newly created object
  this.name = name;
  this.greet = function () {
    console.log("Hi, I'm " + this.name);
  };
}

const p = new Person("Akshay");
p.greet(); // "Hi, I'm Akshay" -- `this` inside Person was the new object `p`
```

```
HOW `new` SETS `this`:
======================

  const p = new Person("Akshay");

  Internally:
  1. const obj = {};                            // new empty object
  2. obj.__proto__ = Person.prototype;          // link prototype
  3. Person.call(obj, "Akshay");                // `this` = obj
  4. return obj;                                // return the object
```

---

### Rule 2: Explicit Binding (`call`, `apply`, `bind`)

You can explicitly set `this` using `call()`, `apply()`, or `bind()`.

#### `call(thisArg, arg1, arg2, ...)`
Calls the function immediately with `this` set to `thisArg`. Arguments are passed individually.

```js
function greet(greeting, punctuation) {
  console.log(`${greeting}, I'm ${this.name}${punctuation}`);
}

const person = { name: "Akshay" };

greet.call(person, "Hello", "!"); // "Hello, I'm Akshay!"
// `this` = person (explicitly set)
```

#### `apply(thisArg, [argsArray])`
Same as `call`, but arguments are passed as an array.

```js
greet.apply(person, ["Hey", "!!"]); // "Hey, I'm Akshay!!"
```

**Mnemonic**: **A**pply takes an **A**rray; **C**all takes **C**omma-separated args.

#### `bind(thisArg, arg1, arg2, ...)`
Returns a **new function** with `this` permanently bound. Does NOT call the function immediately.

```js
const boundGreet = greet.bind(person, "Hi");
boundGreet(".");  // "Hi, I'm Akshay."
boundGreet("?");  // "Hi, I'm Akshay?"
// `this` is always `person`, no matter how boundGreet is called
```

**Important**: `bind` creates a hard binding that cannot be overridden by implicit binding:

```js
const obj = {
  name: "Other",
  greet: boundGreet,
};
obj.greet("!"); // "Hi, I'm Akshay!" -- NOT "Other"! bind takes precedence over implicit binding
```

---

### Rule 3: Implicit Binding (Method Call)

When a function is called as a method of an object (i.e., with a dot notation), `this` is the object **before the dot**.

```js
const person = {
  name: "Akshay",
  greet() {
    console.log("Hi, I'm " + this.name);
  },
};

person.greet(); // "Hi, I'm Akshay"  -- `this` = person (object before the dot)
```

**Nested objects** -- only the immediate (last) object before the dot matters:

```js
const company = {
  name: "TechCorp",
  department: {
    name: "Engineering",
    getName() {
      return this.name;
    },
  },
};

console.log(company.department.getName()); // "Engineering" (NOT "TechCorp")
// `this` = company.department (the immediate object before .getName())
```

---

### Rule 4: Default Binding (Lowest Precedence)

When a function is called as a plain function (no dot, no `new`, no `call`/`apply`/`bind`):

```js
function showThis() {
  console.log(this);
}

// Non-strict mode:
showThis(); // window (global object in browsers) / global (in Node.js)

// Strict mode:
"use strict";
function showThisStrict() {
  console.log(this);
}
showThisStrict(); // undefined
```

---

### Arrow Functions -- The Exception to All Rules

Arrow functions do **NOT** have their own `this`. They **inherit** `this` from the **enclosing lexical scope** at the time they are defined. This cannot be overridden by `call`, `apply`, `bind`, or `new`.

```
ARROW FUNCTION `this` RULE:
============================

  Arrow functions look OUTWARD to the enclosing scope
  to determine `this`. They do NOT create their own `this`.

  Regular function: `this` is determined by CALL-SITE
  Arrow function:   `this` is determined by DEFINITION-SITE (enclosing scope)
```

```js
const obj = {
  name: "Akshay",

  // MISTAKE: Arrow function as method
  greetArrow: () => {
    console.log(this.name);
  },

  // CORRECT: Regular method with inner arrow function
  greetCorrect() {
    const inner = () => {
      console.log(this.name);
      // Arrow fn inherits `this` from greetCorrect
    };
    inner();
  },
};

obj.greetArrow();   // undefined!
// Arrow function's `this` is the enclosing scope at DEFINITION TIME
// The enclosing scope is the module/global scope, NOT obj
// In global scope: this.name = undefined

obj.greetCorrect(); // "Akshay"
// greetCorrect is called with implicit binding (this = obj)
// The inner arrow function inherits this = obj from greetCorrect
```

**Arrow functions cannot be overridden:**

```js
const arrowFn = () => {
  console.log(this);
};

arrowFn.call({ name: "test" });   // window (call has no effect)
arrowFn.apply({ name: "test" });  // window (apply has no effect)
const bound = arrowFn.bind({ name: "test" });
bound();                           // window (bind has no effect)
// new arrowFn();                  // TypeError: arrowFn is not a constructor
```

---

### `this` in Different Contexts -- Complete Reference Table

```
CONTEXT                          | this VALUE                    | EXAMPLE
=================================|===============================|=============================
Global scope (non-strict)        | window / globalThis           | console.log(this)
Global scope (strict)            | window / globalThis           | (same in global scope)
Regular function (non-strict)    | window / globalThis           | function f() { this }; f()
Regular function (strict)        | undefined                     | "use strict"; f()
Method call                      | Object before the dot         | obj.method()  -> this = obj
new Constructor()                | The newly created object      | new Foo()     -> this = {}
call / apply                     | The specified thisArg          | fn.call(obj)  -> this = obj
bind                             | Permanently bound thisArg     | fn.bind(obj)
Arrow function                   | Inherited from enclosing scope| Lexical this (cannot change)
Event handler (DOM)              | The DOM element               | btn.onclick = function() {}
Event handler (arrow)            | Enclosing scope (NOT element) | btn.onclick = () => {}
setTimeout (regular)             | window (non-strict)           | setTimeout(function() {}, 0)
setTimeout (strict)              | undefined                     | setTimeout in strict mode
setTimeout (arrow)               | Enclosing scope's `this`      | setTimeout(() => {}, 0)
Class method                     | The instance                  | class Foo { bar() { this } }
Class static method              | The class itself               | class Foo { static bar() {} }
```

---

### `this` in Event Handlers

```js
const button = document.getElementById("myBtn");

// Regular function: `this` = the DOM element the handler is attached to
button.addEventListener("click", function () {
  console.log(this);            // <button id="myBtn">...</button>
  console.log(this.textContent); // the button's text
});

// Arrow function: `this` = enclosing scope (probably window/module)
button.addEventListener("click", () => {
  console.log(this); // window (NOT the button!)
});
```

---

### `this` in `setTimeout` and `setInterval`

```js
const obj = {
  name: "Akshay",

  // Problem: regular function in setTimeout -- `this` = window
  delayedGreetBroken() {
    setTimeout(function () {
      console.log("Hello, " + this.name); // undefined! (this = window)
    }, 1000);
  },

  // Fix 1: Arrow function (inherits `this` from delayedGreet)
  delayedGreetArrow() {
    setTimeout(() => {
      console.log("Hello, " + this.name); // "Akshay" (this = obj)
    }, 1000);
  },

  // Fix 2: bind
  delayedGreetBind() {
    setTimeout(
      function () {
        console.log("Hello, " + this.name); // "Akshay"
      }.bind(this),
      1000
    );
  },

  // Fix 3: Save reference (old pattern, pre-ES6)
  delayedGreetSelf() {
    const self = this; // capture `this`
    setTimeout(function () {
      console.log("Hello, " + self.name); // "Akshay"
    }, 1000);
  },
};
```

---

### Common Gotcha: Losing `this` When Extracting Methods

This is one of the most common bugs and interview questions:

```js
const obj = {
  name: "Akshay",
  greet() {
    console.log("Hello, " + this.name);
  },
};

obj.greet(); // "Hello, Akshay" -- implicit binding, this = obj

// Extract method into a variable:
const fn = obj.greet;
fn(); // "Hello, undefined" (non-strict) or TypeError (strict)
// `fn` is a plain function call -- default binding applies
// `this` = window, and window.name is undefined (or empty string)
```

```
WHY THIS HAPPENS:
=================

  obj.greet()   -->  Implicit binding.  this = obj.       WORKS.
  const fn = obj.greet;
  fn()          -->  Default binding.   this = window.    BROKEN.

  When you assign a method to a variable, you get a REFERENCE to the
  function itself -- the binding to `obj` is LOST.
```

**Fixes:**

```js
// Fix 1: bind
const fn1 = obj.greet.bind(obj);
fn1(); // "Hello, Akshay"

// Fix 2: Wrapper arrow function
const fn2 = () => obj.greet();
fn2(); // "Hello, Akshay"

// Fix 3: In a class, use arrow function class field
class Person {
  name = "Akshay";
  // Arrow function as class field -- `this` is always the instance
  greet = () => {
    console.log("Hello, " + this.name);
  };
}
const p = new Person();
const fn3 = p.greet;
fn3(); // "Hello, Akshay" -- works! Arrow function preserves `this`
```

---

### `this` in Classes

```js
class Person {
  constructor(name) {
    this.name = name; // `this` = the new instance
  }

  greet() {
    console.log("Hi, I'm " + this.name); // `this` = the instance
  }

  static species() {
    console.log(this); // `this` = the class itself (Person), not an instance
    return "Homo sapiens";
  }
}

const p = new Person("Akshay");
p.greet();        // "Hi, I'm Akshay"
Person.species(); // logs: [class Person], returns "Homo sapiens"
```

---

## Code Examples

### Example 1: All Four Rules in Action (Beginner)

```js
function identify() {
  return this.name;
}

const person1 = { name: "Akshay", identify };
const person2 = { name: "Vijay", identify };

// Rule 3: Implicit binding
console.log(person1.identify()); // "Akshay" (this = person1)
console.log(person2.identify()); // "Vijay"  (this = person2)

// Rule 2: Explicit binding
console.log(identify.call(person1));  // "Akshay" (this = person1)
console.log(identify.apply(person2)); // "Vijay"  (this = person2)

// Rule 4: Default binding
const fn = person1.identify;
console.log(fn()); // undefined (non-strict) -- this = window, window.name is typically ""

// Rule 1: new binding
function PersonConstructor() {
  this.name = "NewPerson";
}
const p = new PersonConstructor();
console.log(p.name); // "NewPerson" (this = newly created object p)
```

### Example 2: Explicit Binding Precedence Over Implicit (Intermediate)

```js
function greet() {
  console.log("Hello, " + this.name);
}

const alice = { name: "Alice", greet };
const bob = { name: "Bob", greet };

// Implicit binding:
alice.greet(); // "Hello, Alice"

// Explicit binding overrides implicit:
alice.greet.call(bob); // "Hello, Bob" (explicit wins over implicit)
```

### Example 3: `new` Binding Overrides Explicit (Intermediate)

```js
function Foo(name) {
  this.name = name;
}

const boundFoo = Foo.bind({ name: "Ignored" });

// Even though Foo is bound to {name: "Ignored"}, `new` takes precedence:
const obj = new boundFoo("Akshay");
console.log(obj.name); // "Akshay" (new binding wins over explicit binding)
```

### Example 4: Method Extraction in Callbacks (Common Interview Bug)

```js
class Timer {
  constructor() {
    this.seconds = 0;
  }

  start() {
    // BUG: passing this.tick loses `this`
    // setInterval(this.tick, 1000);

    // FIX 1: Arrow function wrapper
    setInterval(() => this.tick(), 1000);

    // FIX 2: Bind in constructor
    // this.tick = this.tick.bind(this);
    // setInterval(this.tick, 1000);
  }

  tick() {
    this.seconds++;
    console.log(this.seconds);
  }
}

const t = new Timer();
t.start(); // 1, 2, 3, 4, ... (correctly increments)
```

### Example 5: Tricky `this` Output Questions (Advanced)

```js
// Question 1:
var name = "Global";

const obj = {
  name: "Obj",
  getName: function () {
    return this.name;
  },
};

console.log(obj.getName());            // "Obj"         -- implicit binding
console.log(obj.getName.call(this));   // "Global"      -- explicit binding to global this
const fn = obj.getName;
console.log(fn());                      // "Global"      -- default binding (non-strict)
```

```js
// Question 2:
const a = {
  name: "A",
  say() {
    console.log(this.name);
  },
};

const b = {
  name: "B",
  say: a.say, // reference to the same function
};

a.say();  // "A" -- implicit binding, `this` = a
b.say();  // "B" -- implicit binding, `this` = b

const say = a.say;
say();    // undefined -- default binding, `this` = window (non-strict)
```

```js
// Question 3: Nested arrow function
const user = {
  name: "Akshay",
  greet() {
    const inner = () => {
      const deepInner = () => {
        console.log("Hi, " + this.name);
      };
      deepInner();
    };
    inner();
  },
};

user.greet(); // "Hi, Akshay"
// greet() is called with implicit binding: this = user
// inner (arrow) inherits this from greet: this = user
// deepInner (arrow) inherits this from inner: this = user
// Arrow functions chain lexical `this` all the way up to the nearest regular function
```

```js
// Question 4: call/apply on arrow functions
const arrowFn = () => {
  console.log(this);
};

arrowFn();                          // window/global
arrowFn.call({ name: "test" });     // window/global (call has NO effect on arrow)
arrowFn.apply({ name: "test" });    // window/global (apply has NO effect on arrow)
const bound = arrowFn.bind({ name: "test" });
bound();                            // window/global (bind has NO effect on arrow)
```

```js
// Question 5: Method shorthand vs arrow in object literal
var name = "Window";

const obj1 = {
  name: "Obj1",
  regular: function () {
    console.log(this.name);
  },
  shorthand() {
    console.log(this.name);
  },
  arrow: () => {
    console.log(this.name);
  },
};

obj1.regular();   // "Obj1"   -- implicit binding
obj1.shorthand(); // "Obj1"   -- implicit binding
obj1.arrow();     // "Window" -- arrow inherits from enclosing scope (global/module)
```

```js
// Question 6: Chained method calls
const calculator = {
  value: 0,
  add(n) {
    this.value += n;
    return this; // allows chaining
  },
  subtract(n) {
    this.value -= n;
    return this;
  },
  getResult() {
    return this.value;
  },
};

console.log(calculator.add(10).subtract(3).add(5).getResult()); // 12
// Each method returns `this` (the calculator object), so chaining works
```

```js
// Question 7: setTimeout inside a method
const obj2 = {
  name: "Akshay",
  greet() {
    console.log("1:", this.name); // "Akshay" -- implicit binding

    setTimeout(function () {
      console.log("2:", this.name); // undefined -- default binding (setTimeout callback)
    }, 0);

    setTimeout(() => {
      console.log("3:", this.name); // "Akshay" -- arrow inherits from greet's `this`
    }, 0);
  },
};

obj2.greet();
// Output:
// 1: Akshay
// 2: undefined (or "" depending on environment)
// 3: Akshay
```

```js
// Question 8: IIFE and this
var name = "Global";
const obj3 = {
  name: "Obj3",
  method() {
    (function () {
      console.log(this.name); // "Global" -- IIFE is a plain function call (default binding)
    })();

    (() => {
      console.log(this.name); // "Obj3" -- arrow IIFE inherits from method's `this`
    })();
  },
};
obj3.method();
```

```js
// Question 9: Tricky constructor return
function MyClass() {
  this.name = "MyClass";
  return {
    name: "Overridden",
    getName: () => {
      return this.name;
    },
  };
}

const instance = new MyClass();
console.log(instance.name);       // "Overridden" -- returned object's own property
console.log(instance.getName());  // "MyClass" -- arrow fn's `this` was set during
// construction to the `new` object, and arrow fn preserves that lexical `this`
// The arrow function was created inside the constructor where `this` was the new object
// (before the return overrode it), so it captures that object's `this`
```

```js
// Question 10: Multiple bind calls
function sayName() {
  console.log(this.name);
}

const bound1 = sayName.bind({ name: "First" });
const bound2 = bound1.bind({ name: "Second" });

bound1(); // "First"
bound2(); // "First" -- bind only works ONCE! Second bind is ignored.
// Once a function is bound, calling bind again does NOT override the first bind.
```

---

## Edge Cases & Gotchas

1. **`this` in global scope**: In the browser global scope, `this` is `window` regardless of strict mode. Strict mode only affects `this` inside functions.

2. **`var` vs `let`/`const` and `this`**:
   ```js
   var a = 10;    // window.a = 10 (added to global object)
   let b = 20;    // NOT on window (block-scoped)
   const c = 30;  // NOT on window (block-scoped)

   function test() {
     console.log(this.a); // 10 (non-strict)
     console.log(this.b); // undefined!
     console.log(this.c); // undefined!
   }
   test();
   ```

3. **`bind` only works once**: Calling `bind` on an already-bound function does NOT change `this`.

4. **Arrow functions cannot be constructors**: `new (() => {})` throws `TypeError`.

5. **`this` in `forEach`/`map`/`filter`**: These methods accept an optional `thisArg` parameter:
   ```js
   const obj = { multiplier: 3 };
   const result = [1, 2, 3].map(function (n) {
     return n * this.multiplier;
   }, obj); // Second argument sets `this` for the callback
   console.log(result); // [3, 6, 9]
   ```

6. **Method assignment loses `this`**: Any time you extract a method from an object and call it standalone, implicit binding is lost.

7. **`this` inside `eval()`**: In non-strict mode, `eval` inherits the `this` of its enclosing context. In strict mode, `eval` has its own scope but `this` still comes from the enclosing context.

8. **Nullish `thisArg`**: When you pass `null` or `undefined` to `call`/`apply`/`bind`, in non-strict mode `this` defaults to `window`. In strict mode, `this` will actually be `null`/`undefined`.
   ```js
   function showThis() { console.log(this); }
   showThis.call(null);      // window (non-strict) / null (strict)
   showThis.call(undefined); // window (non-strict) / undefined (strict)
   ```

---

## Interview Questions with Model Answers

### Q1: What is `this` in JavaScript and how is it determined?

**Model Answer:**

`this` is a keyword that refers to the context in which a function is executed. Unlike most languages, `this` in JavaScript is NOT fixed at definition time -- it is determined at **call time** based on how the function is invoked.

There are four rules (in order of precedence):
1. **`new` binding**: `this` = newly created object
2. **Explicit binding** (`call`/`apply`/`bind`): `this` = specified object
3. **Implicit binding** (method call): `this` = object before the dot
4. **Default binding** (plain function call): `this` = `window` (non-strict) or `undefined` (strict)

Arrow functions are the exception: they do not have their own `this` and instead inherit it from the enclosing lexical scope.

### Q2: How do `call`, `apply`, and `bind` differ?

**Model Answer:**

All three are used to explicitly set the `this` context of a function:

- **`call(thisArg, arg1, arg2, ...)`**: Invokes the function immediately with `this` set to `thisArg`. Arguments are passed individually (comma-separated).
- **`apply(thisArg, [arg1, arg2, ...])`**: Same as `call`, but arguments are passed as an array.
- **`bind(thisArg, arg1, arg2, ...)`**: Does NOT invoke the function. Returns a new function with `this` permanently bound to `thisArg`. Can also partially apply arguments (partial application / currying).

Key differences:
- `call` and `apply` execute immediately; `bind` returns a new function for later execution.
- `bind` creates a hard binding that cannot be overridden (except by `new`).
- A function bound with `bind` cannot be re-bound with another `bind` call.

### Q3: Why do arrow functions behave differently with `this`?

**Model Answer:**

Arrow functions were introduced in ES6 specifically to solve the common problem of losing `this` context in callbacks and nested functions. They do NOT create their own `this` binding. Instead, they capture `this` from the enclosing lexical scope at the time they are defined.

This means:
- `call`, `apply`, and `bind` have **no effect** on arrow functions' `this`
- Arrow functions **cannot** be used as constructors (no `new`)
- Arrow functions are ideal for callbacks, event handlers (when you want the outer `this`), and `setTimeout`/`setInterval`
- Arrow functions should NOT be used as object methods (they will not bind to the object)

```js
const obj = {
  name: "Akshay",
  // BAD: arrow function as method -- `this` is NOT obj
  bad: () => console.log(this.name),    // undefined
  // GOOD: regular method with arrow callback -- `this` IS obj
  good() {
    setTimeout(() => console.log(this.name), 100); // "Akshay"
  },
};
```

### Q4: What is the output of this code and why?

```js
const obj = {
  name: "Akshay",
  greet() { console.log(this.name); },
};
const greet = obj.greet;
greet();
```

**Model Answer:**

The output is `undefined` (in non-strict mode, or `TypeError` in strict mode).

When we do `const greet = obj.greet`, we are assigning the **function reference** to the variable `greet`. The binding to `obj` is lost. When we call `greet()`, it is a plain function call with no object context, so the default binding rule applies: `this` = `window` (non-strict) or `undefined` (strict). Since `window.name` is typically `undefined` or an empty string, we get `undefined`.

To fix this, we can use `const greet = obj.greet.bind(obj)` or call it as `obj.greet()`.

### Q5: Implement `Function.prototype.myBind` (polyfill for `bind`).

**Model Answer:**

```js
Function.prototype.myBind = function (context, ...boundArgs) {
  // `this` here is the function that myBind is called on
  const fn = this;

  return function (...callArgs) {
    // Combine pre-bound args with new args
    return fn.apply(context, [...boundArgs, ...callArgs]);
  };
};

// Usage:
function greet(greeting, name) {
  console.log(`${greeting}, ${name}! I am ${this.role}.`);
}

const boundGreet = greet.myBind({ role: "developer" }, "Hello");
boundGreet("Akshay"); // "Hello, Akshay! I am developer."
```

A more complete polyfill also handles the `new` edge case (where `new` should override the bound `this`), but this version covers the essential functionality tested in most interviews.

---

## Key Takeaways

- **`this` is determined at call time**, not definition time. The call-site decides the value of `this`.
- **Four rules** in order of precedence: `new` > explicit (`call`/`apply`/`bind`) > implicit (dot notation) > default (`window`/`undefined`).
- **Arrow functions** do NOT have their own `this` -- they inherit from the enclosing lexical scope. This makes them ideal for callbacks but problematic as standalone methods.
- **Losing `this`** is the #1 gotcha: extracting a method from an object and calling it standalone breaks implicit binding. Fix with `bind`, arrow functions, or class fields.
- **`bind` only works once**: Re-binding a bound function has no effect.
- **`call` vs `apply`**: `call` takes individual args; `apply` takes an array. (Mnemonic: **A**pply = **A**rray)
- In **non-strict mode**, default `this` is `window`; in **strict mode**, it is `undefined`.
- **`var`** declarations are added to `window`; **`let`/`const`** are not. This affects `this.variableName` in global scope.
- In **event handlers**, `this` is the DOM element (with regular functions) or the enclosing scope (with arrow functions).
- **`setTimeout`/`setInterval`** callbacks use default binding unless you use arrow functions or `bind`.
- **`new` overrides everything** -- even explicit binding with `bind`.
