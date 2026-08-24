## Purpose

This page collects fuller examples.

Use it when you already understand the basics and want to see a few realistic patterns.

## Read more behavior

A small read-more interaction:

```html
<div class="m-read-more" data-behavior="mReadMore">
  <p class="a-text f-body">
    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
  </p>
  <button class="a-btn m-read-more__btn" data-mreadmore-btn>
    Read more
  </button>
</div>
```

```css
.m-read-more p {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.m-read-more.s-expanded p {
  -webkit-line-clamp: unset;
}

.m-read-more.s-expanded .m-read-more__btn {
  display: none;
}
```

```javascript
import { createBehavior } from '@area17/a17-behaviors';

const mReadMore = createBehavior(
  'mReadMore',
  {
    toggleVisibility(event) {
      event.preventDefault();
      event.stopPropagation();

      this.visible = !this.visible;
      this.$btn.setAttribute('aria-hidden', this.visible);
      this.$node.classList.toggle('s-expanded', this.visible);
    },
  },
  {
    init() {
      this.visible = false;
      this.$btn = this.getChild('btn');
      this.$btn.on('click', this.toggleVisibility);
    },
  }
);

export default mReadMore;
```

This pattern shows:

- one root behavior node
- one scoped child lookup
- one simple UI state value
- `.on()` for listener cleanup

## Multiple behaviors on one node

A single DOM node can have more than one behavior:

```html
<button
  class="a-btn a-btn--as-link"
  data-behavior="oModalToggle gtm"
  data-omodaltoggle-panel="login"
  data-gtm-category="navigation"
  data-gtm-action="login"
  data-gtm-location="pdp"
>
  Login
</button>
```

Each behavior is scoped separately on the same element.

That means:

- each behavior has its own options
- each behavior has its own lifecycle
- the same node can participate in more than one interaction

## Sending custom events

One behavior can communicate with the rest of the app through custom events.

Example:

```javascript
import { createBehavior } from '@area17/a17-behaviors';

const gtm = createBehavior(
  'gtm',
  {
    send() {
      document.dispatchEvent(
        new CustomEvent('gtm:send', {
          detail: {
            category: this.options.category,
            action: this.options.action,
            location: this.options.location,
          },
        })
      );
    },
  },
  {
    init() {
      this.$node.on('click', this.send);
    },
  }
);

export default gtm;
```

This is usually a good way to pass messages between separate behaviors without tightly coupling them.

## Media-scoped interaction

This example shows a behavior that is only active at certain breakpoints:

```html
<button
  class="a-btn a-btn--as-link"
  data-behavior="oModalToggle"
  data-omodaltoggle-media="md-"
  data-omodaltoggle-width="pdp"
  data-omodaltoggle-caller="ddt-productSize"
  data-omodaltoggle-panel="product-sizes"
>
  Product Sizes
</button>
```

```javascript
import { createBehavior } from '@area17/a17-behaviors';

const oModalToggle = createBehavior(
  'oModalToggle',
  {
    toggle(event) {
      if (!this.isActive) {
        return;
      }

      event.preventDefault();
      event.stopPropagation();

      document.dispatchEvent(
        new CustomEvent('oModal:toggle', {
          detail: {
            panel: this.options.panel,
            caller: this.options.caller
              ? document.getElementById(this.options.caller)
              : this.$node,
            options: this.options,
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

export default oModalToggle;
```

This pattern is useful when a behavior should exist on the page but only be active at certain breakpoints.

## Notes

- Naming DOM node variables with `$` is an AREA 17 convention.
- If behaviors need to communicate, custom events are usually a good default.
- If you need the lower-level collection details, see [Anatomy of a behavior](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior).

## Related pages

- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
- [Anatomy of a behavior](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior)
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
