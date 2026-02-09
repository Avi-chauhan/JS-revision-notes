# Episode 7: The Scope Chain, Scope & Lexical Environment

## Concept Summary

Scope, Lexical Environment, and the Scope Chain are among the most fundamental concepts in
JavaScript. **Scope** determines where a variable can be accessed. **Lexical Environment** is
a data structure that the JS engine creates for every Execution Context, consisting of the local
memory (variable environment) plus a **reference to the lexical environment of its parent**.
The word "lexical" means "relating to where the code is physically written" -- the structure of
your source code determines the scope hierarchy. The **Scope Chain** is the chain formed by
linking these lexical environments from the current context up through every parent context all
the way to the Global Execution Context (and finally to `null`). When the engine needs to
resolve a variable, it walks this chain. If the variable is not found anywhere in the chain,
a `ReferenceError` is thrown.

---

## Core Concepts

### 1. What Is Scope?

Scope answers the question: **"Where can I access this variable?"**

There are three types of scope in JavaScript:

| Scope Type     | Created By                              | Accessible From                        |
|----------------|-----------------------------------------|----------------------------------------|
| **Global**     | Code outside any function/block         | Everywhere in the program              |
| **Function**   | Inside a function body                  | Only within that function (and nested) |
| **Block**      | Inside `{}` (if, for, while, etc.)      | Only within that block (let/const)     |

> **Note:** `var` does NOT respect block scope. It only respects function scope and global scope.

### 2. What Is a Lexical Environment?

Every time an Execution Context is created, a **Lexical Environment** is also created. It
consists of two components:

```
Lexical Environment = Local Memory (Variable Environment)
                    + Reference to Parent's Lexical Environment
```

The "parent" is determined by **where the function is physically written** in the source code
(lexical position), NOT where it is called from.

### 3. What Is "Lexical"?

The word **lexical** comes from "lexicon" meaning "relating to words/text." In programming, it
means **"relating to where the code is physically written."** A function's lexical parent is the
scope in which the function definition appears in the source code.

```javascript
function outer() {        // outer's lexical parent is: Global
  function inner() {      // inner's lexical parent is: outer
    console.log("hello");
  }
}
```

Even if `inner` is somehow called from a completely different place, its lexical parent is
always `outer` because that is where `inner`'s code is **written**.

### 4. What Is the Scope Chain?

The scope chain is the linked chain of lexical environments:

```
Current Scope --> Parent Scope --> Grandparent Scope --> ... --> Global Scope --> null
```

When the JS engine needs to resolve a variable:
1. It first looks in the **current local memory**.
2. If not found, it follows the reference to the **parent lexical environment**.
3. It repeats this process, climbing up the chain.
4. If it reaches the **Global Execution Context** and still does not find the variable, it
   throws a `ReferenceError`.

---

## ASCII Diagram: Lexical Environments and Scope Chain

### Scenario: Nested Functions

```javascript
var globalVar = "I am global";

function outer() {
  var outerVar = "I am outer";

  function middle() {
    var middleVar = "I am middle";

    function inner() {
      var innerVar = "I am inner";
      console.log(innerVar);   // Found in inner's own scope
      console.log(middleVar);  // Found in middle's scope (1 level up)
      console.log(outerVar);   // Found in outer's scope (2 levels up)
      console.log(globalVar);  // Found in global scope (3 levels up)
    }

    inner();
  }

  middle();
}

outer();
```

```
  CALL STACK (at the moment inner() is executing):
  +=======================================================+
  |                                                       |
  |  +--------------------------------------------------+ |
  |  | inner() Execution Context                        | |
  |  |                                                  | |
  |  |   Local Memory:                                  | |
  |  |   +------------------------------------------+   | |
  |  |   |  innerVar : "I am inner"                  |   | |
  |  |   +------------------------------------------+   | |
  |  |                                                  | |
  |  |   Lexical Environment Reference: --> middle      | |
  |  +--------------------------------------------------+ |
  |                         |                              |
  |                         | (scope chain link)           |
  |                         v                              |
  |  +--------------------------------------------------+ |
  |  | middle() Execution Context                       | |
  |  |                                                  | |
  |  |   Local Memory:                                  | |
  |  |   +------------------------------------------+   | |
  |  |   |  middleVar : "I am middle"                |   | |
  |  |   |  inner     : function                     |   | |
  |  |   +------------------------------------------+   | |
  |  |                                                  | |
  |  |   Lexical Environment Reference: --> outer       | |
  |  +--------------------------------------------------+ |
  |                         |                              |
  |                         | (scope chain link)           |
  |                         v                              |
  |  +--------------------------------------------------+ |
  |  | outer() Execution Context                        | |
  |  |                                                  | |
  |  |   Local Memory:                                  | |
  |  |   +------------------------------------------+   | |
  |  |   |  outerVar : "I am outer"                  |   | |
  |  |   |  middle   : function                      |   | |
  |  |   +------------------------------------------+   | |
  |  |                                                  | |
  |  |   Lexical Environment Reference: --> Global      | |
  |  +--------------------------------------------------+ |
  |                         |                              |
  |                         | (scope chain link)           |
  |                         v                              |
  |  +--------------------------------------------------+ |
  |  | Global Execution Context (GEC)                   | |
  |  |                                                  | |
  |  |   Local Memory:                                  | |
  |  |   +------------------------------------------+   | |
  |  |   |  globalVar : "I am global"                |   | |
  |  |   |  outer     : function                     |   | |
  |  |   +------------------------------------------+   | |
  |  |                                                  | |
  |  |   Lexical Environment Reference: --> null        | |
  |  +--------------------------------------------------+ |
  |                         |                              |
  |                         v                              |
  |                       null                             |
  |                   (end of chain)                       |
  +=======================================================+


  THE SCOPE CHAIN (visualized as a linked list):

  inner's LE  --->  middle's LE  --->  outer's LE  --->  Global LE  --->  null
  (innerVar)        (middleVar)        (outerVar)        (globalVar)
```

---

## ASCII Diagram: Variable Resolution via the Scope Chain

```
  inner() tries to access `outerVar`:

  Step 1:  Search inner's Local Memory
           +---------------------------+
           | innerVar: "I am inner"    |  <-- outerVar NOT here
           +---------------------------+
                      |
                      | Not found, go to parent
                      v
  Step 2:  Search middle's Local Memory
           +---------------------------+
           | middleVar: "I am middle"  |  <-- outerVar NOT here
           | inner: function           |
           +---------------------------+
                      |
                      | Not found, go to parent
                      v
  Step 3:  Search outer's Local Memory
           +---------------------------+
           | outerVar: "I am outer"    |  <-- FOUND!
           | middle: function          |
           +---------------------------+

  Result: outerVar = "I am outer"

  (If not found here either, the engine would continue to Global,
   and if not found there either, it would throw ReferenceError.)
```

---

## Code Examples

### Example 1 -- Basic: Variable Found in Local Scope

```javascript
function greet() {
  var message = "Hello!";
  console.log(message);  // "Hello!" -- found in local memory
}

greet();
// console.log(message);  // ReferenceError: message is not defined
//                         // `message` only exists inside greet's scope
```

### Example 2 -- Basic: Variable Found in Parent Scope

```javascript
var language = "JavaScript";

function printLanguage() {
  // `language` is NOT in printLanguage's local memory.
  // Engine looks up the scope chain -> finds it in Global scope.
  console.log(language);  // "JavaScript"
}

printLanguage();
```

### Example 3 -- Nested Functions: Walking the Scope Chain

```javascript
var a = 10;

function outer() {
  var b = 20;

  function inner() {
    var c = 30;

    // Accessing all three variables from inside inner():
    console.log(a);  // 10  -- found in Global (2 levels up)
    console.log(b);  // 20  -- found in outer (1 level up)
    console.log(c);  // 30  -- found in inner's own scope

    // Scope chain: inner -> outer -> global -> null
  }

  inner();
}

outer();
```

### Example 4 -- Variable Not Found Anywhere: ReferenceError

```javascript
var x = 100;

function alpha() {
  var y = 200;

  function beta() {
    var z = 300;

    console.log(x);  // 100 -- found in global scope
    console.log(y);  // 200 -- found in alpha's scope
    console.log(z);  // 300 -- found in beta's own scope
    console.log(w);  // ReferenceError: w is not defined
    //                   w was never declared anywhere in the scope chain:
    //                   beta -> alpha -> global -> null (not found!)
  }

  beta();
}

alpha();
```

### Example 5 -- Scope Chain Is Based on Lexical Position, NOT Call Position

```javascript
var fruit = "Apple";

function first() {
  var fruit = "Banana";
  second();  // Calling second() from inside first()
}

function second() {
  // Where is second() WRITTEN? At the global level.
  // So second's lexical parent is the GLOBAL scope, NOT first().
  // Even though second() was CALLED from inside first(),
  // the scope chain is: second -> global -> null
  console.log(fruit);  // "Apple"  (from global scope, NOT "Banana")
}

first();
```

**This is a crucial distinction.** The scope chain is determined by where functions are
**written** (lexical/static scoping), not where they are **called** (dynamic scoping).

### Example 6 -- Detailed Walkthrough: Three Levels Deep

```javascript
// Global scope
var name = "Global";

function grandparent() {
  var name = "Grandparent";

  function parent() {
    var name = "Parent";

    function child() {
      // child does NOT have its own `name` variable
      // Scope chain: child -> parent -> grandparent -> global -> null
      console.log(name);  // "Parent"
      // Found in `parent` scope (1 level up). Stops searching.
    }

    child();
  }

  parent();
}

grandparent();
```

**What if we comment out `var name = "Parent";`?**

```javascript
function grandparent() {
  var name = "Grandparent";

  function parent() {
    // var name = "Parent";  <-- COMMENTED OUT

    function child() {
      console.log(name);  // "Grandparent"
      // Not in child -> not in parent -> found in grandparent!
    }

    child();
  }

  parent();
}

grandparent();
```

**What if we comment out both?**

```javascript
var name = "Global";

function grandparent() {
  // var name = "Grandparent";  <-- COMMENTED OUT

  function parent() {
    // var name = "Parent";  <-- COMMENTED OUT

    function child() {
      console.log(name);  // "Global"
      // Not in child -> not in parent -> not in grandparent -> found in global!
    }

    child();
  }

  parent();
}

grandparent();
```

### Example 7 -- Block Scope with `let` and `const`

```javascript
function demo() {
  var a = 1;
  let b = 2;

  if (true) {
    var c = 3;    // function-scoped (visible throughout demo)
    let d = 4;    // block-scoped (visible only inside this if-block)
    const e = 5;  // block-scoped (visible only inside this if-block)

    console.log(a);  // 1
    console.log(b);  // 2
    console.log(c);  // 3
    console.log(d);  // 4
    console.log(e);  // 5
  }

  console.log(a);  // 1
  console.log(b);  // 2
  console.log(c);  // 3     -- var ignores block scope
  // console.log(d);  // ReferenceError: d is not defined
  // console.log(e);  // ReferenceError: e is not defined
}

demo();
```

### Example 8 -- Tricky: Shadowing in the Scope Chain

```javascript
var x = "global x";

function outerFn() {
  var x = "outer x";       // Shadows global x
  console.log(x);          // "outer x"

  function innerFn() {
    var x = "inner x";     // Shadows outer x
    console.log(x);        // "inner x"

    function deepFn() {
      // No local x -- looks up the scope chain
      // Finds "inner x" first (nearest parent with x)
      console.log(x);      // "inner x"
    }

    deepFn();
  }

  innerFn();
}

outerFn();
console.log(x);  // "global x" -- the global was never overwritten
```

### Example 9 -- Tricky: Closure Retains the Scope Chain

```javascript
function createCounter() {
  var count = 0;  // This lives in createCounter's scope

  return function increment() {
    count++;
    console.log(count);
    // increment's scope chain: increment -> createCounter -> global -> null
    // Even after createCounter() finishes, `count` is still accessible
    // because the scope chain (lexical environment) is preserved.
    // This is a CLOSURE.
  };
}

var counter = createCounter();
counter();  // 1
counter();  // 2
counter();  // 3
// `count` is NOT garbage collected because increment still holds
// a reference to createCounter's lexical environment.
```

### Example 10 -- Tricky: `let` in Loops Creates New Scope Per Iteration

```javascript
// Classic interview question:
for (var i = 0; i < 3; i++) {
  setTimeout(function () {
    console.log("var:", i);
  }, 100);
}
// Output: var: 3, var: 3, var: 3
// Because `var i` is function-scoped (or global-scoped).
// By the time the callbacks execute, the loop has finished and i = 3.
// All three callbacks share the SAME `i` via the scope chain.

for (let j = 0; j < 3; j++) {
  setTimeout(function () {
    console.log("let:", j);
  }, 100);
}
// Output: let: 0, let: 1, let: 2
// Because `let j` is block-scoped.
// Each iteration of the loop creates a NEW block scope with a NEW `j`.
// Each callback's scope chain points to its OWN block scope with its OWN `j`.
```

---

## ASCII Diagram: Scope Chain with Closures

```
  function createCounter() {
    var count = 0;
    return function increment() {
      count++;
      console.log(count);
    };
  }
  var counter = createCounter();

  After createCounter() returns, its Execution Context is POPPED
  from the Call Stack. BUT! The lexical environment is NOT destroyed
  because `increment` still holds a reference to it.

  +-------------------------------------------------------------+
  |  GLOBAL SCOPE                                                |
  |  +-------------------------------------------------------+  |
  |  | counter: function increment() { ... }                 |  |
  |  | createCounter: function createCounter() { ... }       |  |
  |  +-------------------------------------------------------+  |
  |                                                              |
  |  When counter() is called:                                   |
  |                                                              |
  |  +-------------------------------------------------------+  |
  |  | increment() Execution Context                         |  |
  |  |                                                       |  |
  |  |   Local Memory: (empty -- no local vars)              |  |
  |  |                                                       |  |
  |  |   Lexical Env Reference ----+                         |  |
  |  +-------------------------------------------------------+  |
  |                                |                             |
  |                                v                             |
  |  +-------------------------------------------------------+  |
  |  | createCounter's Lexical Environment  [PRESERVED]       |  |
  |  |  (Not on the Call Stack, but alive in memory)          |  |
  |  |                                                       |  |
  |  |   count: 0  --> 1 --> 2 --> 3  (persists!)            |  |
  |  |                                                       |  |
  |  |   Lexical Env Reference ----+                         |  |
  |  +-------------------------------------------------------+  |
  |                                |                             |
  |                                v                             |
  |  +-------------------------------------------------------+  |
  |  | Global Lexical Environment                             |  |
  |  |   Lexical Env Reference ----> null                     |  |
  |  +-------------------------------------------------------+  |
  +-------------------------------------------------------------+

  This is the SCOPE CHAIN that the closure preserves:
  increment -> createCounter's LE (with count) -> Global LE -> null
```

---

## Edge Cases & Gotchas

### Gotcha 1: Scope Chain Is Fixed at Function Creation Time

```javascript
var x = "global";

function makeFunc() {
  var x = "local";
  return function () {
    console.log(x);
  };
}

var fn = makeFunc();

// Even if we change global x before calling fn:
x = "modified global";

fn();  // "local" -- NOT "modified global"
// The scope chain was set when the inner function was CREATED inside makeFunc.
// It always looks at makeFunc's lexical environment first.
```

### Gotcha 2: `var` Declarations Are Function-Scoped, Not Block-Scoped

```javascript
function example() {
  if (false) {
    var hidden = "I should not exist";
    // This code NEVER runs, but `var hidden` is still hoisted
    // to the top of the function scope with value `undefined`.
  }

  console.log(hidden);  // undefined (NOT ReferenceError!)
  // Because `var` is function-scoped, its declaration is hoisted
  // to the top of `example()`, regardless of the if-block.
}

example();
```

### Gotcha 3: Functions Inside Blocks (Non-Strict Mode)

```javascript
// In non-strict mode, function declarations inside blocks
// have inconsistent behavior across browsers:

if (true) {
  function surprise() {
    return "boo!";
  }
}

console.log(surprise());  // May work in some browsers, may not in others
// In strict mode, `surprise` would be block-scoped and not visible outside.
// Always use function expressions or declare functions at the top level.
```

### Gotcha 4: The Scope Chain Does NOT Go Sideways

```javascript
function sibling1() {
  var secret = "I am in sibling1";
  console.log(secret);
}

function sibling2() {
  // sibling2 CANNOT access sibling1's variables!
  // The scope chain goes UP (to parent), never SIDEWAYS (to siblings).
  // console.log(secret);  // ReferenceError: secret is not defined

  // Scope chain: sibling2 -> global -> null
  // sibling1's scope is NOT in this chain.
}

sibling1();
sibling2();
```

```
  WRONG (scope chain does NOT work like this):

  sibling1 <---X---> sibling2     (NO sideways access!)

  CORRECT (scope chain only goes UP):

  sibling1 -------> Global <------- sibling2
                      |
                      v
                    null
```

### Gotcha 5: `eval` and `with` Break Lexical Scoping

```javascript
// NEVER use these in production. They defeat the purpose of lexical scoping
// and prevent JS engine optimizations.

// `eval` can inject variables into the current scope:
function danger() {
  eval("var injected = 42");
  console.log(injected);  // 42  -- eval created a variable in danger's scope!
}
danger();

// `with` creates a temporary scope from an object's properties:
// var obj = { a: 1, b: 2 };
// with (obj) {
//   console.log(a);  // 1 -- searches obj's properties as if they were variables
// }

// Both are forbidden in strict mode. Avoid them entirely.
```

---

## Interview Questions & Model Answers

### Q1: What is a Lexical Environment in JavaScript?

**Model Answer:**
A Lexical Environment is a data structure that the JavaScript engine creates for every
Execution Context. It consists of two parts:

1. **Local Memory (Variable Environment):** This holds all the variables and functions declared
   within the current scope.
2. **Reference to the Parent Lexical Environment:** This is a pointer to the Lexical Environment
   of the enclosing scope -- i.e., the scope in which the current function was **lexically
   written** (not where it was called from).

Every Execution Context -- whether it is the Global Execution Context or a Function Execution
Context -- has its own Lexical Environment. The chain formed by linking these environments
through their parent references is called the **Scope Chain**.

For example:
```javascript
function outer() {
  var x = 10;
  function inner() {
    console.log(x);
  }
  inner();
}
outer();
```
When `inner()` executes, its Lexical Environment has an empty local memory (no variables
declared inside `inner`) and a reference to `outer`'s Lexical Environment. `outer`'s Lexical
Environment contains `x = 10` and has a reference to the Global Lexical Environment. The
Global Lexical Environment's parent reference points to `null`.

---

### Q2: What is the Scope Chain and how does variable resolution work?

**Model Answer:**
The Scope Chain is the chain of Lexical Environments linked from the current scope all the way
up to the Global scope (and then to `null`). It is the mechanism JavaScript uses to resolve
variable references.

When the engine encounters a variable, it follows this resolution process:
1. **Look in the current scope's local memory.** If the variable is found, use it.
2. **If not found, follow the parent reference** to the enclosing Lexical Environment and
   search there.
3. **Repeat step 2** -- keep climbing up through parent environments.
4. **If the Global Lexical Environment is reached** and the variable is still not found, the
   engine has exhausted the entire scope chain. It throws a `ReferenceError: [variable] is not
   defined`.

The scope chain is determined **lexically** (by where functions are physically written in the
source code), not dynamically (by the call stack). This is why JavaScript is called a
**lexically scoped** (or **statically scoped**) language.

---

### Q3: What is the difference between lexical (static) scoping and dynamic scoping?

**Model Answer:**
**Lexical (static) scoping** means that a function's scope is determined by where it is
**written** in the source code. The scope chain is fixed at the time the function is defined
and does not change based on where or how the function is called. JavaScript uses lexical
scoping.

**Dynamic scoping** means that a function's scope is determined by the **call stack** at
runtime -- i.e., by where the function is **called from**. In a dynamically scoped language,
the scope chain would follow the call stack rather than the code structure.

Example illustrating the difference:
```javascript
var x = "global";

function foo() {
  console.log(x);
}

function bar() {
  var x = "bar's x";
  foo();  // Called FROM bar, but WRITTEN in global scope
}

bar();
```
- **Lexical scoping (JavaScript):** `foo()` prints `"global"` because `foo` is written in
  the global scope, so its scope chain is `foo -> global -> null`.
- **Dynamic scoping (hypothetical):** `foo()` would print `"bar's x"` because `foo` was
  called from `bar`, and `bar` has `x = "bar's x"`.

---

### Q4: Explain with a code example how the scope chain enables closures.

**Model Answer:**
A closure is formed when a function retains access to its outer (lexical) scope even after the
outer function has finished executing. This works because of the scope chain -- specifically,
the inner function's Lexical Environment holds a reference to the outer function's Lexical
Environment, preventing it from being garbage collected.

```javascript
function makeMultiplier(factor) {
  // `factor` is in makeMultiplier's local memory
  return function (number) {
    return number * factor;
    // Scope chain: inner function -> makeMultiplier -> global -> null
    // `factor` is resolved via the scope chain from makeMultiplier's LE
  };
}

var double = makeMultiplier(2);   // factor = 2 saved in closure
var triple = makeMultiplier(3);   // factor = 3 saved in a different closure

console.log(double(5));   // 10 -- factor is 2
console.log(triple(5));   // 15 -- factor is 3
```

When `makeMultiplier(2)` finishes executing, its Execution Context is popped off the Call Stack.
However, the returned inner function still holds a reference to `makeMultiplier`'s Lexical
Environment (where `factor = 2`). This reference is part of the inner function's scope chain
and cannot be garbage collected as long as `double` exists. This is a closure.

---

### Q5: Why does this code print "global" instead of "local"?

```javascript
var x = "global";

function outer() {
  var x = "local";
  inner();
}

function inner() {
  console.log(x);
}

outer();
```

**Model Answer:**
This code prints `"global"` because JavaScript uses **lexical scoping**. The scope chain for
`inner()` is determined by where `inner` is **written** in the source code, NOT where it is
**called** from.

`inner()` is written at the **global level**. Its scope chain is:
```
inner -> global -> null
```

Even though `inner()` is called from inside `outer()`, `outer`'s Lexical Environment is NOT
part of `inner`'s scope chain. The `x` variable in `outer` (value: `"local"`) is invisible
to `inner`.

When `inner()` tries to resolve `x`, it:
1. Searches its own local memory -- not found.
2. Follows its parent reference to the **Global Lexical Environment** (because that is where
   `inner` is lexically written).
3. Finds `x = "global"` in the Global LE.
4. Prints `"global"`.

If this were a dynamically scoped language, it would print `"local"` because `inner` was
called from `outer` which has `x = "local"`. But JavaScript is not dynamically scoped.

---

## Key Takeaways

1. **Scope** is where a variable can be accessed. JavaScript has three scope types: global,
   function, and block scope.

2. **Lexical Environment** = Local Memory + Reference to Parent's Lexical Environment. Every
   Execution Context has one.

3. **"Lexical" means "where the code is physically written."** The scope chain is determined by
   source code structure, not by the runtime call stack. This is called **static/lexical scoping**.

4. **Scope Chain** = currentLE --> parentLE --> grandparentLE --> ... --> globalLE --> `null`.
   It is the mechanism for variable resolution.

5. **Variable resolution** walks the scope chain from the current scope upward. The first match
   wins (this is how variable shadowing works). If no match is found anywhere, a `ReferenceError`
   is thrown.

6. **The scope chain goes UP (to parents), never SIDEWAYS (to siblings).** Sibling functions
   cannot access each other's variables.

7. **`var` is function-scoped** (ignores block boundaries), while **`let` and `const` are
   block-scoped** (respect `{}` boundaries).

8. **Closures work because of the scope chain.** When a function is returned from its parent,
   it carries its scope chain with it, preserving access to the parent's lexical environment
   even after the parent has finished executing.

9. **Never use `eval()` or `with`** -- they break lexical scoping guarantees and prevent engine
   optimizations. Both are forbidden in strict mode.

10. **The scope chain is fixed at creation time.** No matter where or how a function is invoked,
    its scope chain always reflects where it was defined in the source code.
