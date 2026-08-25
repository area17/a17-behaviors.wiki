## Exports

The package exports:

- `manageBehaviors`
- `createBehavior`
- `extendBehavior`

```javascript
import {
  manageBehaviors,
  createBehavior,
  extendBehavior,
} from '@area17/a17-behaviors';
```

## `createBehavior(name, methods, lifecycle)`

Creates a behavior definition.

See also:

- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
- [Anatomy of a behavior](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior)

```javascript
createBehavior(name, methods, lifecycle);
```

Arguments:

1. `name`
2. `methods`
3. `lifecycle`

### `name`

The behavior name used in markup.

```html
<div data-behavior="mReadMore"></div>
```

### `methods`

An object of custom behavior methods.

These methods are bound to the behavior instance.

### `lifecycle`

An object of lifecycle hooks.

Common hooks:

- `init()`
- `enabled()`
- `disabled()`
- `resized()`
- `mediaQueryUpdated()`
- `intersectionIn()`
- `intersectionOut()`
- `destroy()`

`destroy()` is where you clean up behavior work before the node is removed, especially in PJAX flows, single-page style navigation, or any app that adds and removes HTML after page load.

## Behavior instance API

Inside a behavior, the most commonly used instance properties and methods are:

- `this.$node`
- `this.options`
- `this.getChild(name, context?)`
- `this.getChildren(name, context?)`
- `this.isBreakpoint(query)`
- `this.addSubBehavior(behavior, node?, config?)`

### `this.$node`

The root DOM node the behavior is attached to.

### `this.options`

Behavior options read from data attributes on the root node.

Values are strings unless you convert them yourself.

### `this.getChild(name, context?)`

Returns one behavior-scoped child node.

```javascript
this.$btn = this.getChild('btn');
```

### `this.getChildren(name, context?)`

Returns a behavior-scoped collection of child nodes.

```javascript
this.$items = this.getChildren('item');
```

### Collection helpers

Collections returned by `getChild()` / `getChildren()` may expose:

- `.on(type, handler, options?)`
- `.off(type?, handler?)`

These helpers tie event listeners to the behavior lifecycle.

### `this.isBreakpoint(query)`

Checks the current breakpoint against a query such as:

- `'md'`
- `'md+'`
- `'md-'`

### `this.addSubBehavior(behavior, node?, config?)`

Starts another behavior from the current behavior.

`behavior` can be:

- a behavior module
- a behavior name string

## `extendBehavior(behavior, name, methods, lifecycle)`

Creates a behavior by extending another one.

See also:

- [Extending a behavior](https://github.com/area17/a17-behaviors/wiki/Extending-a-behavior)

```javascript
extendBehavior(behavior, name, methods, lifecycle);
```

Arguments:

1. `behavior`
2. `name`
3. `methods`
4. `lifecycle`

Methods or lifecycle hooks with matching names replace the parent versions.

## `manageBehaviors.init(behaviors, options)`

Initializes the runtime.

See also:

- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)

```javascript
manageBehaviors.init(behaviors, options);
```

What it does:

- stores the behaviors you pass in
- sets up the runtime observers and listeners
- scans the document for matching behavior declarations

### `behaviors`

Usually an object of behavior modules.

```javascript
manageBehaviors.init(Behaviors, {
  breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
});
```

### `options`

Common options:

- `breakpoints`
- `dataAttr`
- `lazyAttr`
- `intersectionOptions`
- `dynamicBehaviors`

## `manageBehaviors.add(...)`

Registers additional behaviors and rescans the document.

See also:

- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)

Supported forms include:

- a single behavior module
- a behavior name plus `methods` and `lifecycle`
- an object of behavior modules

Examples:

```javascript
manageBehaviors.add(gtm);
```

```javascript
manageBehaviors.add(
  'inlineExample',
  {
    sayHello() {
      window.alert('Hello');
    },
  },
  {
    init() {
      this.$node.on('click', this.sayHello);
    },
  }
);
```

## `manageBehaviors.scan(node?)`

Scans a node or the whole document for behavior declarations and initializes missing behavior instances.

See also:

- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)

```javascript
manageBehaviors.scan();
manageBehaviors.scan(node);
```

Use this when behavior markup is inserted or changed outside normal node-addition flows.

## `manageBehaviors.initBehavior(name, node, config?)`

Initializes one named behavior on one node.

See also:

- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)

```javascript
manageBehaviors.initBehavior('gtm', node);
```

This is a lower-level API than `init()` or `scan()`.

## `manageBehaviors.currentBreakpoint`

Returns the current breakpoint.

```javascript
const breakpoint = manageBehaviors.currentBreakpoint;
```

## Development-only helpers

When `process.env.MODE === 'development'`, the runtime also exposes:

- `manageBehaviors.loaded`
- `manageBehaviors.active`
- `manageBehaviors.getBehaviors(node)`
- `manageBehaviors.getProps(name, node)`
- `manageBehaviors.getProp(name, node, prop)`
- `manageBehaviors.setProp(name, node, prop, value)`
- `manageBehaviors.callMethod(name, node, method)`

See also:

- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
- [Behavior Debugging](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging)

## Related pages

- [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started)
- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
- [Behavior Debugging](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging)
