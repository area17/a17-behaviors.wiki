`manageBehaviors` is the runtime that connects your markup to your behavior modules.

It is responsible for:

- loading registered behaviors
- scanning the DOM for `data-behavior` and `data-behavior-lazy`
- creating behavior instances
- destroying them when nodes are removed
- watching for later DOM changes

This is the main API to understand once you are past the first example.

## Typical setup

```javascript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';

document.addEventListener('DOMContentLoaded', () => {
  manageBehaviors.init(Behaviors, {
    breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  });
});
```

## `init(behaviors, options)`

Use `init()` once during application startup.

```javascript
manageBehaviors.init(Behaviors, {
  breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
});
```

What it does:

- stores the behaviors you pass in
- sets up the global observers and listeners
- scans the document for matching behavior declarations

### `behaviors`

Usually this is an object of behavior modules:

```javascript
import * as Behaviors from './behaviors';

manageBehaviors.init(Behaviors, {
  breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
});
```

### `options`

- `breakpoints`
- `dataAttr`
- `lazyAttr`
- `intersectionOptions`
- `dynamicBehaviors`

Example:

```javascript
manageBehaviors.init(Behaviors, {
  breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  dataAttr: 'behavior',
  lazyAttr: 'behavior-lazy',
  intersectionOptions: {
    rootMargin: '20%',
  },
});
```

### `intersectionOptions`

Lazy behaviors use an `IntersectionObserver`.

The default setup uses:

```javascript
{
  rootMargin: '20%',
}
```

You can change that at startup:

```javascript
manageBehaviors.init(Behaviors, {
  breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  intersectionOptions: {
    rootMargin: '50%',
  },
});
```

Use this when you want lazy behaviors to initialize earlier or later as they approach the viewport.

## `add(...)`

Use `add()` when you need to register behaviors after the initial startup.

There are a few supported forms, but these are the most common:

### Add one behavior module

```javascript
import gtm from './behaviors/gtm';

manageBehaviors.add(gtm);
```

### Add a behavior object inline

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

After adding a behavior, the library scans the document again and initializes any matching nodes it finds.

## `scan(node?)`

Use `scan()` when markup has been inserted and you want to explicitly process it.

```javascript
manageBehaviors.scan();
```

That scans the whole document.

You can also scan a subtree:

```javascript
const panel = document.getElementById('ajax-panel');
manageBehaviors.scan(panel);
```

This is useful if you add `data-behavior="foo"` to an existing DOM node without other HTML updates. The library's `MutationObserver` doesn't track data attribute changes.

## `initBehavior(name, node, config?)`

Use `initBehavior()` for targeted initialization of a specific behavior on a specific node.

```javascript
manageBehaviors.initBehavior('gtm', node);
```

This is a lower-level API. Most applications should use `init()` and `scan()` instead.

## Lazy behaviors

Declare lazy behaviors with `data-behavior-lazy`:

```html
<div data-behavior-lazy="mCarousel">
  ...
</div>
```

These are initialized when the node approaches or enters the viewport (using an `IntersectionObserver`).

You can also scope lazy initialization by breakpoint:

```html
<div
  data-behavior-lazy="mCarousel"
  data-mcarousel-lazymedia="lg+"
>
  ...
</div>
```

For the authoring side of this, see [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior).

## Custom data attributes

If your project wants different attribute names, configure them at startup:

```javascript
manageBehaviors.init(Behaviors, {
  dataAttr: 'action',
  lazyAttr: 'action-lazy',
  breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
});
```

Markup would then use:

```html
<button data-action="showAlert">Click me</button>
```

## Breakpoints

Responsive behavior features depend on the breakpoint system you pass to `manageBehaviors.init()`.

The library expects your CSS to expose the current breakpoint. The usual setup is documented in [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started).

## Debugging in development

If you expose `manageBehaviors` globally, it is easier to inspect behavior state in the browser console.

```javascript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';

window.A17 = window.A17 || {};

document.addEventListener('DOMContentLoaded', () => {
  window.A17.behaviors = manageBehaviors;
  window.A17.behaviors.init(Behaviors, {
    breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  });
});
```

In development mode, the runtime exposes extra helpers for inspecting loaded and active behaviors.

For the full list, see [Behavior Debugging](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging).

## Related pages

- [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started)
- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
- [Behavior Patterns](https://github.com/area17/a17-behaviors/wiki/Behavior-Patterns)
- [Vite and Webpack Setup](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup)
