# Core Concepts

[AREA 17](http://www.area17.com/) has been using `data-behavior` bindings to link JavaScript functions to DOM nodes since 2012. This approach was originally inspired by [ElementalJS](https://github.com/elementaljs/elementaljs), introduced to us by [Adam Berlin](https://github.com/berlin-ab) and [John Barker](https://github.com/j16r).

## Goals of Behaviors

- Clearly and easily link JavaScript functions to DOM nodes
- Support code splitting for performance
- Maintain a low learning curve
- Provide a clear structure for DOM interactions
- Work seamlessly with modular design systems
- Avoid repetitive `if (targetNode) doThing()` checks
- Make development more maintainable and consistent

This wiki covers behavior options, lazy behaviors, dynamic imports, setup, and debugging.

---

## Library Overview

The library includes three core functions:

- **`manageBehaviors`** – Watches the DOM and triggers lifecycle methods as elements are added, removed, or enter/exit the viewport.
- **`createBehavior`** – Converts a structured object into a behavior with scoped methods and lifecycle hooks.
- **`extendBehavior`** – Allows you to modify or extend an existing behavior.

---

## How It Works

`manageBehaviors` uses:

- `MutationObserver` – Tracks DOM changes (add/remove)
- `IntersectionObserver` – Detects when elements enter/exit the viewport
- Debounced `resize` listener – Reacts to layout changes and breakpoint shifts

These allow behaviors to be initialized and destroyed at the right time without manual checks.

---

## Key Features

### Behavior Collection Methods *(v0.3.0+)*

You can now easily add or remove auto-cleaning event listeners to a collection of DOM nodes.
See: [Anatomy of a Behavior – Collection Methods](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#behavior-collection-methods)

### Extending Behaviors *(v0.4.0+)*

Behaviors can be extended with additional methods or properties by importing one into another.
See: [Extending a Behavior](https://github.com/area17/a17-behaviors/wiki/Extending-a-behavior)

---

## Types of Behaviors

### 🔹 Critical Behaviors

Imported into your main JavaScript bundle and available immediately. These increase your initial bundle size.

### 🔹 Dynamically Imported Behaviors

Loaded only when needed via Webpack. Once loaded, they are cached and not re-downloaded.

### 🔹 Non-Lazy Behaviors

Initialized immediately when detected in the DOM using `data-behavior`. If the behavior isn’t already loaded, it is dynamically imported before initialization.

### 🔹 Lazy Behaviors

Triggered only when approaching the viewport. Use `data-behavior-lazy`. Behaviors can optionally be tied to breakpoints.

If the behavior is preloaded in your bundle, initialization is instant. If not, it’s imported on demand.

---

## Lazy vs. Dynamic Behavior Comparison

| Use Case                        | Attribute            | In Bundle? | When It Runs                |
|----------------------------------|----------------------|------------|-----------------------------|
| Immediate on DOM detection      | `data-behavior`      | ✅ or ❌    | As soon as node is detected |
| Lazy load near viewport         | `data-behavior-lazy` | ❌         | When near viewport          |
| Lazy load with instant init     | `data-behavior-lazy` | ✅         | When near viewport          |

---

## Dependencies

`a17-behaviors` relies on [`@area17/a17-helpers`](https://www.npmjs.com/package/@area17/a17-helpers) for:

- [`isBreakpoint`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/isBreakpoint.js) – Checks current breakpoint or range (e.g., `isBreakpoint('md')`, `isBreakpoint('md+')`)
- [`purgeProperties`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/purgeProperties.js) – Cleans up behavior state from removed DOM nodes
- [`resized`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/resized.js) – Debounced resize handler that tracks current breakpoint
