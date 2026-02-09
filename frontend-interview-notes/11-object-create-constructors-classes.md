# 11 - Object.create, Constructor Functions & ES6 Classes

## Title & Concept Summary

JavaScript provides three main mechanisms for creating objects with inheritance: **`Object.create()`**, **constructor functions** (the pre-ES6 pattern), and **ES6 classes** (syntactic sugar over constructor functions). Understanding all three is critical for interviews because:

1. **`Object.create()`** is the purest form of prototypal inheritance -- object to object, no constructor involved.
2. **Constructor functions** are the original JS pattern for creating "types" with shared methods via `.prototype`.
3. **ES6 classes** provide familiar syntax (like Java/C++) but are just syntactic sugar over constructor functions and prototypes.

Knowing what happens "under the hood" when you write `class ... extends ...` separates a good candidate from a great one.

---

## Core Concepts

### 1. `Object.create(proto, propertiesObject)`

`Object.create` creates a new object and sets its `[[Prototype]]` to the given `proto` object. It is the most direct way to implement prototypal inheritance.

```
Object.create(proto)
====================

  const parent = { greet() { console.log("Hello"); } };
  const child = Object.create(parent);

  child ──► parent ──► Object.prototype ──► null
            (child.__proto__ === parent)
```

```js
const animal = {
  eats: true,
  walk() {
    console.log(`${this.name} is walking`);
  },
  toString() {
    return `[Animal: ${this.name}]`;
  },
};

const rabbit = Object.create(animal);
rabbit.name = "Rabbit";
rabbit.jumps = true;

console.log(rabbit.eats);   // true  (inherited from animal)
console.log(rabbit.jumps);  // true  (own property)
rabbit.walk();               // "Rabbit is walking" (inherited method, `this` = rabbit)

console.log(Object.getPrototypeOf(rabbit) === animal); // true
```

#### `Object.create` with Property Descriptors

The second argument allows you to define properties with descriptors:

```js
const person = Object.create(
  { species: "human" }, // prototype
  {
    name: {
      value: "Akshay",
      writable: true,
      enumerable: true,
      configurable: true,
    },
    age: {
      value: 30,
      writable: false, // read-only
      enumerable: true,
      configurable: false,
    },
  }
);

console.log(person.name);    // "Akshay"
console.log(person.species); // "human" (from prototype)
person.name = "Vijay";       // works (writable: true)
person.age = 25;             // silently fails in non-strict, TypeError in strict
console.log(person.age);     // 30 (unchanged)
```

#### `Object.create(null)` -- Pure Dictionary

Creates an object with absolutely no prototype. No `toString`, no `hasOwnProperty`, no `constructor` -- a completely clean slate.

```js
const dict = Object.create(null);

dict.key1 = "value1";
dict.key2 = "value2";

console.log(dict.key1);          // "value1"
console.log(dict.toString);      // undefined (no Object.prototype methods)
console.log(dict.hasOwnProperty); // undefined
console.log("key1" in dict);     // true (the `in` operator still works)

// Use case: safe hash maps where keys like "toString" or "constructor"
// won't collide with inherited methods
dict.toString = "my custom value"; // perfectly safe, no collision
```

```
COMPARISON:
===========

  Regular object {}:
    obj ──► Object.prototype ──► null
            (has toString, hasOwnProperty, etc.)

  Object.create(null):
    dict ──► null
             (nothing inherited, completely empty)
```

---

### 2. Constructor Functions (Pre-ES6)

Before ES6 classes, constructor functions were the standard way to create "types" of objects. They are regular functions invoked with `new`.

```js
function Person(name, age) {
  // Own properties (instance-specific)
  this.name = name;
  this.age = age;
}

// Shared methods (on prototype -- shared across ALL instances)
Person.prototype.greet = function () {
  console.log(`Hi, I'm ${this.name} and I'm ${this.age} years old.`);
};

Person.prototype.birthday = function () {
  this.age++;
  console.log(`${this.name} is now ${this.age}!`);
};

const p1 = new Person("Akshay", 30);
const p2 = new Person("Vijay", 25);

p1.greet(); // "Hi, I'm Akshay and I'm 30 years old."
p2.greet(); // "Hi, I'm Vijay and I'm 25 years old."

// Shared methods -- both instances reference the SAME function
console.log(p1.greet === p2.greet); // true (same function on prototype)
```

```
MEMORY LAYOUT:
==============

  p1 { name: "Akshay", age: 30 }
    |
    └──► Person.prototype { greet: fn, birthday: fn, constructor: Person }
                    |
                    └──► Object.prototype { toString, hasOwnProperty, ... }
                                  |
  p2 { name: "Vijay", age: 25 }  └──► null
    |
    └──► Person.prototype (SAME object as above -- shared!)
```

#### Why Methods Should Go on `.prototype` (Not Inside Constructor)

```js
// BAD: Method inside constructor -- each instance gets its OWN copy
function PersonBad(name) {
  this.name = name;
  this.greet = function () {           // NEW function object for EVERY instance
    console.log("Hi, I'm " + this.name);
  };
}

const a = new PersonBad("A");
const b = new PersonBad("B");
console.log(a.greet === b.greet); // false -- two different function objects (wasteful!)

// GOOD: Method on prototype -- shared across all instances
function PersonGood(name) {
  this.name = name;
}
PersonGood.prototype.greet = function () {
  console.log("Hi, I'm " + this.name);
};

const c = new PersonGood("C");
const d = new PersonGood("D");
console.log(c.greet === d.greet); // true -- same function object (memory efficient!)
```

#### Inheritance with Constructor Functions

```js
// Parent constructor
function Animal(name, sound) {
  this.name = name;
  this.sound = sound;
}

Animal.prototype.speak = function () {
  console.log(`${this.name} says ${this.sound}`);
};

// Child constructor
function Dog(name, breed) {
  // Step 1: Call parent constructor to initialize parent properties
  Animal.call(this, name, "Woof");
  this.breed = breed;
}

// Step 2: Set up prototype chain
Dog.prototype = Object.create(Animal.prototype);
// Now: Dog.prototype.__proto__ === Animal.prototype

// Step 3: Fix the constructor property (it now points to Animal)
Dog.prototype.constructor = Dog;

// Step 4: Add child-specific methods
Dog.prototype.fetch = function (item) {
  console.log(`${this.name} fetches the ${item}`);
};

const buddy = new Dog("Buddy", "Golden Retriever");
buddy.speak();      // "Buddy says Woof" (inherited from Animal.prototype)
buddy.fetch("ball"); // "Buddy fetches the ball" (own method on Dog.prototype)

console.log(buddy instanceof Dog);    // true
console.log(buddy instanceof Animal); // true
```

```
PROTOTYPE CHAIN:
================

  buddy { name: "Buddy", sound: "Woof", breed: "Golden Retriever" }
    |
    └──► Dog.prototype { constructor: Dog, fetch: fn }
              |
              └──► Animal.prototype { constructor: Animal, speak: fn }
                        |
                        └──► Object.prototype
                                  |
                                  └──► null
```

---

### 3. ES6 Classes (Syntactic Sugar)

ES6 classes provide a cleaner, more familiar syntax but are fundamentally constructor functions and prototypes under the hood.

```js
class Person {
  // Constructor -- called when `new Person(...)` is invoked
  constructor(name, age) {
    this.name = name;  // own property on instance
    this.age = age;
  }

  // Instance method -- goes to Person.prototype (shared across instances)
  greet() {
    console.log(`Hi, I'm ${this.name}, age ${this.age}`);
  }

  // Static method -- lives on Person itself, NOT on instances
  static create(name) {
    return new Person(name, 0);
  }

  // Getter
  get info() {
    return `${this.name} (${this.age})`;
  }

  // Setter
  set info(value) {
    const [name, age] = value.split(",");
    this.name = name.trim();
    this.age = parseInt(age.trim());
  }
}

const p = new Person("Akshay", 30);
p.greet();          // "Hi, I'm Akshay, age 30"
console.log(p.info); // "Akshay (30)" -- getter
p.info = "Vijay, 25"; // setter
console.log(p.info); // "Vijay (25)"

const baby = Person.create("Baby");
console.log(baby.age); // 0

// Static methods are NOT on instances:
// p.create("test"); // TypeError: p.create is not a function
```

#### Inheritance with `extends` and `super`

```js
class Animal {
  constructor(name, sound) {
    this.name = name;
    this.sound = sound;
  }

  speak() {
    console.log(`${this.name} says ${this.sound}`);
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    // super() MUST be called before using `this` in derived class
    super(name, "Woof"); // calls Animal's constructor
    this.breed = breed;
  }

  fetch(item) {
    console.log(`${this.name} fetches the ${item}`);
  }

  // Override parent method
  speak() {
    super.speak(); // call parent's speak
    console.log(`${this.name} wags tail`);
  }
}

const buddy = new Dog("Buddy", "Golden Retriever");
buddy.speak();
// "Buddy says Woof"     (from super.speak())
// "Buddy wags tail"     (from Dog's speak())
buddy.fetch("ball");    // "Buddy fetches the ball"

console.log(buddy instanceof Dog);    // true
console.log(buddy instanceof Animal); // true
```

#### Private Fields and Methods (`#`)

```js
class BankAccount {
  // Private fields (only accessible inside the class)
  #balance;
  #accountNumber;

  constructor(accountNumber, initialBalance) {
    this.#accountNumber = accountNumber;
    this.#balance = initialBalance;
  }

  // Private method
  #logTransaction(type, amount) {
    console.log(`[${this.#accountNumber}] ${type}: $${amount}`);
  }

  deposit(amount) {
    if (amount <= 0) throw new Error("Amount must be positive");
    this.#balance += amount;
    this.#logTransaction("DEPOSIT", amount);
  }

  withdraw(amount) {
    if (amount > this.#balance) throw new Error("Insufficient funds");
    this.#balance -= amount;
    this.#logTransaction("WITHDRAWAL", amount);
  }

  get balance() {
    return this.#balance;
  }
}

const account = new BankAccount("ACC-001", 1000);
account.deposit(500);     // "[ACC-001] DEPOSIT: $500"
account.withdraw(200);    // "[ACC-001] WITHDRAWAL: $200"
console.log(account.balance); // 1300

// Private fields are truly private:
// console.log(account.#balance);    // SyntaxError
// account.#logTransaction("X", 0);  // SyntaxError
```

#### Static Methods vs Instance Methods

```js
class MathHelper {
  // Static method -- called on the CLASS, not on instances
  static add(a, b) {
    return a + b;
  }

  static multiply(a, b) {
    return a * b;
  }

  // Static field
  static PI = 3.14159;
}

// Called on the class:
console.log(MathHelper.add(2, 3));       // 5
console.log(MathHelper.PI);             // 3.14159

// NOT on instances:
const m = new MathHelper();
// m.add(2, 3);  // TypeError: m.add is not a function
// m.PI;         // undefined
```

```
STATIC vs INSTANCE:
===================

  Class (Person)
    |
    |--- static methods/fields  -->  Live directly on Person
    |                                (Person.create, Person.count)
    |
    |--- .prototype  -->  Instance methods live here
                          (Person.prototype.greet)
                          Shared by all instances via prototype chain

  Instances (p1, p2)
    |
    |--- own properties  -->  name, age (set in constructor)
    |--- __proto__  -->  Points to Person.prototype (instance methods)
```

---

### Why "Classes Are Syntactic Sugar"

ES6 classes compile down to constructor functions and prototype assignments. Here is the proof:

```js
// ES6 Class:
class Person {
  constructor(name) {
    this.name = name;
  }
  greet() {
    console.log("Hi, I'm " + this.name);
  }
  static create(name) {
    return new Person(name);
  }
}

// Equivalent constructor function (what the engine essentially does):
function Person(name) {
  this.name = name;
}
Person.prototype.greet = function () {
  console.log("Hi, I'm " + this.name);
};
Person.create = function (name) {
  return new Person(name);
};

// Both produce identical prototype chains and behavior
```

**However, classes have some differences from plain constructor functions:**

| Feature | Constructor Function | ES6 Class |
|---------|---------------------|-----------|
| Hoisting | Function declaration is hoisted | Class is NOT hoisted (TDZ) |
| `new` required | Can be called without `new` | Must use `new` (throws error otherwise) |
| Strict mode | Not automatic | Always in strict mode |
| `typeof` | `"function"` | `"function"` |
| Enumerable methods | Prototype methods are enumerable | Prototype methods are NOT enumerable |
| Private fields | Not supported | Supported with `#` |

---

### Classes Are NOT Hoisted (Temporal Dead Zone)

```js
// Constructor function -- hoisted, works fine:
const p1 = new PersonFn("Akshay"); // Works!
function PersonFn(name) {
  this.name = name;
}

// Class -- NOT hoisted, TDZ applies:
// const p2 = new PersonClass("Akshay"); // ReferenceError: Cannot access 'PersonClass' before initialization
class PersonClass {
  constructor(name) {
    this.name = name;
  }
}
const p2 = new PersonClass("Akshay"); // Must be after class declaration
```

---

### The `instanceof` Operator

`instanceof` checks whether `Constructor.prototype` exists anywhere in the object's prototype chain.

```js
class Animal {}
class Dog extends Animal {}
class Cat extends Animal {}

const d = new Dog();

console.log(d instanceof Dog);    // true (Dog.prototype is in d's chain)
console.log(d instanceof Animal); // true (Animal.prototype is in d's chain)
console.log(d instanceof Object); // true (Object.prototype is in d's chain)
console.log(d instanceof Cat);    // false

// Under the hood, instanceof roughly does:
function myInstanceof(obj, Constructor) {
  let proto = Object.getPrototypeOf(obj);
  while (proto !== null) {
    if (proto === Constructor.prototype) return true;
    proto = Object.getPrototypeOf(proto);
  }
  return false;
}
```

---

## Code Examples

### Example 1: Object.create vs Constructor vs Class -- Side by Side (Beginner)

```js
// === Approach 1: Object.create ===
const personProto = {
  greet() {
    console.log(`Hi, I'm ${this.name}`);
  },
};

const p1 = Object.create(personProto);
p1.name = "Akshay";
p1.greet(); // "Hi, I'm Akshay"

// === Approach 2: Constructor Function ===
function PersonCF(name) {
  this.name = name;
}
PersonCF.prototype.greet = function () {
  console.log(`Hi, I'm ${this.name}`);
};

const p2 = new PersonCF("Akshay");
p2.greet(); // "Hi, I'm Akshay"

// === Approach 3: ES6 Class ===
class PersonClass {
  constructor(name) {
    this.name = name;
  }
  greet() {
    console.log(`Hi, I'm ${this.name}`);
  }
}

const p3 = new PersonClass("Akshay");
p3.greet(); // "Hi, I'm Akshay"

// All three produce objects with methods on the prototype!
// The key difference is syntax, readability, and some behavioral nuances.
```

### Example 2: Multi-Level Inheritance Chain (Intermediate)

```js
class Shape {
  constructor(color) {
    this.color = color;
  }

  describe() {
    return `A ${this.color} shape`;
  }

  area() {
    throw new Error("area() must be implemented by subclass");
  }
}

class Rectangle extends Shape {
  constructor(color, width, height) {
    super(color);
    this.width = width;
    this.height = height;
  }

  area() {
    return this.width * this.height;
  }

  describe() {
    return `A ${this.color} rectangle (${this.width}x${this.height})`;
  }
}

class Square extends Rectangle {
  constructor(color, side) {
    super(color, side, side); // Rectangle constructor with equal width and height
  }

  describe() {
    return `A ${this.color} square (${this.width}x${this.width})`;
  }
}

const s = new Square("red", 5);
console.log(s.describe()); // "A red square (5x5)"
console.log(s.area());     // 25 (inherited from Rectangle)
console.log(s.color);      // "red" (inherited from Shape via Rectangle)

console.log(s instanceof Square);    // true
console.log(s instanceof Rectangle); // true
console.log(s instanceof Shape);     // true
```

### Example 3: Mixins Pattern -- Multiple Inheritance Alternative (Intermediate)

JavaScript does not support multiple inheritance, but you can use **mixins**:

```js
// Mixin 1: Serializable
const Serializable = {
  serialize() {
    return JSON.stringify(this);
  },
  deserialize(json) {
    return Object.assign(this, JSON.parse(json));
  },
};

// Mixin 2: EventEmitter
const EventEmitter = {
  _events: null,
  on(event, handler) {
    if (!this._events) this._events = {};
    if (!this._events[event]) this._events[event] = [];
    this._events[event].push(handler);
  },
  emit(event, data) {
    if (this._events && this._events[event]) {
      this._events[event].forEach((handler) => handler(data));
    }
  },
};

// Apply mixins to a class
class User {
  constructor(name) {
    this.name = name;
  }
}

// Copy mixin methods onto User.prototype
Object.assign(User.prototype, Serializable, EventEmitter);

const user = new User("Akshay");
console.log(user.serialize()); // '{"name":"Akshay"}'

user.on("login", (data) => console.log(`${data.name} logged in`));
user.emit("login", { name: "Akshay" }); // "Akshay logged in"
```

### Example 4: Tricky -- Class Fields vs Prototype Methods (Advanced)

```js
class Example {
  // Class field with arrow function -- creates a NEW function per instance
  arrowMethod = () => {
    console.log("Arrow:", this.constructor.name);
  };

  // Regular method -- shared on prototype
  regularMethod() {
    console.log("Regular:", this.constructor.name);
  }
}

const e1 = new Example();
const e2 = new Example();

// Arrow method is on the INSTANCE (own property), not on the prototype
console.log(e1.hasOwnProperty("arrowMethod"));  // true
console.log(e1.hasOwnProperty("regularMethod")); // false (it's on prototype)

// Arrow methods are different function objects per instance
console.log(e1.arrowMethod === e2.arrowMethod);   // false (different instances)
console.log(e1.regularMethod === e2.regularMethod); // true (same -- shared on prototype)

// BUT arrow methods preserve `this` when extracted:
const extractedArrow = e1.arrowMethod;
extractedArrow(); // "Arrow: Example" -- `this` is preserved!

const extractedRegular = e1.regularMethod;
extractedRegular(); // TypeError or "Regular: undefined" -- `this` is lost!
```

### Example 5: Tricky -- `super` Behavior in Methods (Advanced)

```js
class Parent {
  constructor() {
    this.type = "parent";
  }

  identify() {
    return `I am a ${this.type}`;
  }
}

class Child extends Parent {
  constructor() {
    super();
    this.type = "child"; // Overwrites the property set in parent constructor
  }

  identify() {
    // super.identify() calls Parent.prototype.identify, but with `this` = child instance
    const parentResult = super.identify();
    return `${parentResult}, specifically a child`;
  }
}

const c = new Child();
console.log(c.identify());
// "I am a child, specifically a child"
//
// Why "child" and not "parent"?
// Because super() in constructor runs Parent's constructor which sets this.type = "parent"
// Then Child's constructor sets this.type = "child" (overwritten!)
// When super.identify() runs, `this` is still the child instance, so this.type = "child"
```

### Example 6: Cannot Call Class Without `new` (Gotcha)

```js
class Foo {
  constructor() {
    this.x = 10;
  }
}

// const f = Foo(); // TypeError: Class constructor Foo cannot be invoked without 'new'
const f = new Foo(); // Correct

// Constructor functions CAN be called without `new` (which is usually a bug):
function Bar() {
  this.x = 10;
}

Bar(); // No error! But `this` = window in non-strict mode, so window.x = 10 (pollution!)
```

---

## Edge Cases & Gotchas

1. **`super()` must be called before `this` in derived constructors**: If you extend a class and forget to call `super()`, accessing `this` will throw a `ReferenceError`.
   ```js
   class Child extends Parent {
     constructor() {
       // this.x = 5; // ReferenceError: Must call super constructor before accessing 'this'
       super();
       this.x = 5; // OK
     }
   }
   ```

2. **Classes are in strict mode by default**: All code inside a class body runs in strict mode, even if you do not write `"use strict"`.

3. **Constructor functions can be called without `new`**: This is a common source of bugs. Classes enforce `new`, which is one advantage of the `class` syntax.

4. **Replacing `.prototype` breaks `instanceof`**: If you replace `Constructor.prototype` after creating instances, the old instances will fail `instanceof` checks.

5. **`Object.create(null)` objects break many utilities**: They have no `toString`, `hasOwnProperty`, or `valueOf`. Utility functions that rely on these will throw errors.

6. **Private fields (`#`) are truly private**: Unlike conventions like `_private`, `#private` fields cannot be accessed from outside the class, not even by subclasses.
   ```js
   class Parent {
     #secret = "hidden";
   }
   class Child extends Parent {
     reveal() {
       // return this.#secret; // SyntaxError: Private field '#secret' must be declared in an enclosing class
     }
   }
   ```

7. **Class expressions exist** (rarely used but valid):
   ```js
   const MyClass = class NamedClass {
     constructor() { this.x = 1; }
   };
   const obj = new MyClass(); // OK
   // const obj2 = new NamedClass(); // ReferenceError (name only available inside class body)
   ```

8. **Method enumeration differs**: Constructor function prototype methods are enumerable; class methods are NOT enumerable (they do not show up in `for...in` or `Object.keys`).

---

## Interview Questions with Model Answers

### Q1: What is the difference between `Object.create()`, constructor functions, and ES6 classes?

**Model Answer:**

All three are ways to create objects with prototype-based inheritance, but they differ in syntax and behavior:

- **`Object.create(proto)`**: The most fundamental approach. Creates a new object with the specified prototype. No constructor function is involved. Best for simple object-to-object delegation.

- **Constructor functions**: The pre-ES6 pattern. Regular functions invoked with `new`. Instance properties are set with `this.prop = value` inside the function, and shared methods go on `Constructor.prototype`. Can accidentally be called without `new`.

- **ES6 classes**: Syntactic sugar over constructor functions. Provide a cleaner, more readable syntax with `constructor()`, `extends`, `super`, `static`, `#private`, getters/setters. They enforce `new` (cannot be called without it), run in strict mode, and methods are non-enumerable.

Under the hood, classes produce the same prototype chain structure as constructor functions. The key advantage of classes is readability, built-in strict mode enforcement, and native support for inheritance via `extends`/`super`.

### Q2: What does `Object.create(null)` do and when would you use it?

**Model Answer:**

`Object.create(null)` creates an object with absolutely no prototype -- it does not inherit from `Object.prototype`. This means it has no `toString`, `hasOwnProperty`, `valueOf`, or any other inherited methods.

Use cases:
- **Safe dictionaries/maps**: When you need an object to serve purely as a key-value store and want to avoid collisions with inherited properties. For example, if a key is `"toString"` or `"constructor"`, a normal object would shadow the inherited method, but an `Object.create(null)` object has no such methods to collide with.
- **Configuration objects**: Where you want absolute control over what properties exist.

Caveat: Many utility functions and libraries expect objects to have `Object.prototype` methods, so `Object.create(null)` objects can break things like `JSON.stringify` relying on `.toJSON`, or template literals calling `.toString`.

### Q3: Why should methods be placed on the prototype rather than inside the constructor?

**Model Answer:**

When methods are defined inside the constructor, every instance gets its **own copy** of that function, consuming more memory. When methods are on the prototype, all instances share a **single copy** of the function via the prototype chain.

```js
// Bad: 1000 instances = 1000 copies of greet
function Bad(name) {
  this.name = name;
  this.greet = function() { console.log(this.name); };
}

// Good: 1000 instances = 1 shared copy of greet
function Good(name) {
  this.name = name;
}
Good.prototype.greet = function() { console.log(this.name); };
```

The only exception is when you intentionally want each instance to have its own function -- for example, arrow function class fields that preserve `this` binding for use as callbacks.

### Q4: Explain `extends` and `super` in ES6 classes.

**Model Answer:**

- **`extends`** sets up the prototype chain so that the child class's prototype inherits from the parent class's prototype. It also makes the child constructor's `[[Prototype]]` point to the parent constructor (enabling static method inheritance).

- **`super`** has two uses:
  1. **In the constructor**: `super(args)` calls the parent class's constructor. It **must** be called before using `this` in a derived class constructor.
  2. **In methods**: `super.methodName()` calls the parent class's method. This enables calling overridden methods from the parent.

```js
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound`; }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);       // calls Animal's constructor
    this.breed = breed;
  }
  speak() {
    return super.speak() + " -- Woof!"; // calls Animal's speak()
  }
}
```

### Q5: How does `instanceof` work internally?

**Model Answer:**

`instanceof` checks whether the `prototype` property of the right-hand constructor exists anywhere in the prototype chain of the left-hand object.

```js
obj instanceof Constructor
```

This roughly translates to:

```js
function instanceof(obj, Constructor) {
  let proto = Object.getPrototypeOf(obj);
  while (proto !== null) {
    if (proto === Constructor.prototype) return true;
    proto = Object.getPrototypeOf(proto);
  }
  return false;
}
```

Because it walks the chain, `[] instanceof Array` is `true` AND `[] instanceof Object` is also `true` (since `Array.prototype.__proto__ === Object.prototype`).

It can be tricked by modifying the prototype chain after instantiation, and it does not work across different realms (e.g., iframes) since each realm has its own `Array.prototype`.

---

## Key Takeaways

- **`Object.create(proto)`** is the purest form of prototypal inheritance -- it directly links one object to another as its prototype.
- **`Object.create(null)`** creates a prototype-less object, useful for clean dictionaries.
- **Constructor functions** use `new`, set properties via `this`, and share methods via `.prototype`.
- **Methods on `.prototype` are shared** across all instances (memory efficient); methods inside the constructor are duplicated per instance.
- **ES6 classes are syntactic sugar** over constructor functions. Under the hood, they produce the same prototype chains.
- **Classes are NOT hoisted** -- they exist in a Temporal Dead Zone (TDZ) like `let`/`const`.
- Classes run in **strict mode** by default and **require `new`** to invoke.
- **`extends`** sets up prototype chain inheritance; **`super()`** calls the parent constructor and must come before `this` in derived constructors.
- **`super.method()`** in a method calls the parent's version of that method.
- **Private fields (`#`)** are truly private and cannot be accessed outside the class or by subclasses.
- **Static methods** live on the class itself, not on instances.
- **`instanceof`** walks the prototype chain to check if `Constructor.prototype` exists in the chain.
- **Class fields with arrow functions** (`method = () => {}`) create per-instance functions that preserve `this`, useful for callbacks but less memory efficient.
