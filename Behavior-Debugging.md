## Purpose

This page covers the development-only debugging helpers exposed by `manageBehaviors`.

These helpers are only available when the library is built in development mode.

For the setup needed to expose `manageBehaviors` globally, see [Setup](https://github.com/area17/a17-behaviors/wiki/Setup).

## Expose `manageBehaviors`

If you want to inspect behaviors from the browser console, expose the runtime on `window.A17`.

```javascript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';

window.A17 = window.A17 || {};

document.addEventListener('DOMContentLoaded', () => {
  window.A17.behaviors = manageBehaviors;
  window.A17.behaviors.init(Behaviors, {
    breakpoints: ['sm', 'md', 'lg', 'xl'],
  });
});
```

## What becomes available

In development mode, `window.A17.behaviors` exposes the normal runtime methods plus extra helpers.

Useful ones are:

- `window.A17.behaviors.loaded`
- `window.A17.behaviors.active`
- `window.A17.behaviors.getBehaviors(node)`
- `window.A17.behaviors.getProps('myBehavior', node)`
- `window.A17.behaviors.getProp('myBehavior', node, 'foo')`
- `window.A17.behaviors.setProp('myBehavior', node, 'foo', 'bar')`
- `window.A17.behaviors.callMethod('myBehavior', node, 'alert')('param')`

## What each helper does

### `loaded`

Shows the behavior modules currently loaded in memory.

### `active`

Shows the active behavior instances, keyed by DOM node.

This is often the quickest way to inspect a live behavior's state.

### `getBehaviors(node)`

Returns the active behaviors attached to a specific DOM node.

### `getProps(name, node)`

Returns the full behavior instance for a named behavior on a specific node.

### `getProp(name, node, prop)`

Returns a specific property from a behavior instance.

### `setProp(name, node, prop, value)`

Sets a property on a behavior instance.

This is useful for testing state changes quickly in the console.

### `callMethod(name, node, method)`

Returns a method from the behavior instance so you can call it manually.

## Example

```javascript
const node = document.querySelector('[data-behavior~="mReadMore"]');

window.A17.behaviors.getBehaviors(node);
window.A17.behaviors.getProp('mReadMore', node, 'expanded');
window.A17.behaviors.callMethod('mReadMore', node, 'toggle')();
```

## Related pages

- [Setup](https://github.com/area17/a17-behaviors/wiki/Setup)
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
