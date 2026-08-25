Use [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior) for the basic authoring flow.

This page covers:

- behavior collections
- `.on()` and `.off()`
- sub-behaviors
- lazy behavior patterns
- responsive behavior patterns
- media-scoped behavior patterns

## Behavior collections

Inside a behavior, the two main collection helpers are:

- `this.getChild(name, context)`
- `this.getChildren(name, context)`

Example markup:

```html
<div data-behavior="mGallery">
  <button data-mgallery-prev>Previous</button>
  <button data-mgallery-next>Next</button>
  <li data-mgallery-item>Slide 1</li>
  <li data-mgallery-item>Slide 2</li>
</div>
```

Example use:

```javascript
init() {
  this.$prev = this.getChild('prev');
  this.$next = this.getChild('next');
  this.$items = this.getChildren('item');
}
```

`getChild()` returns one node.

`getChildren()` returns a collection of nodes.

You can also pass DOM nodes directly:

```javascript
this.$window = this.getChild(window);
this.$documentElement = this.getChild(document.documentElement);
this.$buttons = this.getChild(document.querySelectorAll('button'));
```

## `.on()` and `.off()`

Behavior collections add two helper methods:

- `.on()`
- `.off()`

These helpers make event binding easier and tie listener cleanup to the behavior lifecycle.

Example:

```javascript
init() {
  this.$items = this.getChildren('item');
  this.$items.on('click', this.handleItemClick);
}
```

This is usually cleaner than adding and removing listeners manually in `init()` and `destroy()`.

### Why use them

- listeners are tracked per behavior
- listeners are removed when the behavior is destroyed
- the same handler is not added twice
- collections and single nodes share the same interface

### Manual cleanup

If you need to remove listeners before `destroy()`, use `.off()`:

```javascript
this.$items.off('click', this.handleItemClick);
this.$items.off('click');
this.$items.off();
```

### Browser support note

Automatic cleanup relies on `AbortController` support for event listeners.

If you need older support, use a polyfill or fall back to manual cleanup in `destroy()`.

## Sub-behaviors

Behaviors can start other behaviors with `addSubBehavior()`.

Example:

```javascript
import { createBehavior } from '@area17/a17-behaviors';
import gtm from './gtm';

const mCard = createBehavior(
  'mCard',
  {},
  {
    init() {
      this.addSubBehavior(gtm);
      this.addSubBehavior('trackView');
    },
  }
);
```

This is useful when:

- a parent behavior owns a composed interaction
- a child behavior should be attached deliberately, not discovered separately

It is still an advanced pattern. Most behaviors should stay as a single root behavior unless composition is clearly helping.

## Responsive behavior

If a behavior should only be active at certain breakpoints, scope it in the markup:

```html
<button
  data-behavior="oModalToggle"
  data-omodaltoggle-media="md-"
  data-omodaltoggle-panel="product-sizes"
>
  Product Sizes
</button>
```

In this setup:

- `init()` still runs when the behavior is created
- `enabled()` and `disabled()` control the active state as breakpoints change

For application setup details, see [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started).

## Lazy behaviors

Use `data-behavior-lazy` when a behavior should initialize only when the node approaches the viewport.

```html
<div data-behavior-lazy="mCarousel">
  ...
</div>
```

If the behavior is already loaded, it will initialize when the node intersects.

If it is not loaded yet, the runtime will try to load it first and then initialize it.

For the runtime side of lazy behavior setup, see [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors).

## Lazy behavior media scoping

You can restrict lazy initialization to certain breakpoints:

```html
<div
  data-behavior-lazy="mCarousel"
  data-mcarousel-lazymedia="lg+"
>
  ...
</div>
```

This means the behavior will only initialize when:

- the node approaches the viewport
- the current breakpoint matches `lg+`

If the behavior initializes at a large breakpoint and the viewport later gets smaller, the behavior is not automatically destroyed just because the lazy media condition no longer matches.

If you need active enable/disable behavior across breakpoints, use regular media scoping inside the behavior as well.

## Media scoping

Use `data-[behavior]-media` when a behavior should respond to breakpoints after it has been created.

```html
<button
  data-behavior="oModalToggle"
  data-omodaltoggle-media="md-"
  data-omodaltoggle-panel="product-sizes"
>
  Product Sizes
</button>
```

Example:

```javascript
const oModalToggle = createBehavior(
  'oModalToggle',
  {
    toggle(event) {
      if (!this.isActive) {
        return;
      }

      event.preventDefault();
    },
  },
  {
    init() {
      this.isActive = false;
      this.$node.on('click', this.toggle);
    },
    enabled() {
      this.isActive = true;
    },
    disabled() {
      this.isActive = false;
    },
  }
);
```

In this pattern:

- `init()` still runs
- `enabled()` runs when the breakpoint matches
- `disabled()` runs when it stops matching

## Related pages

- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
- [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started)
- [More examples](https://github.com/area17/a17-behaviors/wiki/More-examples)
