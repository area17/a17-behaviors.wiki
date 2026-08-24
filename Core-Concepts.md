## Purpose

This page explains the ideas behind the library.

Use it if you want the mental model, the history, and the main categories of behavior the library supports.

If you want to get started quickly, use [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started) instead.

## Background

[AREA 17](http://www.area17.com/) has been using `data-behavior` bindings to connect JavaScript to DOM nodes since 2012.

This approach was influenced by [ElementalJS](https://github.com/elementaljs/elementaljs), which was introduced to us by [Adam Berlin](https://github.com/berlin-ab) and [John Barker](https://github.com/j16r).


## Goals

The main goals are:

- make it obvious which JavaScript belongs to which DOM node
- keep behavior code modular
- support code splitting and lazy loading
- avoid repetitive setup checks around DOM availability
- keep responsive behavior logic close to the behavior itself
- make dynamic DOM updates easier to handle

## Core pieces

The library has three main parts:

- `manageBehaviors`
- `createBehavior`
- `extendBehavior`

### `manageBehaviors`

The runtime.

It scans the DOM, initializes matching behaviors, destroys them when nodes are removed, and handles lazy behavior setup.

### `createBehavior`

The authoring helper.

It gives you a consistent structure for behavior methods, lifecycle hooks, scoped child lookups, and behavior options.

### `extendBehavior`

The extension helper.

It lets you create a variation of an existing behavior without rewriting the whole thing.

## The mental model

The simplest mental model is:

1. declare behaviors in markup
2. register behavior modules in JavaScript
3. let the runtime connect the two

That stays true whether the behavior is loaded immediately, loaded lazily, or added after the initial page load.

## How the runtime works

`manageBehaviors` relies on a few browser APIs and global events:

- `MutationObserver` to watch for DOM nodes being added or removed
- `IntersectionObserver` to support lazy behavior initialization
- a debounced resize flow to support responsive behavior logic

This is what lets the library respond to real DOM changes instead of forcing you to wire everything manually.

## Types of behavior

There are two useful ways to think about behavior types:

- how the code is loaded
- when the behavior initializes

### How the code is loaded

| Type                           | In Bundle? | Notes                                                                                  |
|--------------------------------|------------|----------------------------------------------------------------------------------------|
| Critical Behaviors             | ✅         | Behaviors passed into `manageBehaviors.init(Behaviors)` as `Behaviors`                 |
| Dynamically Imported Behaviors | ❌         | Dynamically imported when associated DOM node is present in DOM (and behavior required)|

#### Critical behaviors

These are imported into your main application bundle and registered up front.

They are available immediately, but they add to the initial JavaScript payload.

#### Dynamically imported behaviors

These are loaded only when the runtime finds matching markup and needs the behavior.

This helps:

- reduce the size of the initial bundle
- avoid loading code for interactions the user may never reach
- combine well with lazy behavior patterns

This needs build-tool support. For configuration details, see [Vite and Webpack Setup](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup).

### When the behavior initializes

| Type      | Attribute            | When it runs                                                            |
|-----------|----------------------|-------------------------------------------------------------------------|
| Non-Lazy  | `data-behavior`      | On `DOMContentLoaded` or on DOM node insertion                          |
| Lazy.     | `data-behavior-lazy` | When DOM node approaches viewport/is visible in viewport (intersecting) |

#### Non-lazy behaviors

These use `data-behavior` and initialize as soon as the runtime finds them.

That usually means:

- on the first page scan
- or when matching DOM is inserted later

#### Lazy behaviors

These use `data-behavior-lazy` and initialize when the node approaches the viewport.

They can also be scoped by breakpoint.

## Why this pattern works well

This pattern is especially useful in projects with:

- server-rendered HTML
- component-based markup
- progressive enhancement
- DOM inserted after page load
- a mix of critical and non-critical front-end interactions

It keeps the declaration close to the markup while avoiding a large amount of manual JavaScript wiring.

## Dependencies

`a17-behaviors` uses [`@area17/a17-helpers`](https://www.npmjs.com/package/@area17/a17-helpers) for a few pieces of shared utility logic, especially around breakpoints, resize handling, and cleanup.

The most relevant helpers are:

- [`isBreakpoint`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/isBreakpoint.js)
- [`purgeProperties`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/purgeProperties.js)
- [`resized`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/resized.js)

## Related pages

- [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started)
- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
- [Setup](https://github.com/area17/a17-behaviors/wiki/Setup)
