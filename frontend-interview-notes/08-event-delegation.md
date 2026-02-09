# 08 - Event Delegation in JavaScript

## Concept Summary

**Event delegation** is a pattern where, instead of attaching event listeners to individual child elements, you attach a **single event listener** to a **parent element** and use `e.target` to determine which child element triggered the event. This pattern works because of **event bubbling** -- when a child element is clicked, the event bubbles up to the parent where your single handler catches it.

**One-Liner:** "Attach one listener to the parent; let bubbling bring child events to you."

**Real-World Analogy -- Receptionist at a Company:**
Instead of having every employee answer their own phone calls directly, one receptionist answers all calls and routes them. If a new employee joins, the receptionist automatically handles their calls too -- no new phone line needed. Event delegation works the same way: one parent handler routes events to the appropriate child logic.

---

## Core Concepts

### How Event Delegation Works

```
                +-----------------------------------+
                |        PARENT <ul>                |  <-- ONE event listener here
                |  +------+  +------+  +------+    |
                |  | <li> |  | <li> |  | <li> |    |  <-- NO listeners on these
                |  |  A   |  |  B   |  |  C   |    |
                |  +------+  +------+  +------+    |
                +-----------------------------------+

User clicks on <li> B:
  1. Click event fires on <li> B
  2. Event BUBBLES up to <ul> parent
  3. Parent's handler fires
  4. Handler checks e.target --> it is <li> B
  5. Handler executes logic for item B
```

### Why Event Delegation is Powerful

```
+-------+---------------------------------------+------------------------------------+
| #     | Benefit                               | Explanation                        |
+-------+---------------------------------------+------------------------------------+
|  1    | Memory efficient                      | ONE listener instead of N listeners|
|       |                                       | (N = number of children)           |
+-------+---------------------------------------+------------------------------------+
|  2    | Works with dynamic elements           | New children added via JS are      |
|       |                                       | automatically handled -- no need   |
|       |                                       | to attach new listeners            |
+-------+---------------------------------------+------------------------------------+
|  3    | Less code                             | Cleaner, easier to maintain        |
+-------+---------------------------------------+------------------------------------+
|  4    | Simpler cleanup                       | One listener to add/remove instead |
|       |                                       | of tracking and removing many      |
+-------+---------------------------------------+------------------------------------+
|  5    | Better performance at scale           | 1000 items = 1 listener vs 1000    |
|       |                                       | listeners. Significant difference. |
+-------+---------------------------------------+------------------------------------+
```

---

## Code Examples

### Example 1: The Problem -- Individual Listeners (BAD)

```html
<ul id="category-list">
  <li id="laptops">Laptops</li>
  <li id="cameras">Cameras</li>
  <li id="shoes">Shoes</li>
</ul>

<script>
  // BAD APPROACH: Attach a listener to EVERY <li>
  document.querySelectorAll("#category-list li").forEach((li) => {
    li.addEventListener("click", () => {
      console.log("Category selected:", li.id);
    });
  });

  // Problems with this approach:
  // 1. 3 listeners created (more memory usage)
  // 2. If we dynamically add a new <li id="phones">Phones</li>,
  //    it will NOT have a click handler! We would need to manually
  //    attach one every time we add a new item.
  // 3. If the list has 1000 items, we have 1000 listeners.
</script>
```

### Example 2: The Solution -- Event Delegation (GOOD)

```html
<ul id="category-list">
  <li id="laptops">Laptops</li>
  <li id="cameras">Cameras</li>
  <li id="shoes">Shoes</li>
</ul>

<script>
  // GOOD APPROACH: One listener on the parent <ul>
  document.getElementById("category-list").addEventListener("click", (e) => {
    // Check if the clicked element is an <li>
    if (e.target.tagName === "LI") {
      console.log("Category selected:", e.target.id);
    }
  });

  // Benefits:
  // 1. Only 1 listener (regardless of how many <li> items)
  // 2. Dynamically added <li> elements are automatically handled
  // 3. Clean, maintainable code

  // Add a new item dynamically -- it works without any extra setup!
  const newItem = document.createElement("li");
  newItem.id = "phones";
  newItem.textContent = "Phones";
  document.getElementById("category-list").appendChild(newItem);

  // Clicking "Phones" works! Output: "Category selected: phones"
  // No need to attach a new listener.
</script>
```

### Example 3: Dynamic Todo List with Event Delegation

```html
<div id="todo-app">
  <input type="text" id="todo-input" placeholder="Add a task..." />
  <button id="add-btn">Add</button>
  <ul id="todo-list">
    <!-- Items will be added dynamically -->
  </ul>
</div>

<script>
  const input = document.getElementById("todo-input");
  const addBtn = document.getElementById("add-btn");
  const todoList = document.getElementById("todo-list");

  // Add new todo item
  addBtn.addEventListener("click", () => {
    if (input.value.trim()) {
      const li = document.createElement("li");
      li.innerHTML = `
        <span class="todo-text">${input.value}</span>
        <button class="complete-btn" data-action="complete">Done</button>
        <button class="delete-btn" data-action="delete">Delete</button>
      `;
      todoList.appendChild(li);
      input.value = "";
    }
  });

  // EVENT DELEGATION: One listener handles ALL button clicks
  // (including buttons that do not exist yet!)
  todoList.addEventListener("click", (e) => {
    const action = e.target.dataset.action;

    if (action === "complete") {
      const li = e.target.closest("li");
      li.querySelector(".todo-text").style.textDecoration = "line-through";
      console.log("Completed:", li.querySelector(".todo-text").textContent);
    }

    if (action === "delete") {
      const li = e.target.closest("li");
      console.log("Deleted:", li.querySelector(".todo-text").textContent);
      li.remove();
    }
  });

  // Key insight: We NEVER attach listeners to individual <li> items,
  // "Done" buttons, or "Delete" buttons. The parent <ul> handles everything.
  // Even items added in the future work automatically.
</script>
```

### Example 4: Navigation Menu with Event Delegation

```html
<nav id="main-nav">
  <ul>
    <li data-page="home">Home</li>
    <li data-page="about">About</li>
    <li data-page="services">Services</li>
    <li data-page="contact">Contact</li>
  </ul>
</nav>

<script>
  document.getElementById("main-nav").addEventListener("click", (e) => {
    const page = e.target.dataset.page;
    if (page) {
      // Remove active class from all items
      document
        .querySelectorAll("#main-nav li")
        .forEach((li) => li.classList.remove("active"));

      // Add active class to clicked item
      e.target.classList.add("active");

      // Navigate (SPA-style)
      console.log(`Navigating to: ${page}`);
      loadPage(page);
    }
  });
</script>
```

### Example 5: Table Row Selection with Event Delegation

```html
<table id="data-table">
  <thead>
    <tr>
      <th>Name</th>
      <th>Email</th>
      <th>Actions</th>
    </tr>
  </thead>
  <tbody>
    <tr data-id="1">
      <td>Alice</td>
      <td>alice@example.com</td>
      <td><button class="edit-btn">Edit</button> <button class="del-btn">Delete</button></td>
    </tr>
    <tr data-id="2">
      <td>Bob</td>
      <td>bob@example.com</td>
      <td><button class="edit-btn">Edit</button> <button class="del-btn">Delete</button></td>
    </tr>
    <!-- Potentially hundreds of rows loaded from API -->
  </tbody>
</table>

<script>
  const tbody = document.querySelector("#data-table tbody");

  // ONE listener for ALL rows and ALL buttons
  tbody.addEventListener("click", (e) => {
    const row = e.target.closest("tr");
    if (!row) return;

    const id = row.dataset.id;

    if (e.target.classList.contains("edit-btn")) {
      console.log(`Edit user with ID: ${id}`);
      openEditModal(id);
    } else if (e.target.classList.contains("del-btn")) {
      console.log(`Delete user with ID: ${id}`);
      row.remove();
    } else {
      // Clicked on the row itself (not a button) -- select the row
      row.classList.toggle("selected");
      console.log(`Toggled selection for ID: ${id}`);
    }
  });

  // With 500 rows, 2 buttons per row:
  // Without delegation: 500 rows * 2 buttons = 1000+ listeners
  // With delegation: 1 listener. Done.
</script>
```

---

## The Critical Role of `e.target.closest()`

### The Problem: Nested Elements Inside Clickable Items

```html
<ul id="user-list">
  <li class="user-card" data-id="1">
    <img src="avatar1.png" class="avatar" />
    <div class="info">
      <strong class="name">Alice Johnson</strong>
      <span class="email">alice@example.com</span>
    </div>
  </li>
  <li class="user-card" data-id="2">
    <img src="avatar2.png" class="avatar" />
    <div class="info">
      <strong class="name">Bob Smith</strong>
      <span class="email">bob@example.com</span>
    </div>
  </li>
</ul>
```

```js
// FRAGILE APPROACH: Checking only e.target
document.getElementById("user-list").addEventListener("click", (e) => {
  if (e.target.classList.contains("user-card")) {
    console.log("User ID:", e.target.dataset.id);
  }
});

// PROBLEM: If the user clicks on the <strong> name or <img> avatar,
// e.target is the <strong> or <img>, NOT the <li class="user-card">!
//
// Click on "Alice Johnson" text:
//   e.target = <strong class="name">   <-- Does NOT have class "user-card"!
//   Condition fails. Nothing happens. BUG!
```

### The Solution: `e.target.closest()`

```js
// ROBUST APPROACH: Use .closest() to find the matching ancestor
document.getElementById("user-list").addEventListener("click", (e) => {
  const card = e.target.closest(".user-card");
  if (card) {
    console.log("User ID:", card.dataset.id);
  }
});

// How .closest() works:
// It starts from e.target and walks UP the DOM tree looking for an element
// that matches the selector. If e.target itself matches, it returns e.target.
// If no match is found, it returns null.
//
// Click on <strong class="name">:
//   e.target = <strong>
//   e.target.closest(".user-card") = <li class="user-card">  (found it!)
//   card.dataset.id = "1"   --> Works correctly!
//
// Click on <img class="avatar">:
//   e.target = <img>
//   e.target.closest(".user-card") = <li class="user-card">  (found it!)
//   Works correctly!
//
// Click on the <ul> itself (outside any <li>):
//   e.target = <ul>
//   e.target.closest(".user-card") = null  (no match)
//   Condition fails gracefully. Correct behavior!
```

### Visual: How `.closest()` Traverses the DOM

```
Click happens on <span class="email">:

    <ul id="user-list">                   .closest(".user-card")
        |                                    searches UP from here:
    <li class="user-card" data-id="1">         ^
        |                                      |   FOUND! Returns this <li>
    <div class="info">                         ^
        |                                      |
    <span class="email">  <-- e.target         |
                              starts here -----+
```

**Rule of Thumb:** Always use `e.target.closest()` for event delegation. Never check `e.target` directly unless you are certain there are no nested elements.

---

## Handling Events That Don't Bubble

Some events do not bubble and therefore cannot be used directly with event delegation:

```js
// focus and blur do NOT bubble:
parentForm.addEventListener("focus", (e) => {
  highlightInput(e.target);   // NEVER fires for child inputs!
});

// SOLUTION: Use focusin/focusout (they DO bubble)
parentForm.addEventListener("focusin", (e) => {
  highlightInput(e.target);   // Works! focusin bubbles.
});

parentForm.addEventListener("focusout", (e) => {
  removeHighlight(e.target);  // Works! focusout bubbles.
});

// mouseenter/mouseleave do NOT bubble:
parentList.addEventListener("mouseenter", (e) => {
  // Never fires for child elements!
});

// SOLUTION: Use mouseover/mouseout (they DO bubble)
parentList.addEventListener("mouseover", (e) => {
  const item = e.target.closest(".list-item");
  if (item) highlightItem(item);    // Works!
});
```

---

## CSS `pointer-events: none` Trick

When child elements inside a clickable item cause `e.target` issues, you can use CSS to make them "invisible" to pointer events:

```css
.card {
  cursor: pointer;
}

/* All child elements pass click events through to .card */
.card > * {
  pointer-events: none;
}
```

```html
<div class="card" data-id="1">
  <img src="photo.jpg" />       <!-- pointer-events: none -->
  <h3>Title</h3>                <!-- pointer-events: none -->
  <p>Description</p>            <!-- pointer-events: none -->
</div>
```

```js
// Now e.target is ALWAYS the .card, never its children
container.addEventListener("click", (e) => {
  if (e.target.classList.contains("card")) {
    console.log("Card ID:", e.target.dataset.id);   // Always works!
  }
});
```

**Caveat:** This disables pointer events on ALL children. If children need their own interactions (buttons, links inside the card), use `e.target.closest()` instead.

---

## Performance: Individual Listeners vs Delegation

### Memory Comparison

```
Scenario: Product catalog with 1000 items, each with a "Buy" button.

INDIVIDUAL LISTENERS:
  - 1000 event listener objects in memory
  - 1000 closures (each referencing its product data)
  - Each listener registered in the browser's event system
  - Adding/removing items requires manual listener management
  - Memory: ~1000 * (listener overhead) = significant

DELEGATED (1 listener):
  - 1 event listener object
  - 1 closure
  - Minimal overhead regardless of item count
  - Adding/removing items requires no listener management
  - Memory: negligible

Rough performance numbers:
  +-------------------+-------------------+-------------------+
  | # of items        | Individual        | Delegated         |
  +-------------------+-------------------+-------------------+
  | 10                | ~10 listeners     | 1 listener        |
  |                   | (negligible diff) | (negligible diff) |
  +-------------------+-------------------+-------------------+
  | 100               | ~100 listeners    | 1 listener        |
  |                   | (minor overhead)  | (zero overhead)   |
  +-------------------+-------------------+-------------------+
  | 1,000             | ~1000 listeners   | 1 listener        |
  |                   | (noticeable)      | (zero overhead)   |
  +-------------------+-------------------+-------------------+
  | 10,000            | ~10000 listeners  | 1 listener        |
  |                   | (significant!)    | (zero overhead)   |
  +-------------------+-------------------+-------------------+
```

### Initialization Time

```js
// Individual listeners: O(n) to set up
for (let i = 0; i < 1000; i++) {
  items[i].addEventListener("click", handler);   // 1000 addEventListener calls
}

// Delegated: O(1) to set up
container.addEventListener("click", handler);     // 1 addEventListener call
```

---

## React and Event Delegation

React uses event delegation internally. Understanding this helps in interviews:

```
React's Approach (simplified):

  Traditional DOM:           React (v17+):

  <div>                      <div id="root">        <-- React attaches its
    <button onClick>            <div>                    listener HERE (root)
    <button onClick>              <button>
    <button onClick>              <button>
  </div>                         <button>
  (3 real listeners)           </div>
                              </div>
                              (1 real listener on #root, handles all events)
```

```jsx
// When you write this in React:
function App() {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id} onClick={() => handleClick(item.id)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
}

// React does NOT attach a click listener to each <li>.
// Instead, React attaches ONE listener to the root container
// and uses its synthetic event system to determine which
// component's handler to call.
//
// This is event delegation happening behind the scenes!
// React v16: delegated to document
// React v17+: delegated to the root DOM container (#root)
```

### Why React Changed from `document` to Root (v17)

```
React v16:
  document  <-- ALL React events delegated here
    |
  #root
    |
  <App />

Problem: If you have multiple React apps on the same page,
or mix React with non-React code, event delegation on
`document` can cause conflicts.

React v17+:
  document
    |
  #root  <-- React events delegated here instead
    |
  <App />

Benefit: Each React root manages its own events independently.
No conflicts between multiple React apps or non-React code.
```

---

## Common Delegation Patterns

### Pattern 1: Action Buttons with `data-action`

```html
<div id="toolbar">
  <button data-action="bold">B</button>
  <button data-action="italic">I</button>
  <button data-action="underline">U</button>
  <button data-action="strikethrough">S</button>
</div>

<script>
  const actions = {
    bold: () => document.execCommand("bold"),
    italic: () => document.execCommand("italic"),
    underline: () => document.execCommand("underline"),
    strikethrough: () => document.execCommand("strikethrough"),
  };

  document.getElementById("toolbar").addEventListener("click", (e) => {
    const action = e.target.closest("[data-action]")?.dataset.action;
    if (action && actions[action]) {
      actions[action]();
    }
  });
</script>
```

### Pattern 2: Form with Dynamic Fields

```html
<form id="dynamic-form">
  <div class="field-group">
    <input type="text" name="field_1" placeholder="Field 1" />
    <button type="button" class="remove-field">X</button>
  </div>
</form>
<button id="add-field">+ Add Field</button>

<script>
  let fieldCount = 1;

  // Add new field
  document.getElementById("add-field").addEventListener("click", () => {
    fieldCount++;
    const group = document.createElement("div");
    group.className = "field-group";
    group.innerHTML = `
      <input type="text" name="field_${fieldCount}" placeholder="Field ${fieldCount}" />
      <button type="button" class="remove-field">X</button>
    `;
    document.getElementById("dynamic-form").appendChild(group);
  });

  // Event delegation: handle all remove buttons (present AND future)
  document.getElementById("dynamic-form").addEventListener("click", (e) => {
    if (e.target.closest(".remove-field")) {
      const fieldGroup = e.target.closest(".field-group");
      fieldGroup.remove();
      console.log("Field removed");
    }
  });

  // Without delegation, we would need to attach a listener to EACH
  // remove button EVERY TIME we add a new field. Messy and error-prone.
</script>
```

### Pattern 3: Accordion/Collapsible Sections

```html
<div id="accordion">
  <div class="section">
    <div class="section-header" data-section="1">Section 1</div>
    <div class="section-body">Content for section 1...</div>
  </div>
  <div class="section">
    <div class="section-header" data-section="2">Section 2</div>
    <div class="section-body">Content for section 2...</div>
  </div>
  <div class="section">
    <div class="section-header" data-section="3">Section 3</div>
    <div class="section-body">Content for section 3...</div>
  </div>
</div>

<script>
  document.getElementById("accordion").addEventListener("click", (e) => {
    const header = e.target.closest(".section-header");
    if (header) {
      const body = header.nextElementSibling;
      body.classList.toggle("collapsed");

      // Optional: close all other sections
      document.querySelectorAll(".section-body").forEach((b) => {
        if (b !== body) b.classList.add("collapsed");
      });
    }
  });
</script>
```

---

## Edge Cases & Gotchas

### Gotcha 1: Event Delegation Does Not Work for Non-Bubbling Events

```js
// focus does NOT bubble -- delegation fails silently
form.addEventListener("focus", (e) => {
  addHighlight(e.target);   // NEVER fires for child inputs
});

// FIX: Use focusin (bubbles) or capture phase
form.addEventListener("focusin", (e) => {
  addHighlight(e.target);   // Works!
});

// Alternative: use capturing
form.addEventListener("focus", (e) => {
  addHighlight(e.target);   // Works with capture!
}, true);   // true = capturing phase
```

### Gotcha 2: `e.target` Can Be a Deeply Nested Child

```html
<li class="menu-item">
  <a href="#">
    <span class="icon">
      <svg>...</svg>       <!-- User might click HERE -->
    </span>
    <span class="label">Dashboard</span>
  </a>
</li>
```

```js
// WRONG: checking e.target directly
menuList.addEventListener("click", (e) => {
  if (e.target.classList.contains("menu-item")) {
    // Fails if user clicks on <svg>, <span>, or <a>
  }
});

// CORRECT: use .closest()
menuList.addEventListener("click", (e) => {
  const item = e.target.closest(".menu-item");
  if (item) {
    // Works regardless of which nested element was clicked
  }
});
```

### Gotcha 3: stopPropagation on a Child Breaks Delegation

```js
// If any child stops propagation, the parent's delegated handler never fires
childButton.addEventListener("click", (e) => {
  e.stopPropagation();   // Event never reaches the parent!
});

parentContainer.addEventListener("click", (e) => {
  // This handler will NEVER fire for clicks on childButton
  // Because childButton stopped propagation.
});

// Lesson: Be very careful with stopPropagation when using delegation.
// It can silently break delegated handlers higher up.
```

### Gotcha 4: Delegation to `document` vs Specific Parent

```js
// OVERLY BROAD: delegating to document
document.addEventListener("click", (e) => {
  if (e.target.closest(".product-card")) {
    handleProductClick(e);
  }
});
// Problems:
// - EVERY click on the page invokes this handler
// - Harder to remove/clean up
// - Can conflict with other document-level handlers

// BETTER: delegate to the closest meaningful parent
const productGrid = document.getElementById("product-grid");
productGrid.addEventListener("click", (e) => {
  const card = e.target.closest(".product-card");
  if (card) {
    handleProductClick(card);
  }
});
// Benefits:
// - Only fires for clicks within the product grid
// - Easy to remove: productGrid.removeEventListener(...)
// - Scoped and predictable
```

### Gotcha 5: `tagName` is Uppercase

```js
// WRONG:
if (e.target.tagName === "li") { ... }     // Never matches!

// CORRECT:
if (e.target.tagName === "LI") { ... }     // tagName returns UPPERCASE

// ALTERNATIVELY (case-insensitive):
if (e.target.matches("li")) { ... }        // .matches() uses CSS selectors
```

---

## Interview Questions with Model Answers

### Q1: "What is event delegation? How does it work?"

**Model Answer:**

"Event delegation is a pattern where we attach a single event listener to a parent element instead of individual listeners on each child element. It works because of event bubbling -- when a user clicks a child element, the click event bubbles up to the parent, where our handler catches it.

Inside the handler, we use `e.target` (or more robustly, `e.target.closest()`) to identify which child element was actually clicked, and then execute the appropriate logic.

For example, instead of attaching click handlers to 100 list items, I attach one handler to the `<ul>`. When any `<li>` is clicked, the event bubbles to the `<ul>`, and I check `e.target.closest('li')` to determine which item was clicked."

---

### Q2: "What are the advantages of event delegation?"

**Model Answer:**

"Event delegation has three primary advantages:

**1. Memory efficiency:** Instead of creating N event listeners for N elements (each consuming memory for the listener object and its closure), we use just one. This matters significantly for large lists, tables, or grids with hundreds or thousands of items.

**2. Dynamic element support:** When new elements are added to the DOM dynamically (via JavaScript), they are automatically covered by the delegated handler. Without delegation, we would need to manually attach listeners to every new element as it is created -- error-prone and tedious.

**3. Simpler code and cleanup:** One listener to add, one to remove. No need to track references to individual handlers. No risk of forgetting to detach listeners from elements that are removed, which could cause memory leaks."

---

### Q3: "Can you implement event delegation for a todo list where items can be added and deleted dynamically?"

**Model Answer:**

```js
// HTML:
// <ul id="todo-list"></ul>
// <input id="todo-input" /> <button id="add-btn">Add</button>

const todoList = document.getElementById("todo-list");
const input = document.getElementById("todo-input");
const addBtn = document.getElementById("add-btn");

// Add new todos
addBtn.addEventListener("click", () => {
  if (input.value.trim()) {
    const li = document.createElement("li");
    li.innerHTML = `
      <span>${input.value}</span>
      <button class="delete-btn">Delete</button>
    `;
    todoList.appendChild(li);
    input.value = "";
  }
});

// EVENT DELEGATION: handle all delete clicks with one listener
todoList.addEventListener("click", (e) => {
  const deleteBtn = e.target.closest(".delete-btn");
  if (deleteBtn) {
    const li = deleteBtn.closest("li");
    li.remove();
  }
});

// This works for all items -- present and future.
// Every new item added via the Add button is automatically
// covered by the delegated listener on <ul>.
```

---

### Q4: "Why do we use `e.target.closest()` instead of checking `e.target` directly?"

**Model Answer:**

"When using event delegation, the element we care about (like a list item or button) might contain nested child elements -- icons, spans, images, etc. When the user clicks on one of these nested children, `e.target` is the child element, not the parent element we are interested in.

`e.target.closest(selector)` solves this by traversing **up** the DOM from `e.target`, looking for the nearest ancestor (or `e.target` itself) that matches the CSS selector. If the click landed anywhere inside the target element, `.closest()` finds it reliably.

For example, if a list item contains `<img>` and `<span>` children, clicking the image gives `e.target = img`. But `e.target.closest('li')` correctly returns the `<li>` parent. Without `.closest()`, we would miss these clicks entirely."

---

### Q5: "How does React use event delegation internally?"

**Model Answer:**

"React uses event delegation as a core part of its architecture. Instead of attaching DOM event listeners to every component that has an `onClick` or `onChange` prop, React attaches a single event listener at the root of the React application.

When a DOM event occurs, it bubbles up to the root, where React's handler intercepts it. React then determines which component's handler should be called using its internal fiber tree, creates a synthetic event object (which normalizes browser differences), and calls the appropriate handler.

In React v16 and earlier, this delegation happened on the `document` object. In React v17 and later, it was changed to the root DOM container (the element you pass to `createRoot()`). This change was made to better support multiple React roots on the same page and to avoid conflicts with non-React code that also listens on `document`."

---

## Key Takeaways

- **Event delegation** leverages event bubbling to handle events from many children with a **single parent listener**. It is one of the most important DOM patterns to know.
- **Three core benefits:** memory efficiency, automatic handling of dynamically added elements, and simpler code/cleanup.
- **Always use `e.target.closest(selector)`** instead of checking `e.target` directly. Child elements nested inside clickable items can cause `e.target` to be an unexpected element.
- **Choose the right parent** for delegation. Prefer the closest meaningful ancestor over `document`. Delegating to `document` is too broad and can cause conflicts.
- Events that **do not bubble** (focus, blur, mouseenter, mouseleave) cannot use standard delegation. Use their **bubbling alternatives** (focusin, focusout, mouseover, mouseout) or the **capture phase**.
- Be careful with **`e.stopPropagation()`** on child elements -- it silently breaks delegated handlers on ancestors.
- **`tagName` returns UPPERCASE** strings. Use `e.target.matches(selector)` or `e.target.closest(selector)` for more reliable checks than comparing `tagName`.
- **CSS `pointer-events: none`** on child elements can force `e.target` to be the parent, but it disables all interactivity on those children. Use `.closest()` for more flexibility.
- **React uses event delegation internally** -- one listener on the root handles all component events via synthetic events.
- At scale (hundreds or thousands of elements), event delegation provides **significant memory and performance improvements** over individual listeners.
