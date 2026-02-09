# Episode 15: JS Engine EXPOSED & Google's V8 Architecture

## Concept Summary

Every browser ships with a JavaScript engine that takes your human-readable JS code and converts it into machine code that the CPU can execute. Google's **V8** engine (used in Chrome, Node.js, Deno, and Electron) is the most widely known, but every major browser has its own: **SpiderMonkey** (Firefox), **JavaScriptCore/Nitro** (Safari), and the legacy **Chakra** (old Microsoft Edge). The most important thing to understand is that modern JS engines do **NOT** simply interpret code line by line -- they use a sophisticated technique called **JIT (Just-In-Time) compilation** that combines the best of both interpretation and compilation to achieve near-native performance.

---

## Core Concepts

### 1. JavaScript Engines Across Browsers

```
 Browser / Runtime         JS Engine
 =====================     ====================
 Google Chrome              V8
 Node.js                    V8
 Mozilla Firefox            SpiderMonkey (first-ever JS engine, by Brendan Eich)
 Apple Safari               JavaScriptCore (Nitro)
 Microsoft Edge (legacy)    Chakra
 Microsoft Edge (modern)    V8 (Chromium-based)
 Deno                       V8
 Bun                        JavaScriptCore
```

All these engines follow the **ECMAScript specification** (the standard). The spec defines what features the language must support (syntax, semantics). The engine is the implementation.

### 2. Is JavaScript Interpreted or Compiled?

This is a classic interview question, and the answer is nuanced:

```
 Traditional View:
 =================

 Interpreted Language:
   Source Code --> Interpreter --> Executes line by line
   (Slow, but starts fast)

 Compiled Language:
   Source Code --> Compiler --> Machine Code (file) --> Execute later
   (Fast execution, but compilation step takes time)


 Modern JavaScript:
 ==================

   Source Code --> [ Parser + Interpreter + JIT Compiler ] --> Execution
                         (Best of both worlds!)

 JS is NEITHER purely interpreted NOR purely compiled.
 It uses JIT (Just-In-Time) Compilation.
```

**Key insight**: Whether JS is "interpreted" or "compiled" depends entirely on the engine implementation. The ECMAScript spec does not mandate either approach. Modern engines like V8 use **JIT compilation**, which means JavaScript is effectively **both** interpreted AND compiled.

### 3. The V8 Engine Pipeline -- Complete Architecture

```
 V8 Engine Architecture
 ======================

  Source Code (your .js file)
       |
       v
 +------------------+
 |     PARSER        |    Lexical Analysis: breaks code into tokens
 |                    |    e.g., "let x = 5;" --> [let] [x] [=] [5] [;]
 +------------------+
       |
       | Tokens
       v
 +------------------+
 |  SYNTAX PARSER    |    Syntactic Analysis: builds a tree structure
 |  (AST Generator)  |    representing the code's grammar
 +------------------+
       |
       | AST (Abstract Syntax Tree)
       v
 +=====================================================+
 |                                                     |
 |    +------------------+                             |
 |    |    IGNITION       |    V8's Interpreter         |
 |    |  (Interpreter)    |    Converts AST to Bytecode |
 |    +------------------+    Starts executing FAST     |
 |           |                                         |
 |           | Bytecode                                |
 |           |                                         |
 |           v                                         |
 |    +------------------+                             |
 |    |    SPARKPLUG      |    Non-optimizing compiler  |
 |    | (Baseline Compiler|    Quick machine code from  |
 |    |   - optional)     |    bytecode, minimal opts   |
 |    +------------------+                             |
 |           |                                         |
 |     Profiling Data                                  |
 |     (type feedback,                                 |
 |      execution counts)                              |
 |           |                                         |
 |           v    "This code is HOT!"                  |
 |    +------------------+                             |
 |    |    TURBOFAN       |    V8's Optimizing Compiler |
 |    | (Optimizing       |    Produces highly          |
 |    |  Compiler)        |    optimized machine code   |
 |    +------------------+                             |
 |           |         |                               |
 |           |         | Deoptimization                |
 |           |         | (if assumptions fail)         |
 |           |         +--------> back to Bytecode     |
 |           v                    (Ignition)           |
 |    Optimized Machine Code                           |
 |    (runs at near-native speed)                      |
 |                                                     |
 +=====================================================+
```

### 4. Each Stage Explained in Detail

#### Stage 1: Parsing (Lexical Analysis + Tokenization)

The parser reads your raw source code and breaks it into **tokens** -- the smallest meaningful units.

```
 Source Code:    let x = 10;

 Tokenization:
 +-------+-------+-------+--------+-------+
 | Token | Token | Token | Token  | Token |
 | LET   |  x    |   =   |  10    |   ;   |
 |keyword| ident | punct | number | punct |
 +-------+-------+-------+--------+-------+
```

V8 also does **lazy parsing** (pre-parsing) for functions that are defined but not immediately called, deferring full parsing to save time.

#### Stage 2: AST Generation (Syntax Parsing)

Tokens are organized into an **Abstract Syntax Tree (AST)** -- a tree representation of the code's structure.

```
 Code: let x = a + b;

 AST:
                 VariableDeclaration
                 (kind: "let")
                       |
                VariableDeclarator
                /              \
           Identifier      BinaryExpression
           (name: "x")    (operator: "+")
                            /           \
                      Identifier     Identifier
                      (name: "a")   (name: "b")

 You can visualize ASTs at: https://astexplorer.net
```

The AST is a structured, machine-friendly representation. It strips away cosmetic details (whitespace, comments) and captures the semantic meaning of the code.

#### Stage 3: Ignition (Interpreter) -- Bytecode Generation

V8's interpreter is called **Ignition**. It walks the AST and generates **bytecode** -- an intermediate, platform-independent representation that is more compact than the AST and faster to execute than re-parsing source code.

```
 Code: function add(a, b) { return a + b; }

 Bytecode (simplified):
 ========================
   Ldar a1          // Load argument 'a' into accumulator
   Add a2           // Add argument 'b' to accumulator
   Return           // Return the accumulator value
```

**Key advantage**: Bytecode starts executing **immediately**. There is no waiting for full compilation. This is why web pages load fast -- you see the page respond quickly because Ignition starts running code right away.

#### Stage 4: TurboFan (Optimizing Compiler) -- Hot Code Optimization

While Ignition executes bytecode, a **profiler** (also called a monitor or feedback collector) watches the code. It collects **type feedback** -- information about what types of values variables hold and how often code paths are taken.

When code is identified as **"hot"** (executed many times), TurboFan kicks in:

```
 Optimization Process:
 =====================

 function add(a, b) { return a + b; }

 Called 1000 times with integers:
   add(1, 2), add(3, 4), add(10, 20), ...

 Profiler says: "add() is always called with integers!"

 TurboFan generates OPTIMIZED machine code:
   - Assumes a and b are always integers
   - Uses CPU integer addition instruction directly
   - Skips type checking
   - Result: ~100x faster than interpreted bytecode

 BUT IF later: add("hello", "world")  // strings!
   - Assumption BROKEN
   - DEOPTIMIZATION: discard optimized code
   - Fall back to Ignition bytecode
   - Profiler collects new type feedback
   - TurboFan may re-optimize later with new assumptions
```

#### Stage 5: Deoptimization (Bailout)

Deoptimization is the "undo" mechanism. If TurboFan's assumptions about types or object shapes are violated at runtime, the optimized machine code is thrown away and execution falls back to the slower (but correct) bytecode.

```
 Optimization Timeline:
 ======================

 Execution Count:   0        1000      1500       2000
                    |---------|---------|----------|---------->
                    [  Ignition  ]
                    [ (bytecode) ]
                                 [TurboFan optimizes]
                                 [optimized code runs]
                                             |
                                      type assumption
                                        violated!
                                             |
                                      [ DEOPTIMIZE ]
                                      [back to Ignition]
                                                  [re-profile]
                                                  [re-optimize?]
```

**Why this matters for developers**: Writing code with **consistent types** helps V8 optimize better. If you call a function sometimes with numbers and sometimes with strings, V8 will struggle to optimize it and may deoptimize repeatedly, hurting performance.

### 5. Garbage Collection in V8

JavaScript has **automatic memory management**. You don't allocate or free memory manually. The garbage collector (GC) reclaims memory that is no longer needed.

#### Mark-and-Sweep Algorithm

This is the fundamental GC algorithm used by all modern JS engines:

```
 Mark-and-Sweep:
 ===============

 Step 1 - MARK Phase:
 --------------------
 Starting from "roots" (global object, call stack variables,
 closures), traverse all references and MARK every reachable object.

    ROOTS
    =====
      global
        |
        +---> obj1 (MARKED)
        |       |
        |       +---> obj2 (MARKED)
        |
        +---> obj3 (MARKED)
                |
                +---> obj4 (MARKED)

      Unreachable:  obj5, obj6, obj7 (NOT marked)


 Step 2 - SWEEP Phase:
 ---------------------
 Scan through ALL objects in the heap.
 Any object NOT marked is unreachable --> FREE its memory.

    Heap Memory:
    +------+------+------+------+------+------+------+
    | obj1 | obj2 | obj5 | obj3 | obj6 | obj4 | obj7 |
    |MARKED|MARKED| FREE |MARKED| FREE |MARKED| FREE |
    +------+------+------+------+------+------+------+
                     ^              ^              ^
                     |              |              |
                  reclaimed      reclaimed      reclaimed
```

#### V8's Garbage Collection Optimizations

V8's GC is called **Orinoco** and it uses several advanced techniques:

```
 V8 GC Optimizations:
 ====================

 1. GENERATIONAL GC
    ----------------
    Heap is divided into:
    +-------------------+---------------------------+
    | Young Generation  |    Old Generation         |
    | (Small, ~1-8 MB)  |    (Large, up to GBs)     |
    |                   |                           |
    | New objects go     |   Objects that survived   |
    | here first.       |   multiple GC cycles are  |
    | Collected often.  |   promoted here.          |
    | Most objects die   |   Collected less often.   |
    | young.            |                           |
    +-------------------+---------------------------+

 2. SCAVENGER (Minor GC)
    - Collects Young Generation only
    - Very fast (~1-2ms)
    - Uses semi-space copying: divides young gen into
      two halves, copies surviving objects to the other half

 3. MARK-COMPACT (Major GC)
    - Collects Old Generation
    - Slower but less frequent
    - Compacts memory to reduce fragmentation

 4. INCREMENTAL MARKING
    - Instead of stopping execution for a full mark phase,
      breaks marking into small chunks
    - Interleaves marking work with JS execution
    - Reduces GC pause times

 5. CONCURRENT SWEEPING / COMPACTING
    - Sweeping and compacting happen on background threads
    - Main JS thread continues executing

 6. LAZY SWEEPING
    - Don't sweep all pages immediately
    - Sweep pages on-demand when memory is needed

 7. PARALLEL GC
    - Multiple GC threads work simultaneously
    - Significantly reduces GC pause times
```

### 6. Hidden Classes (Shapes / Maps)

V8 creates internal "hidden classes" (also called **Maps** or **Shapes** in different engines) to optimize property access on objects. Objects with the same structure share the same hidden class.

```
 Hidden Classes Example:
 =======================

 let a = {};       // Hidden Class C0 (empty)
 a.x = 1;          // Hidden Class C1 (has 'x')
 a.y = 2;          // Hidden Class C2 (has 'x', 'y')

 let b = {};       // Hidden Class C0
 b.x = 3;          // Hidden Class C1 (SAME as a's C1!)
 b.y = 4;          // Hidden Class C2 (SAME as a's C2!)

 // a and b share the same hidden class chain!
 // V8 can use the same optimized property access code for both.


 But if properties are added in DIFFERENT order:

 let c = {};       // Hidden Class C0
 c.y = 1;          // Hidden Class C3 (has 'y') <-- DIFFERENT!
 c.x = 2;          // Hidden Class C4 (has 'y', 'x') <-- DIFFERENT!

 // c has DIFFERENT hidden classes than a and b!
 // V8 cannot reuse optimized code. This is SLOWER.
```

**Lesson**: Always initialize object properties in the **same order** and avoid adding/deleting properties dynamically (especially using `delete`).

### 7. Inline Caching (IC)

V8 caches the result of property lookups to avoid redoing expensive lookups.

```
 Inline Caching:
 ===============

 function getX(obj) {
   return obj.x;   // Where is 'x' in memory?
 }

 First call:  getX({x: 1, y: 2})
   - V8 looks up where 'x' is in this object's hidden class
   - Finds: x is at offset 0
   - CACHES this: "for objects with hidden class C2, x is at offset 0"

 Second call: getX({x: 10, y: 20})  // same shape!
   - V8 checks: does this object have hidden class C2? YES!
   - Uses cached offset 0 directly -- no lookup needed!
   - This is called MONOMORPHIC (one shape) -- FASTEST

 States of Inline Cache:
 +------------------+--------------------------------------+
 | State            | Description                          |
 +------------------+--------------------------------------+
 | Uninitialized    | No type feedback yet                 |
 | Monomorphic      | Always sees ONE shape -- FASTEST     |
 | Polymorphic      | Sees 2-4 shapes -- still OK          |
 | Megamorphic      | Sees 5+ shapes -- SLOW, no caching   |
 +------------------+--------------------------------------+
```

### 8. Call Stack + Memory Heap

```
 V8 Memory Model:
 =================

 +--------------------------------------------------+
 |                    V8 Engine                      |
 |                                                   |
 |   +----------------+     +--------------------+  |
 |   |   CALL STACK    |     |    MEMORY HEAP      |  |
 |   |                |     |                    |  |
 |   | Stores:        |     | Stores:            |  |
 |   | - Primitive     |     | - Objects          |  |
 |   |   values        |     | - Functions        |  |
 |   | - Function      |     | - Arrays           |  |
 |   |   execution     |     | - Closures         |  |
 |   |   contexts      |     |                    |  |
 |   | - References    |     | (unstructured      |  |
 |   |   to heap       |     |  memory region)    |  |
 |   |   objects        |     |                    |  |
 |   |                |     | GC manages this     |  |
 |   | (structured,   |     |                    |  |
 |   |  LIFO)         |     |                    |  |
 |   +----------------+     +--------------------+  |
 +--------------------------------------------------+
```

---

## Code Examples

### Example 1: Seeing the Effects of JIT (Conceptual)

```js
// This function will be identified as "hot" by the profiler
function sum(a, b) {
  return a + b;
}

// Called thousands of times with integers
// V8's TurboFan will optimize this for integer addition
for (let i = 0; i < 100000; i++) {
  sum(i, i + 1);
}

// Now calling with strings -- forces DEOPTIMIZATION
// V8 assumed a and b were always integers, but now they're strings
sum("hello", "world");

// Lesson: Consistent types help V8 optimize your code.
// Mixing types causes deoptimization penalties.
```

### Example 2: Hidden Class Optimization

```js
// GOOD: Properties added in consistent order
function createPoint(x, y) {
  const point = {};
  point.x = x;  // Hidden class transition: C0 -> C1
  point.y = y;  // Hidden class transition: C1 -> C2
  return point;
}

const p1 = createPoint(1, 2);  // Hidden class: C2
const p2 = createPoint(3, 4);  // Hidden class: C2 (SAME - optimizable!)
const p3 = createPoint(5, 6);  // Hidden class: C2 (SAME - optimizable!)
// V8 is happy! All points share the same hidden class.


// BAD: Properties added in different order
function createPointBad(x, y, flag) {
  const point = {};
  if (flag) {
    point.y = y;  // C0 -> C1_y
    point.x = x;  // C1_y -> C2_yx
  } else {
    point.x = x;  // C0 -> C1_x
    point.y = y;  // C1_x -> C2_xy
  }
  return point;
}
// Different hidden classes! V8 cannot optimize property access.
```

### Example 3: Why `delete` Is Bad for Performance

```js
// Avoid using 'delete' on objects when possible
const obj = { x: 1, y: 2, z: 3 };
// obj has hidden class with x, y, z

delete obj.y;
// This CHANGES the hidden class!
// V8 falls back to a slower "dictionary mode" for property lookups
// Instead, set the property to undefined if you want to "remove" it:

const obj2 = { x: 1, y: 2, z: 3 };
obj2.y = undefined;  // Hidden class stays the same, much faster
```

### Example 4: Illustrating Garbage Collection

```js
function createData() {
  const largeArray = new Array(1000000).fill("data");
  // largeArray is a local variable
  // When createData() returns, largeArray has no references
  // It becomes eligible for garbage collection
  return largeArray.length;
}

const length = createData();
// At this point, the large array is unreachable
// The GC will reclaim its memory during the next collection cycle

// ---------------------------------------------------------

// Memory Leak Example -- Accidental global variable
function leakyFunction() {
  leakedVariable = new Array(1000000).fill("leak");
  // No 'let', 'const', or 'var'!
  // This creates a property on the global object
  // It will NEVER be garbage collected until the page is closed
}
leakyFunction();
// window.leakedVariable now exists and holds a huge array
```

### Example 5: Closures and Memory

```js
function outer() {
  const bigData = new Array(1000000).fill("x");

  return function inner() {
    // inner() has a closure over outer()'s scope
    // bigData is referenced by the closure
    // Even after outer() returns, bigData is NOT garbage collected
    // because inner() still has a reference to it
    console.log(bigData.length);
  };
}

const fn = outer();
// bigData is still in memory because fn (inner) references it

fn(); // 1000000

// To release the memory:
// fn = null;
// Now inner() is unreachable, and by extension bigData is too
// GC can reclaim the memory
```

---

## Edge Cases & Gotchas

### 1. "Use Strict" and Silent Errors

In sloppy mode, assigning to an undeclared variable creates a global. This causes memory leaks and prevents GC from collecting that data. Always use strict mode.

### 2. eval() Prevents Optimization

V8 cannot optimize functions that contain `eval()` because `eval` can introduce any variable names at runtime, making the scope unpredictable. Avoid `eval()`.

### 3. try/catch Previously Blocked Optimization

In older V8 versions, functions with `try/catch` could not be optimized by TurboFan. Modern V8 handles this well now, but it is worth knowing for interviews.

### 4. Arguments Object Hurts Optimization

Using `arguments` (the special object) in certain patterns prevents optimization. Prefer rest parameters (`...args`) over `arguments`.

### 5. Polymorphic Calls Are Slower

If a function is called with objects of different shapes (different hidden classes), inline caches become polymorphic or megamorphic, and V8 cannot optimize property access as effectively.

---

## Interview Questions with Model Answers

### Q1: Is JavaScript an interpreted or compiled language?

**Model Answer:**

JavaScript is neither purely interpreted nor purely compiled. Modern JavaScript engines use **JIT (Just-In-Time) compilation**, which is a hybrid approach.

Here is how it works in V8 (Chrome's engine):
1. Source code is **parsed** into tokens and then into an **Abstract Syntax Tree (AST)**.
2. The AST is fed to **Ignition** (V8's interpreter), which converts it to **bytecode**. This bytecode starts executing immediately -- this is the "interpreted" part, and it is why JavaScript starts running quickly.
3. A **profiler** monitors execution and identifies "hot" code (code that runs many times).
4. Hot code is sent to **TurboFan** (V8's optimizing compiler), which generates **highly optimized machine code** -- this is the "compiled" part.
5. If the optimizing compiler's assumptions are violated (e.g., a variable was always a number but suddenly receives a string), the optimized code is discarded (**deoptimization**), and execution falls back to bytecode.

So the answer is: **JavaScript uses JIT compilation, combining both interpretation and compilation for optimal performance.**

---

### Q2: What is the V8 engine architecture? Describe the pipeline.

**Model Answer:**

V8's pipeline has these stages:

1. **Parser**: Takes source code and performs lexical analysis, breaking it into tokens (keywords, identifiers, operators, etc.).
2. **AST Generator**: Takes tokens and builds an Abstract Syntax Tree -- a tree data structure representing the syntactic structure of the code.
3. **Ignition (Interpreter)**: Takes the AST and produces bytecode -- an intermediate, platform-independent representation. Bytecode is executed immediately, giving fast startup.
4. **Profiler / Type Feedback**: As bytecode runs, V8 collects runtime information (type feedback): what types are used, how often functions are called, which branches are taken.
5. **TurboFan (Optimizing Compiler)**: When code is identified as "hot" (executed frequently), TurboFan uses the type feedback to generate highly optimized machine code with assumptions (e.g., "this variable is always an integer").
6. **Deoptimization**: If runtime behavior violates TurboFan's assumptions, the optimized code is discarded and execution falls back to Ignition's bytecode. The profiler then gathers new information, and TurboFan may attempt to re-optimize later.

This pipeline allows V8 to balance fast startup (Ignition) with high peak performance (TurboFan).

---

### Q3: What is garbage collection in JavaScript? How does the Mark-and-Sweep algorithm work?

**Model Answer:**

Garbage collection (GC) is JavaScript's automatic memory management. Developers do not manually allocate or free memory. The engine's GC identifies objects that are no longer needed and reclaims their memory.

**Mark-and-Sweep**:
- **Mark Phase**: Starting from "root" references (the global object, the current call stack, active closures), the GC traverses all reachable objects and marks them as "alive."
- **Sweep Phase**: The GC scans the entire heap memory. Any object that was not marked (i.e., it is unreachable from any root) is considered garbage and its memory is freed.

V8 also uses advanced GC techniques:
- **Generational collection**: Separates objects into "young" and "old" generations. Most objects die young, so frequent, fast collections of the young generation are efficient.
- **Incremental marking**: Instead of pausing JS execution for a full mark phase, marking is done in small increments interleaved with JS execution.
- **Concurrent/Parallel GC**: GC work happens on background threads while JS continues executing on the main thread, reducing pause times.

Common causes of memory leaks include: accidental globals, forgotten timers/intervals, detached DOM references, and closures that hold references to large data unnecessarily.

---

### Q4: What are Hidden Classes and Inline Caching in V8?

**Model Answer:**

**Hidden Classes (also called Maps or Shapes)**: V8 assigns an internal hidden class to every object. Objects with the same properties in the same order share the same hidden class. This allows V8 to use fixed memory offsets for property access instead of hash table lookups, which is much faster.

If you add properties to objects in different orders, they get different hidden classes, and V8 cannot share optimized access code between them.

**Inline Caching**: When code like `obj.x` is executed, V8 caches the hidden class and the offset of property `x`. On subsequent executions:
- If the object has the **same hidden class** (monomorphic), the cached offset is used directly -- extremely fast.
- If **2-4 different hidden classes** are seen (polymorphic), V8 uses a small lookup table -- still okay.
- If **5+ different hidden classes** are seen (megamorphic), V8 gives up on caching -- slow, falls back to generic lookups.

**Practical advice**:
1. Always create objects with the same properties in the same order (e.g., use constructor functions or classes).
2. Avoid adding or deleting properties after creation.
3. Initialize all properties in the constructor, even if the value is `undefined`.
4. Use classes/constructor functions instead of plain object literals when creating many objects of the same shape.

---

### Q5: What are common causes of memory leaks in JavaScript?

**Model Answer:**

1. **Accidental global variables**: Forgetting `let`/`const`/`var` creates a property on `window` (in browsers), which is never GC'd.
   ```js
   function foo() { bar = "leak"; } // implicitly global
   ```

2. **Forgotten timers and callbacks**:
   ```js
   setInterval(() => {
     const data = getData();
     // If this interval is never cleared, data is referenced forever
   }, 1000);
   ```

3. **Detached DOM references**: Keeping JS references to DOM nodes that have been removed from the document. The node stays in memory because JS still references it.

4. **Closures holding unnecessary references**: A closure captures variables from its enclosing scope. If the closure lives long, so do those variables.

5. **Event listeners not cleaned up**: Adding event listeners (especially to global objects like `window`), and never calling `removeEventListener`.

6. **Large data stored in module-level variables**: Variables at the top of a module are effectively permanent for the lifetime of the application.

---

## Key Takeaways

- **Every browser has a JS engine** -- V8 (Chrome/Node.js), SpiderMonkey (Firefox), JavaScriptCore (Safari). All follow the ECMAScript spec.
- **JavaScript is NOT purely interpreted.** Modern engines use **JIT (Just-In-Time) compilation**, which combines interpretation (for fast startup) with compilation (for peak performance).
- **V8's pipeline**: Source Code --> Parser --> Tokens --> AST --> Ignition (Interpreter, Bytecode) --> TurboFan (Optimizing Compiler, Machine Code). There is also Deoptimization back to Bytecode if assumptions fail.
- **Ignition** generates bytecode for fast startup. **TurboFan** generates optimized machine code for frequently executed ("hot") code paths.
- **Deoptimization** occurs when TurboFan's assumptions (e.g., about types) are violated. The engine falls back to bytecode and may re-optimize later.
- **Garbage Collection** uses Mark-and-Sweep: mark all reachable objects from roots, sweep (free) unreachable ones. V8 adds generational GC, incremental marking, and concurrent sweeping for low-latency GC.
- **Hidden Classes** allow V8 to use fixed offsets for property access. Adding properties in the same order keeps objects on the same hidden class chain (fast). Different orders create different hidden classes (slow).
- **Inline Caching** speeds up property lookups by caching the hidden class and offset. Monomorphic (one shape) is fastest; megamorphic (many shapes) is slowest.
- **Write V8-friendly code**: use consistent types, initialize properties in constructors, avoid `delete`, avoid `eval`, prefer rest parameters over `arguments`, and be mindful of closures holding large data.
- **Memory leaks** in JS come from accidental globals, forgotten timers, detached DOM nodes, uncleared event listeners, and closures unnecessarily capturing large data.
