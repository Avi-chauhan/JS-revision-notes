# 09 - Prototypal Inheritance in JavaScript

## Title & Concept Summary

JavaScript does **not** use classical inheritance (like Java, C++, or C#). Instead, it uses **prototypal inheritance**, where objects inherit directly from other objects. Every object in JavaScript has a hidden internal link called `[[Prototype]]` that points to another object — its **prototype**. When you try to access a property on an object, JavaScript first looks on the object itself; if it doesn't find it there, it walks up the prototype chain until it either finds the property or reaches `null` (the end of the chain).

This is one of the most fundamental and frequently-asked topics in JavaScript interviews. Understanding prototypal inheritance is the key to understanding how `new`, `class`, `extends`, `Object.create`, and the entire object system works under the hood.

---

## Core Concepts

### 1. Everything Is an Object (Almost)

In JavaScript, almost everything is an object — arrays, functions, dates, regex, and of course plain objects. Each of these has a `[[Prototype]]` internal slot that forms the prototype chain.

Primitives (`string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`) are **not** objects, but when you access a property on them (e.g., `"hello".toUpperCase()`), JavaScript temporarily wraps them in their corresponding wrapper object (`String`, `Number`, etc.), which has a prototype.

### 2. The `[[Prototype]]` Internal Slot

Every object has a hidden `[[Prototype]]` property. You can access it in two ways:

- **`__proto__`** (deprecated but widely supported — the "dunder proto")
- **`Object.getPrototypeOf(obj)`** (the standard, recommended way)

```js
const obj = {};
console.log(obj.__proto__ === Object.prototype);           // true
console.log(Object.getPrototypeOf(obj) === Object.prototype); // true
```

### 3. The Prototype Chain — ASCII Diagram

When you access a property on an object, JavaScript performs a **prototype chain lookup**:

```
PROTOTYPE CHAIN LOOKUP
======================

  Property access: rabbit.toString()

  Step 1: Look on rabbit itself           --> NOT FOUND
  Step 2: Look on rabbit.__proto__         --> animal (NOT FOUND)
  Step 3: Look on animal.__proto__         --> Object.prototype (FOUND!)
  Step 4: Call Object.prototype.toString()

  rabbit  ──►  animal  ──►  Object.prototype  ──►  null
  { jumps }    { eats }     { toString,           (end of chain)
                              hasOwnProperty,
                              valueOf, ... }
```

#### Prototype Chains for Common Types

```
PLAIN OBJECT:
  myObj ──► Object.prototype ──► null

ARRAY:
  arr ──► Array.prototype ──► Object.prototype ──► null
          [ push, pop,        [ toString,
            map, filter,        hasOwnProperty,
            forEach, ... ]      valueOf, ... ]

FUNCTION:
  fn ──► Function.prototype ──► Object.prototype ──► null
         [ call, apply,          [ toString,
           bind, ... ]             hasOwnProperty,
                                   valueOf, ... ]

STRING (when auto-boxed):
  "hello" ──► String.prototype ──► Object.prototype ──► null
              [ charAt, slice,      [ toString,
                toUpperCase, ... ]    hasOwnProperty, ... ]
```

### 4. `prototype` (on Functions) vs `__proto__` (on Every Object)

This is one of the most confusing parts and a very common interview question.

```
CRITICAL DISTINCTION
====================

  .prototype   -->  A property that exists ONLY on FUNCTIONS (constructor functions).
                    It is the "blueprint" — the object that will become the
                    __proto__ of instances created with `new`.

  .__proto__   -->  A property on EVERY object. It points to the prototype
                    from which THIS object was created.

  RELATIONSHIP:
    instance.__proto__ === Constructor.prototype    // ALWAYS TRUE

  EXAMPLE:
    function Person(name) { this.name = name; }
    const p = new Person("Akshay");

    p.__proto__ === Person.prototype                // true
    Person.prototype.__proto__ === Object.prototype // true
    Object.prototype.__proto__ === null             // true (end of chain)
```

```
  VISUAL:

  Person (function)
    |
    |--- .prototype ──► Person.prototype { constructor: Person }
                              ▲
                              |
                          .__proto__
                              |
                         p (instance) { name: "Akshay" }
```

### 5. How the `new` Keyword Works

When you call `new Constructor(args)`, JavaScript does four things:

```
STEP-BY-STEP: new Person("Akshay")
===================================

  Step 1: Create a new empty object
          const obj = {};

  Step 2: Set the __proto__ of the new object to Constructor.prototype
          obj.__proto__ = Person.prototype;
          // equivalently: Object.setPrototypeOf(obj, Person.prototype);

  Step 3: Call the constructor function with `this` = the new object
          Person.call(obj, "Akshay");
          // now obj = { name: "Akshay" }

  Step 4: Return the object
          - If the constructor explicitly returns an OBJECT, that object is returned.
          - Otherwise, the newly created object (obj) is returned.
          - Returning a PRIMITIVE from the constructor is IGNORED.
```

```js
// Simulating `new` manually:
function simulateNew(Constructor, ...args) {
  // Step 1 + 2: Create object with correct prototype
  const obj = Object.create(Constructor.prototype);

  // Step 3: Call constructor with new object as `this`
  const result = Constructor.apply(obj, args);

  // Step 4: If constructor returns an object, use that; otherwise use obj
  return (typeof result === "object" && result !== null) ? result : obj;
}

function Person(name) {
  this.name = name;
}
Person.prototype.greet = function () {
  console.log("Hi, I'm " + this.name);
};

const p = simulateNew(Person, "Akshay");
p.greet(); // "Hi, I'm Akshay"
console.log(p instanceof Person); // true
```

### 6. Prototype Chain Property Lookup

```js
const animal = {
  eats: true,
  walk() {
    console.log("Animal walks");
  },
};

const rabbit = {
  jumps: true,
};

// Set rabbit's prototype to animal
rabbit.__proto__ = animal;
// Better way: const rabbit = Object.create(animal); rabbit.jumps = true;

console.log(rabbit.jumps); // true  -- own property, found immediately
console.log(rabbit.eats);  // true  -- not on rabbit, found on animal (prototype)
console.log(rabbit.bark);  // undefined -- not found anywhere in chain

rabbit.walk(); // "Animal walks" -- method found on prototype
```

**Important**: Writing a property ALWAYS creates it on the object itself, even if the same property exists on the prototype:

```js
rabbit.eats = false;
console.log(rabbit.eats);  // false -- now an OWN property on rabbit (shadows prototype)
console.log(animal.eats);  // true  -- prototype's property is unchanged
```

### 7. `hasOwnProperty()` vs `in` Operator

```js
const animal = { eats: true };
const rabbit = Object.create(animal);
rabbit.jumps = true;

// `in` checks the ENTIRE prototype chain
console.log("jumps" in rabbit); // true  (own property)
console.log("eats" in rabbit);  // true  (found on prototype)

// `hasOwnProperty` checks ONLY the object itself
console.log(rabbit.hasOwnProperty("jumps")); // true  (own property)
console.log(rabbit.hasOwnProperty("eats"));  // false (on prototype, not own)
```

**Iterating only own properties:**

```js
// for...in iterates over ALL enumerable properties (own + prototype chain)
for (let key in rabbit) {
  console.log(key); // "jumps", "eats" (both logged)
}

// Filter to only own properties:
for (let key in rabbit) {
  if (rabbit.hasOwnProperty(key)) {
    console.log(key); // "jumps" (only own property)
  }
}

// Modern alternative: Object.keys() returns only own enumerable properties
console.log(Object.keys(rabbit)); // ["jumps"]
```

### 8. `Object.create(proto)`

`Object.create` is the cleanest and most explicit way to set up prototype chains:

```js
const animal = {
  eats: true,
  walk() {
    console.log("Walking...");
  },
};

// Create rabbit with animal as its prototype
const rabbit = Object.create(animal);
rabbit.jumps = true;

console.log(rabbit.eats);  // true (from prototype)
console.log(rabbit.jumps);  // true (own property)
console.log(Object.getPrototypeOf(rabbit) === animal); // true
```

**`Object.create(null)`** — Creates a "pure dictionary" object with NO prototype:

```js
const dict = Object.create(null);

console.log(dict.toString);        // undefined (no Object.prototype methods!)
console.log(dict.hasOwnProperty);  // undefined
console.log(dict.__proto__);       // undefined

// Useful for creating clean hash maps with no inherited properties
dict["key"] = "value";
console.log(dict["key"]); // "value"
```

### 9. The `constructor` Property

Every function's `.prototype` object has a `constructor` property pointing back to the function itself:

```js
function Person(name) {
  this.name = name;
}

console.log(Person.prototype.constructor === Person); // true

const p = new Person("Akshay");
console.log(p.constructor === Person); // true (found via prototype chain)
```

**Gotcha**: If you overwrite the prototype, you lose the `constructor` reference:

```js
function Person(name) {
  this.name = name;
}

// Overwriting prototype entirely
Person.prototype = {
  greet() {
    console.log("Hi!");
  },
};

const p = new Person("Akshay");
console.log(p.constructor === Person); // false! constructor is now Object
console.log(p.constructor === Object); // true

// Fix: always reassign constructor when replacing prototype
Person.prototype = {
  constructor: Person, // <— fix
  greet() {
    console.log("Hi!");
  },
};
```

### 10. Performance: Prototype Chain Length

Long prototype chains mean slower property lookups because JavaScript must walk through each level:

```
SHORT CHAIN (fast):
  obj ──► Object.prototype ──► null
  (2 levels max)

LONG CHAIN (slow):
  obj ──► proto1 ──► proto2 ──► proto3 ──► ... ──► Object.prototype ──► null
  (many levels to traverse)
```

- Keep prototype chains **shallow** for performance
- Own properties are always the fastest to access
- Modern engines (V8, SpiderMonkey) optimize common patterns, but deep chains still have overhead

---

## Code Examples

### Example 1: Basic Prototype Chain (Beginner)

```js
const vehicle = {
  hasEngine: true,
  start() {
    console.log("Starting engine...");
  },
};

const car = Object.create(vehicle);
car.wheels = 4;

const tesla = Object.create(car);
tesla.brand = "Tesla";
tesla.isElectric = true;

console.log(tesla.brand);      // "Tesla"        -- own property
console.log(tesla.wheels);     // 4              -- from car (1 level up)
console.log(tesla.hasEngine);  // true           -- from vehicle (2 levels up)
console.log(tesla.toString()); // "[object Object]" -- from Object.prototype (3 levels up)

// Verify the chain:
console.log(Object.getPrototypeOf(tesla) === car);       // true
console.log(Object.getPrototypeOf(car) === vehicle);     // true
console.log(Object.getPrototypeOf(vehicle) === Object.prototype); // true
console.log(Object.getPrototypeOf(Object.prototype) === null);    // true
```

### Example 2: Constructor Function with Prototype Methods (Intermediate)

```js
function Animal(name, sound) {
  this.name = name;
  this.sound = sound;
}

Animal.prototype.speak = function () {
  console.log(`${this.name} says ${this.sound}`);
};

Animal.prototype.toString = function () {
  return `[Animal: ${this.name}]`;
};

function Dog(name) {
  // Call parent constructor
  Animal.call(this, name, "Woof");
  this.tricks = [];
}

// Set up inheritance: Dog.prototype inherits from Animal.prototype
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog; // Fix constructor reference

Dog.prototype.learnTrick = function (trick) {
  this.tricks.push(trick);
};

Dog.prototype.showTricks = function () {
  console.log(`${this.name} knows: ${this.tricks.join(", ")}`);
};

const buddy = new Dog("Buddy");
buddy.speak();                // "Buddy says Woof" -- inherited from Animal.prototype
buddy.learnTrick("sit");
buddy.learnTrick("shake");
buddy.showTricks();           // "Buddy knows: sit, shake"

console.log(buddy instanceof Dog);    // true
console.log(buddy instanceof Animal); // true (prototype chain includes Animal.prototype)
console.log(buddy instanceof Object); // true (chain reaches Object.prototype)
```

### Example 3: Property Shadowing (Intermediate)

```js
const base = {
  value: 10,
  getValue() {
    return this.value;
  },
};

const child = Object.create(base);

// Before shadowing:
console.log(child.value);       // 10 (from prototype)
console.log(child.getValue());  // 10 (method from prototype, but `this` = child)

// Create an own property that shadows the prototype's property:
child.value = 20;

// After shadowing:
console.log(child.value);                // 20 (own property, shadows base.value)
console.log(base.value);                 // 10 (prototype unchanged)
console.log(child.getValue());           // 20 (`this` is child, child.value is 20)
console.log(child.hasOwnProperty("value")); // true (it's now an own property)

// Delete the own property to "unshadow":
delete child.value;
console.log(child.value);       // 10 (back to prototype's value)
console.log(child.hasOwnProperty("value")); // false
```

### Example 4: Tricky -- `new` with Explicit Return (Advanced)

```js
function Foo() {
  this.name = "Foo";
  return { name: "Bar" }; // Returning an object explicitly
}

const f = new Foo();
console.log(f.name); // "Bar" -- the returned object overrides the `new` object
console.log(f instanceof Foo); // false! -- f is the plain object {name: "Bar"}, not a Foo instance

// But returning a primitive is IGNORED:
function Baz() {
  this.name = "Baz";
  return 42; // Primitive return -- ignored by `new`
}

const b = new Baz();
console.log(b.name); // "Baz" -- the `new` object is returned, primitive is ignored
console.log(b instanceof Baz); // true
```

### Example 5: Tricky -- Modifying `prototype` After Instance Creation (Advanced)

```js
function Person(name) {
  this.name = name;
}

const p1 = new Person("Akshay");

// Add method to prototype AFTER instance was created -- still works!
Person.prototype.greet = function () {
  console.log("Hello, I'm " + this.name);
};

p1.greet(); // "Hello, I'm Akshay"
// Works because p1.__proto__ === Person.prototype (it's a live reference)

// But if we REPLACE the entire prototype object:
Person.prototype = {
  constructor: Person,
  farewell() {
    console.log("Goodbye from " + this.name);
  },
};

const p2 = new Person("Vijay");

p1.greet();     // "Hello, I'm Akshay" -- p1 still has reference to OLD prototype
// p1.farewell(); // TypeError! -- p1 doesn't have farewell (old prototype)
p2.farewell();  // "Goodbye from Vijay" -- p2 has NEW prototype
// p2.greet();  // TypeError! -- p2 doesn't have greet (new prototype)

console.log(p1 instanceof Person); // false! -- p1's __proto__ is the OLD prototype object
console.log(p2 instanceof Person); // true
```

### Example 6: Prototype Chain with `for...in` vs `Object.keys()` (Gotcha)

```js
const parent = { inherited: true };
const child = Object.create(parent);
child.own = true;

// for...in iterates ALL enumerable properties (own + inherited)
const forInKeys = [];
for (let key in child) {
  forInKeys.push(key);
}
console.log(forInKeys); // ["own", "inherited"]

// Object.keys() returns ONLY own enumerable properties
console.log(Object.keys(child)); // ["own"]

// Object.getOwnPropertyNames() returns own properties including non-enumerable
const obj = Object.create(parent, {
  visible: { value: 1, enumerable: true },
  hidden: { value: 2, enumerable: false },
});
console.log(Object.keys(obj));                  // ["visible"]
console.log(Object.getOwnPropertyNames(obj));   // ["visible", "hidden"]
```

---

## Edge Cases & Gotchas

1. **`Object.prototype.__proto__` is `null`**: This is where the prototype chain terminates. Any lookup that reaches here without finding the property returns `undefined`.

2. **`__proto__` is deprecated**: Use `Object.getPrototypeOf()` and `Object.setPrototypeOf()` instead. `__proto__` is only guaranteed to work in browsers, not all JS environments.

3. **Modifying `Object.prototype` affects EVERYTHING**: Since almost all objects inherit from `Object.prototype`, adding properties to it pollutes every object in your application. Never do this.
   ```js
   Object.prototype.bad = "don't do this";
   const obj = {};
   console.log(obj.bad); // "don't do this" -- every object now has this!
   ```

4. **`typeof` and prototype chain**: `typeof` does NOT walk the prototype chain. It only checks the value itself.

5. **Circular prototype chains are forbidden**: JavaScript will throw a `TypeError` if you try to create a cycle.
   ```js
   const a = {};
   const b = Object.create(a);
   // Object.setPrototypeOf(a, b); // TypeError: Cyclic __proto__ value
   ```

6. **`instanceof` checks the prototype chain**: `obj instanceof Constructor` returns `true` if `Constructor.prototype` is anywhere in `obj`'s prototype chain.
   ```js
   console.log([] instanceof Array);  // true
   console.log([] instanceof Object); // true (Array.prototype.__proto__ === Object.prototype)
   ```

7. **Arrow functions don't have `.prototype`**: They cannot be used as constructors.
   ```js
   const Foo = () => {};
   console.log(Foo.prototype); // undefined
   // new Foo(); // TypeError: Foo is not a constructor
   ```

8. **`Object.create(null)` objects have NO prototype methods**:
   ```js
   const obj = Object.create(null);
   // obj.toString(); // TypeError: obj.toString is not a function
   // obj.hasOwnProperty("x"); // TypeError
   // Use Object.prototype.hasOwnProperty.call(obj, "x") instead
   ```

---

## Interview Questions with Model Answers

### Q1: What is prototypal inheritance and how does it differ from classical inheritance?

**Model Answer:**

In classical inheritance (Java, C++), you define a class blueprint and create instances from it. Classes inherit from other classes in a rigid hierarchy. You cannot change the class definition at runtime.

In JavaScript's prototypal inheritance, objects inherit directly from other objects. There are no "classes" in the traditional sense (ES6 `class` is syntactic sugar). Every object has an internal `[[Prototype]]` link to another object. When you access a property on an object, JavaScript first looks on the object itself. If not found, it follows the `[[Prototype]]` chain upward until it finds the property or reaches `null`.

Key differences:
- **Classical**: Class-based, rigid hierarchies, cannot modify at runtime
- **Prototypal**: Object-based, flexible, prototype chain can be modified at runtime
- In prototypal inheritance, objects delegate to other objects rather than copying from a blueprint
- JavaScript objects can have properties added/removed dynamically, and prototype methods are shared via reference (not copied)

### Q2: What is the difference between `prototype` and `__proto__`?

**Model Answer:**

- **`prototype`**: A property that exists **only on functions** (specifically constructor functions). It is the object that will become the `__proto__` of any instance created using `new` with that constructor. It serves as the "blueprint" for instances.

- **`__proto__`**: A property on **every object** (deprecated in favor of `Object.getPrototypeOf()`). It points to the prototype object from which the current object was created. It is the actual link in the prototype chain.

The relationship is: `instance.__proto__ === Constructor.prototype`

```js
function Dog(name) { this.name = name; }
const d = new Dog("Rex");

d.__proto__ === Dog.prototype;              // true
Dog.prototype.__proto__ === Object.prototype; // true
Object.prototype.__proto__ === null;         // true
```

### Q3: How does the `new` keyword work internally?

**Model Answer:**

When you call `new Constructor(args)`, four things happen:

1. A new empty object `{}` is created
2. The `__proto__` of this new object is set to `Constructor.prototype`
3. The constructor function is called with `this` bound to the new object
4. If the constructor returns a non-null object, that object is returned. Otherwise, the newly created object is returned. Primitive return values are ignored.

```js
// Manual simulation:
function myNew(Constructor, ...args) {
  const obj = Object.create(Constructor.prototype); // Steps 1 + 2
  const result = Constructor.apply(obj, args);       // Step 3
  return (result !== null && typeof result === "object") ? result : obj; // Step 4
}
```

### Q4: What is Object.create() and when would you use it?

**Model Answer:**

`Object.create(proto, propertiesObject)` creates a new object with the specified prototype. It is the most explicit and clean way to set up prototypal inheritance.

```js
const animal = { eats: true };
const rabbit = Object.create(animal);
// rabbit.__proto__ === animal
```

Use cases:
- Setting up inheritance between plain objects
- Creating objects with a **null** prototype (`Object.create(null)`) for clean dictionaries without inherited properties like `toString`, `hasOwnProperty`, etc.
- Setting up inheritance in constructor function patterns: `Child.prototype = Object.create(Parent.prototype)`

It is preferred over directly setting `__proto__` because it is standard, performant, and explicit.

### Q5: What happens when you try to set a property that exists on the prototype?

**Model Answer:**

When you write `obj.prop = value`, JavaScript does **NOT** walk up the prototype chain. It always creates or updates an own property directly on `obj`. This is called **property shadowing** — the own property "shadows" the prototype's property.

```js
const parent = { x: 10 };
const child = Object.create(parent);

console.log(child.x);  // 10 (from prototype)

child.x = 20; // Creates OWN property on child, does NOT modify parent

console.log(child.x);  // 20 (own property shadows prototype)
console.log(parent.x); // 10 (unchanged)

delete child.x;         // Remove the own property
console.log(child.x);  // 10 (back to prototype's value)
```

This is an important distinction: **reading** walks the chain, but **writing** always operates on the object itself.

---

## Key Takeaways

- JavaScript uses **prototypal inheritance**: objects inherit from objects, not from classes.
- Every object has an internal `[[Prototype]]` link (accessed via `Object.getPrototypeOf()` or the deprecated `__proto__`).
- **Property lookup** walks up the prototype chain: object -> prototype -> prototype's prototype -> ... -> `null`.
- **`prototype`** is on functions (the blueprint for instances); **`__proto__`** is on every object (the actual chain link).
- The core relationship: **`instance.__proto__ === Constructor.prototype`**.
- **`new`** creates an object, links its prototype, calls the constructor with `this`, and returns the object.
- **`Object.create(proto)`** is the cleanest way to set up prototype chains.
- **Property writes** do NOT walk the chain -- they always create/update own properties (shadowing).
- **`hasOwnProperty()`** checks only the object; **`in`** checks the entire chain; **`Object.keys()`** returns only own enumerable keys.
- Keep prototype chains **shallow** for performance.
- Never modify `Object.prototype` -- it pollutes every object in your application.
- `Object.create(null)` creates a "pure dictionary" with no inherited methods.
