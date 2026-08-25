## Purpose

This page shows the main authoring model for writing behaviors.

If you only need to get started, read [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started) first.

## Basic shape

```html
<div class="m-read-more" data-behavior="mReadMore">
  <div class="m-read-more__copy" data-mreadmore-copy>
    ...
  </div>
  <button class="a-btn" data-mreadmore-btn>
    Read more
  </button>
</div>
```

```javascript
import { createBehavior } from '@area17/a17-behaviors';

const mReadMore = createBehavior(
  'mReadMore',
  {
    toggle() {
      this.expanded = !this.expanded;
      this.$node.classList.toggle('s-expanded', this.expanded);
    },
  },
  {
    init() {
      this.expanded = false;
      this.$btn = this.getChild('btn');
      this.$btn.on('click', this.toggle);
    },
  }
);

export default mReadMore;
```

## `createBehavior()`

`createBehavior()` takes three arguments:

1. the behavior name
2. an object of custom methods
3. an object of lifecycle methods

```javascript
createBehavior(name, methods, lifecycle);
```

The behavior name must match the markup declaration:

```html
<div data-behavior="mReadMore"></div>
```

## Behavior instance basics

Inside a behavior, `this` is bound to the behavior instance.

The most common properties and methods are:

- `this.$node` for the root DOM node
- `this.options` for behavior options read from data attributes
- `this.getChild(name)` for one scoped child
- `this.getChildren(name)` for a scoped list of children
- `this.isBreakpoint('md+')` for responsive checks

## Options from data attributes

Behavior options are read from data attributes on the root node.

Example:

```html
<div
  data-behavior="mReadMore"
  data-mreadmore-lines="3"
  data-mreadmore-label="Read more"
>
  ...
</div>
```

Inside the behavior:

```javascript
init() {
  console.log(this.options.lines); // "3"
  console.log(this.options.label); // "Read more"
}
```

Values are read as strings. If you need a number, boolean, or JSON value, convert it yourself.

## Scoped child selectors

Use behavior-scoped data attributes for child nodes:

```html
<div data-behavior="mReadMore">
  <button data-mreadmore-btn>Read more</button>
  <span data-mreadmore-label>More</span>
</div>
```

```javascript
init() {
  this.$btn = this.getChild('btn');
  this.$labels = this.getChildren('label');
}
```

This keeps selectors tied to the behavior name and avoids leaking into unrelated markup.

## Preferred event binding

Prefer `.on()` and `.off()` on behavior collections instead of raw `addEventListener()` where possible.

```javascript
init() {
  this.$btn = this.getChild('btn');
  this.$btn.on('click', this.toggle);
}
```

Why this is preferred:

- listeners are tracked per behavior
- they are automatically removed when the behavior is destroyed
- it scales better as a behavior grows

You can still use raw `addEventListener()` if needed, but then you should clean it up in `destroy()`.

## Lifecycle methods

You only need the lifecycle methods your behavior actually uses.

Common ones:

- `init()` runs when the behavior is created
- `enabled()` runs when a media-scoped behavior becomes active
- `disabled()` runs when a media-scoped behavior becomes inactive
- `resized()` runs on the debounced global resize event
- `mediaQueryUpdated()` runs when the current breakpoint changes
- `intersectionIn()` runs when the behavior's node enters or approaches the viewport
- `intersectionOut()` runs when it leaves the viewport
- `destroy()` runs before the behavior instance is removed

`destroy()` is most useful when HTML is being added, replaced, or removed after page load.

That includes things like:

- PJAX or page-transition systems
- single-page app style navigation
- AJAX-rendered partials
- components being inserted and removed dynamically

Use it to clean up anything the behavior created, especially manual event listeners, timers, observers, or third-party instances.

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
      document.dispatchEvent(
        new CustomEvent('oModal:toggle', {
          detail: {
            panel: this.options.panel,
          },
        })
      );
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

For application setup details, see [Setup](https://github.com/area17/a17-behaviors/wiki/Setup).

## Sub-behaviors

Behaviors can start other behaviors with `addSubBehavior()`.

Use this sparingly. It is useful when a parent behavior needs to attach a second behavior on purpose.

```javascript
init() {
  this.addSubBehavior('gtm');
}
```

This is an advanced pattern. Start with a single root behavior unless you have a clear reason not to.

## Practical guidance

- Keep one behavior focused on one component root
- Use behavior-scoped data attributes instead of global selectors
- Prefer `.on()` over manual listener setup
- Treat `this.options` as input from the markup layer
- Use custom events to communicate between separate behaviors

## Related pages

- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
- [More examples](https://github.com/area17/a17-behaviors/wiki/More-examples)
- [Extending a behavior](https://github.com/area17/a17-behaviors/wiki/Extending-a-behavior)
