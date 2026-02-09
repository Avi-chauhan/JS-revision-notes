# 19. `async` vs `defer` in Script Loading

## Concept Summary

When the browser parses an HTML document and encounters a `<script>` tag, it faces a critical decision: **when** should it **fetch** (download) the script, and **when** should it **execute** (run) it? The answer depends on which attribute -- `async`, `defer`, or neither -- is placed on the `<script>` tag. Understanding these three loading strategies is essential for optimizing page load performance and avoiding rendering-blocking issues.

- **Normal `<script>`** -- blocks everything; HTML parsing stops while the script is fetched AND executed.
- **`<script async>`** -- fetches in parallel, but pauses HTML parsing to execute the moment the download finishes.
- **`<script defer>`** -- fetches in parallel and waits until the entire HTML document is parsed before executing, preserving DOM order.

---

## Core Concepts

### 1. How the Browser Parses HTML

The browser reads HTML top-to-bottom, building the **DOM tree** as it goes. When it encounters external resources (images, stylesheets, scripts), it must decide how to handle them without breaking the page.

Scripts are special because they can **modify the DOM** (e.g., `document.write()`), so the browser historically had to stop and run them immediately.

---

### 2. Normal `<script>` (No Attribute)

```html
<script src="app.js"></script>
```

**Behavior:**
1. HTML parsing **STOPS** when the `<script>` tag is encountered.
2. The browser sends a network request to **fetch** (download) the script.
3. Once downloaded, the browser **executes** the script immediately.
4. HTML parsing **resumes** only after execution is complete.

```
Timeline:

HTML parsing: ========|                    |====================
                      |                    |
Script fetch:         |======|             |
                             |             |
Script exec:                 |==========|  |
                                           |
                      BLOCKED! No parsing happens here.
```

**Problem:** This is the worst-case scenario for performance. The user sees a blank or partially rendered page while the browser waits for the script to download and execute. If you have multiple scripts in the `<head>`, the page is essentially frozen until all of them finish.

```html
<!-- BAD: All three scripts block parsing sequentially -->
<head>
  <script src="lodash.js"></script>      <!-- blocks -->
  <script src="jquery.js"></script>      <!-- blocks after lodash done -->
  <script src="app.js"></script>         <!-- blocks after jquery done -->
</head>
<body>
  <!-- User sees NOTHING until all 3 scripts load + execute -->
  <h1>Hello World</h1>
</body>
```

---

### 3. `<script async>`

```html
<script async src="analytics.js"></script>
```

**Behavior:**
1. HTML parsing **continues** while the script is fetched in parallel (non-blocking fetch).
2. As soon as the script finishes downloading, HTML parsing **PAUSES**.
3. The script **executes immediately**.
4. HTML parsing **resumes** after execution.

```
Timeline:

HTML parsing: ========|     |==============================
                      |     |
Script fetch:   |===========|
                            |
Script exec:                |===|
                         PAUSE only for execution
```

**Key Characteristics:**
- Scripts execute **in whatever order they finish downloading**, NOT in the order they appear in the HTML.
- If `async` script A appears before `async` script B in the DOM, but B downloads faster, B executes first.
- `async` scripts do **not** wait for the DOM to be fully parsed.
- `async` scripts do **not** wait for other `async` scripts.

```
Multiple async scripts -- execution order is UNPREDICTABLE:

HTML parsing: =====|  |===|    |=============================
                   |  |   |    |
Script A fetch: |=========|    |
Script A exec:            |==| |

Script B fetch: |=====|        |
Script B exec:        |====|  |

B finished downloading first, so B executed first!
Even though A appeared first in the HTML.
```

**When to use `async`:**
- Analytics scripts (Google Analytics, Mixpanel)
- Ad scripts
- Any script that is **completely independent** -- does not depend on the DOM being ready and does not depend on other scripts

```html
<!-- GOOD use of async: independent tracking scripts -->
<script async src="https://www.google-analytics.com/analytics.js"></script>
<script async src="https://connect.facebook.net/sdk.js"></script>
```

---

### 4. `<script defer>`

```html
<script defer src="app.js"></script>
```

**Behavior:**
1. HTML parsing **continues** while the script is fetched in parallel (non-blocking fetch).
2. The script does **NOT** execute when it finishes downloading. It waits.
3. Script execution is **deferred** until the HTML document is **completely parsed**.
4. All `defer` scripts execute in **DOM order** (the order they appear in the HTML).
5. All `defer` scripts execute **BEFORE** the `DOMContentLoaded` event fires.

```
Timeline:

HTML parsing: ==================================================|
                                                                |
Script fetch:    |============|                                 |
                              |  (downloaded, but WAITS)        |
Script exec:                                                    |===|
                                                         After parsing done
```

```
Multiple defer scripts -- execution order is GUARANTEED:

HTML parsing: ==================================================|
                                                                |
Script A fetch:    |============|                               |
Script B fetch:      |=====|                                    |
                                                                |
Script A exec:                                                  |==|
Script B exec:                                                     |==|

Even though B downloaded first, A executes first (DOM order).
```

**Key Characteristics:**
- Guarantees scripts run in the order they appear in the HTML.
- Guarantees the full DOM is available when scripts execute.
- Guarantees scripts run before `DOMContentLoaded`.
- Essentially gives you the "scripts at the bottom of `<body>`" behavior but with parallel downloading.

**When to use `defer`:**
- Scripts that need the full DOM to be available.
- Scripts that depend on each other (e.g., a library and application code that uses it).
- Most application scripts.

```html
<!-- GOOD use of defer: app scripts that depend on each other -->
<head>
  <script defer src="lodash.js"></script>    <!-- executes 1st -->
  <script defer src="utils.js"></script>     <!-- executes 2nd -->
  <script defer src="app.js"></script>       <!-- executes 3rd, can use lodash + utils -->
</head>
<body>
  <!-- User sees content immediately while scripts download in parallel -->
  <h1>Hello World</h1>
</body>
```

---

### 5. Side-by-Side Comparison Table

```
+------------+----------------+-------------------+------------+---------------------------+
| Attribute  | Fetch          | Execute           | Order      | When to Use               |
+------------+----------------+-------------------+------------+---------------------------+
| (none)     | Blocks HTML    | Blocks HTML       | In order   | Small inline scripts,     |
|            | parsing        | parsing           |            | scripts that use          |
|            |                |                   |            | document.write()          |
+------------+----------------+-------------------+------------+---------------------------+
| async      | Parallel       | Interrupts HTML   | Random     | Independent scripts       |
|            | (non-blocking) | parsing when      | (download  | (analytics, ads, widgets) |
|            |                | download finishes  | order)     |                           |
+------------+----------------+-------------------+------------+---------------------------+
| defer      | Parallel       | After HTML fully  | DOM order  | DOM-dependent scripts,    |
|            | (non-blocking) | parsed, before    | (guaranteed| app code, libraries       |
|            |                | DOMContentLoaded  | )          |                           |
+------------+----------------+-------------------+------------+---------------------------+
```

---

### 6. `DOMContentLoaded` and Script Loading

The `DOMContentLoaded` event fires when the initial HTML document has been completely loaded and parsed, without waiting for stylesheets, images, and subframes to finish loading.

```
Normal <script>:
  - DOMContentLoaded fires AFTER all normal scripts have loaded and executed.
  - Normal scripts are part of the parsing process, so parsing cannot complete
    until they are done.

<script defer>:
  - DOMContentLoaded fires AFTER all defer scripts have executed.
  - Order: HTML parsed --> defer scripts execute (DOM order) --> DOMContentLoaded

<script async>:
  - DOMContentLoaded does NOT wait for async scripts.
  - DOMContentLoaded may fire BEFORE or AFTER async scripts execute.
  - You cannot rely on async scripts being ready when DOMContentLoaded fires.
```

```html
<head>
  <script defer src="deferred.js"></script>
  <script async src="analytics.js"></script>
</head>
<body>
  <script>
    document.addEventListener("DOMContentLoaded", () => {
      console.log("DOM ready!");
      // deferred.js is GUARANTEED to have run by now
      // analytics.js may or may NOT have run -- no guarantee
    });
  </script>
</body>
```

---

### 7. `type="module"` Scripts

```html
<script type="module" src="app.mjs"></script>
```

ES module scripts behave like `defer` by default:
- Fetched in parallel (non-blocking).
- Executed after the HTML is fully parsed.
- Executed in DOM order.
- You can add `async` to a module script to make it behave like `async`.

```html
<!-- Module: behaves like defer -->
<script type="module" src="app.mjs"></script>

<!-- Async module: behaves like async -->
<script async type="module" src="analytics.mjs"></script>
```

**Note:** `defer` has no effect on module scripts because they already defer by default. Adding `defer` to a module script is ignored.

---

### 8. Dynamic Script Injection

When you create a script element dynamically via JavaScript:

```js
const script = document.createElement("script");
script.src = "dynamic.js";
document.head.appendChild(script);

// By default, dynamically created scripts behave like ASYNC!
// They fetch in parallel and execute as soon as they download.

// To make them behave like defer (execute in order):
script.async = false;
document.head.appendChild(script);
```

```
Dynamically injected script behavior:

Default (async = true):
  - Behaves like <script async>
  - Executes as soon as downloaded
  - Order is NOT guaranteed

script.async = false:
  - Behaves more like <script defer>
  - Executes in insertion order
  - But does NOT wait for DOMContentLoaded
```

---

## Code Examples

### Example 1: Basic -- Observing Load Order

```html
<!DOCTYPE html>
<html>
<head>
  <title>Script Loading</title>

  <!-- Each script simply logs its name when it executes -->

  <script src="normal.js"></script>
  <!--
    normal.js contains: console.log("Normal script executed");
    HTML parsing STOPS here until normal.js is fetched + executed.
  -->

  <script async src="async-script.js"></script>
  <!--
    async-script.js contains: console.log("Async script executed");
    HTML parsing continues. This will execute whenever it finishes downloading.
  -->

  <script defer src="defer-script.js"></script>
  <!--
    defer-script.js contains: console.log("Defer script executed");
    HTML parsing continues. This will execute AFTER all parsing is done.
  -->
</head>
<body>
  <h1>Hello World</h1>

  <script>
    document.addEventListener("DOMContentLoaded", () => {
      console.log("DOMContentLoaded fired");
    });
  </script>
</body>
</html>

<!--
  Guaranteed output order:
  1. "Normal script executed"       (blocks parsing, runs first)
  2. "Defer script executed"        (runs after parsing, before DOMContentLoaded)
  3. "DOMContentLoaded fired"       (fires after defer scripts)

  "Async script executed" -- could appear ANYWHERE in this sequence.
  It depends entirely on how fast the download completes.
-->
```

### Example 2: Async Order Problem

```html
<head>
  <!-- Suppose jquery.js is 90KB and app.js is 5KB -->
  <script async src="jquery.js"></script>
  <script async src="app.js"></script>
  <!--
    app.js uses jQuery: $("h1").text("Updated!");

    PROBLEM: app.js is smaller, downloads faster, executes first.
    jQuery hasn't loaded yet --> $ is not defined --> ERROR!

    This is why you should NOT use async for scripts that depend
    on each other.
  -->
</head>
```

### Example 3: Defer Guarantees Order

```html
<head>
  <!-- defer guarantees execution in DOM order -->
  <script defer src="jquery.js"></script>
  <script defer src="app.js"></script>
  <!--
    Even though app.js may download first, it WAITS.
    jquery.js executes first (it appears first in DOM).
    app.js executes second --> $ is defined --> works!
  -->
</head>
<body>
  <div id="root"></div>
  <script>
    // This inline script runs during parsing.
    // The defer scripts have NOT run yet at this point.
  </script>
</body>
```

### Example 4: Tricky -- `async` and `defer` Together

```html
<script async defer src="app.js"></script>
<!--
  What happens when BOTH async and defer are present?

  If the browser supports async:
    --> async wins, defer is ignored.

  If the browser does NOT support async (very old browsers):
    --> defer is used as a fallback.

  This pattern was used for backward compatibility in older codebases.
  In modern browsers, async always takes precedence.
-->
```

### Example 5: Inline Scripts Ignore `async` and `defer`

```html
<script async>
  console.log("This is inline");
</script>

<script defer>
  console.log("This is also inline");
</script>

<!--
  BOTH of these execute IMMEDIATELY during parsing.

  async and defer only apply to EXTERNAL scripts (with src attribute).
  For inline scripts, these attributes are completely ignored.
  The browser has nothing to "fetch," so it just executes immediately.
-->
```

### Example 6: Dynamic Script Injection

```js
// Load multiple scripts in guaranteed order
function loadScriptsInOrder(urls) {
  urls.forEach((url) => {
    const script = document.createElement("script");
    script.src = url;
    script.async = false; // Critical! Without this, order is random.
    document.head.appendChild(script);
  });
}

loadScriptsInOrder([
  "lodash.js",   // executes 1st
  "utils.js",    // executes 2nd
  "app.js",      // executes 3rd
]);

// Without script.async = false, whichever downloads first would execute first.
```

### Example 7: Preload + Defer Pattern

```html
<head>
  <!--
    <link rel="preload"> tells the browser to start downloading ASAP
    with high priority, but does NOT execute the script.
    The <script defer> then uses the already-cached file.
  -->
  <link rel="preload" href="heavy-library.js" as="script">
  <script defer src="heavy-library.js"></script>
  <script defer src="app.js"></script>

  <!--
    This pattern starts downloading heavy-library.js immediately
    (preload), while defer ensures it executes after parsing and
    in the correct order. Best of both worlds.
  -->
</head>
```

---

## Edge Cases & Gotchas

1. **`document.write()` in async/defer scripts:**
   Calling `document.write()` from an `async` or `defer` script is ignored by the browser (and may trigger a warning in the console). `document.write()` only works in normal (parser-blocking) scripts because it directly injects content into the HTML parser's stream. Once parsing is done or happening in parallel, the parser stream is no longer available.

2. **`async` on inline scripts has no effect:**
   As shown above, `async` and `defer` only work with external scripts (`src` attribute). Inline `<script>` blocks always execute synchronously during parsing.

3. **`async` on `type="module"` inline scripts DOES work:**
   Unlike regular inline scripts, `<script type="module">` inline scripts CAN use `async`. When you add `async` to an inline module script, it executes as soon as its imports are resolved, without waiting for parsing.
   ```html
   <script async type="module">
     import { setup } from "./setup.mjs";
     setup(); // Runs as soon as import resolves, not waiting for DOM
   </script>
   ```

4. **Defer scripts and the `<body>` bottom pattern:**
   Putting `<script>` at the bottom of `<body>` achieves a similar effect to `defer` (the DOM is mostly built when the script executes). However, `defer` is better because it starts downloading immediately (in `<head>`), while bottom-of-body scripts only start downloading when the parser reaches them.

5. **Network failure with async:**
   If an `async` script fails to download, it silently fails. No parsing interruption occurs. The `error` event fires on the script element, but the page continues rendering.

6. **Multiple `defer` scripts from different domains:**
   The DOM-order guarantee for `defer` applies regardless of where the scripts are hosted. Even if a CDN script takes longer to download, it still executes before a later `defer` script in the DOM.

7. **`defer` in `<body>` vs `<head>`:**
   `defer` works the same whether the script tag is in `<head>` or `<body>`. It always defers execution until parsing is complete. However, best practice is to put `defer` scripts in `<head>` to maximize parallel download time.

---

## Interview Questions with Model Answers

### Q1: What is the difference between `async` and `defer` in script loading?

**Model Answer:**

Both `async` and `defer` allow the browser to continue parsing HTML while the script is being downloaded in parallel, preventing render-blocking. The key differences are in **when** the script executes and **execution order**.

With `async`, the script executes **immediately** when the download completes, pausing HTML parsing. If you have multiple `async` scripts, they execute in **download order** (whichever finishes first runs first), which is unpredictable. Use `async` for independent scripts like analytics that do not depend on the DOM or other scripts.

With `defer`, the script waits until **HTML parsing is fully complete** before executing. Multiple `defer` scripts execute in **DOM order** (the order they appear in the HTML), and they all run before the `DOMContentLoaded` event. Use `defer` for application scripts that need the full DOM or depend on each other.

If both `async` and `defer` are present, `async` takes precedence in modern browsers. Neither attribute has any effect on inline scripts (scripts without a `src` attribute).

---

### Q2: Where should you place `<script>` tags in your HTML and why?

**Model Answer:**

There are two recommended approaches:

**Option 1 (Modern best practice):** Place `<script defer>` tags in the `<head>`. This allows the browser to discover and start downloading the scripts immediately while continuing to parse the HTML. The `defer` attribute ensures scripts do not execute until the DOM is fully parsed, and they execute in order. This gives you the fastest possible download start time with no parsing interruption.

**Option 2 (Traditional approach):** Place `<script>` tags at the bottom of `<body>`, just before `</body>`. This way, the DOM is already built when the scripts execute. However, this approach is slightly worse because the browser does not discover the scripts until it has parsed all the way to the bottom, meaning download starts later.

For independent third-party scripts (analytics, ads), use `<script async>` in the `<head>`.

Avoid placing normal `<script>` (no attribute) in the `<head>` because it blocks HTML parsing and rendering, leading to a blank page while scripts load.

---

### Q3: Can you explain what happens when the browser encounters `<script defer src="app.js">` during HTML parsing?

**Model Answer:**

When the browser's HTML parser encounters `<script defer src="app.js">`, the following sequence occurs:

1. The parser notes the script and initiates a **parallel download** for `app.js`. This happens in the background without interrupting parsing.
2. HTML parsing **continues uninterrupted** as if the script tag was not there.
3. Once the entire HTML document is parsed (the DOM tree is fully constructed), the browser checks for any `defer` scripts that have been downloaded.
4. All `defer` scripts are executed in the **order they appeared in the DOM** (not download completion order).
5. After all `defer` scripts have executed, the `DOMContentLoaded` event fires.

If `app.js` has not finished downloading by the time parsing is complete, the browser waits for the download to finish before executing it. If it finished downloading earlier, it just sits ready until parsing completes.

---

### Q4: Why would using `async` for jQuery and your app code be a bad idea?

**Model Answer:**

Using `async` for both jQuery and application code that depends on jQuery is dangerous because `async` does not guarantee execution order. Scripts execute as soon as they finish downloading, and since your application code file is likely smaller than jQuery, it will probably download and execute first. At that point, jQuery has not loaded yet, so any call to `$()` or `jQuery()` will throw a `ReferenceError: $ is not defined`.

The correct approach is to use `defer` for both scripts. `defer` guarantees that scripts execute in DOM order -- jQuery first, then your application code -- while still downloading both in parallel without blocking HTML parsing.

```html
<!-- WRONG -->
<script async src="jquery.js"></script>
<script async src="app.js"></script>   <!-- May execute before jQuery! -->

<!-- CORRECT -->
<script defer src="jquery.js"></script>
<script defer src="app.js"></script>   <!-- Guaranteed to execute after jQuery -->
```

---

### Q5: How do `type="module"` scripts behave compared to `defer` scripts?

**Model Answer:**

ES module scripts (`<script type="module">`) behave like `defer` by default. They are fetched in parallel without blocking HTML parsing and execute after the document is fully parsed, in DOM order. You do not need to add `defer` to a module script -- it is redundant and ignored.

Key differences from regular `defer` scripts:

1. Module scripts are **always in strict mode** (`"use strict"` is implicit).
2. Module scripts have their **own scope** -- top-level variables are not added to the global `window` object.
3. Module scripts are **executed only once**, even if referenced multiple times with the same `src`.
4. Module scripts can use `import` and `export` syntax.
5. You can add `async` to a module script (`<script async type="module">`), which makes it execute as soon as its imports resolve, without waiting for DOM parsing to complete.
6. Module scripts fetch with CORS by default, so the server must send appropriate CORS headers for cross-origin module scripts.

---

## Key Takeaways

- **Normal `<script>` blocks everything.** HTML parsing stops for both fetch and execution. Avoid placing these in `<head>` for external scripts.
- **`async` fetches in parallel but interrupts parsing to execute.** Execution order is non-deterministic (based on download completion). Use only for truly independent scripts.
- **`defer` fetches in parallel and waits for parsing to finish.** Execution order matches DOM order. This is the best default choice for most application scripts.
- **`defer` scripts run before `DOMContentLoaded`; `async` scripts have no such guarantee.** If you rely on `DOMContentLoaded`, your `defer` scripts will have already executed.
- **`async` and `defer` only apply to external scripts** (those with a `src` attribute). Inline scripts always execute immediately.
- **`type="module"` scripts are deferred by default.** No need to add `defer` explicitly.
- **Best practice: Use `<script defer>` in `<head>`.** This maximizes parallel download time while ensuring the DOM is ready and scripts run in order.
- **For dynamically created scripts, set `script.async = false`** to ensure they execute in insertion order rather than download order.
- **Never use `async` for scripts that depend on each other** -- the execution order is unpredictable and will lead to race conditions.
