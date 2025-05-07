## A more fleshed out behavior

A quick text block with a "read more" reveal interaction:

```HTML
<div class="m-read-more" data-behavior="mReadMore">
    <p class="a-text f-body">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis risus mi, dignissim sit amet dapibus sed, aliquet ut purus. Nulla facilisi. Ut hendrerit ante libero, non euismod tortor efficitur bibendum.</p>
    <button class="a-btn m-read-more__btn" data-mreadmore-btn>Read more</button>
</div>
```

```CSS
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

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const mReadMore = createBehavior('mReadMore',
    {
        toggleVisibility(e) {
            e.preventDefault();
            e.stopPropagation();

            this.visible = !this.visible;
            this.$btn.setAttribute('aria-hidden', this.visible);
            this.$node.classList.toggle('s--expanded', this.visible);
        }
    },
    {
        init() {
            this.visible = false;
            this.$btn = this.getChild('btn');

            this.$btn.addEventListener('click', this.toggleVisibility, false);
        },
        destroy() {
            this.$btn.removeEventListener('click', this.toggleVisibility);
        }
    }
);

export default mReadMore;
```

Naming nodes with a `$`, eg. `this.$btn` is just an A17 convention to mark a node from a variable.

Using [Behavior collection methods](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#behavior-collection-methods) (from `v0.3.0+`) - even simpler:

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const mReadMore = createBehavior('mReadMore',
    {
        toggleVisibility(e) {
            e.preventDefault();
            e.stopPropagation();

            this.visible = !this.visible;
            this.$btn.setAttribute('aria-hidden', this.visible);
            this.$node.classList.toggle('s--expanded', this.visible);
        }
    },
    {
        init() {
            this.visible = false;
            this.$btn = this.getChild('btn');

            this.$btn.on('click', this.toggleVisibility); // using `on` behavior collection method
        },
        destroy() {
            // no 'removeEventListener' required, auto handled
        }
    }
);

export default mReadMore;
```


## Multiple instances of a behavior, multiple behaviors on a single DOM node, send messages between nodes

A modal window toggle caller, with a GTM send.

```HTML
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

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const gtm = createBehavior('gtm',
    {
        send(event) {
          document.dispatchEvent(new CustomEvent('gtm:send', {
              detail: {
                  category: this.options.category,
                  action: this.options.action,
                  location: this.options.location,
              }
          }));
    },
    {
        init() {
            this.$node.addEventListener('click', this.send, false);
        },
        destroy() {
            this.$node.removeEventListener('click', this.send);
        }
    }
);

export default gtm;
```

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const oModalToggle = createBehavior('oModalToggle',
    {
        toggle(event) {
            if (this.enabled) {
                event.preventDefault();
                event.stopPropagation();

                document.dispatchEvent(new CustomEvent('oModal:toggle', {
                    detail: {
                        panel: this.options.panel,
                        caller: this.options.caller ? document.getElementById(this.options.caller) : this.$node,
                        options: this.options
                    }
                }));
            }
        }
    },
    {
        init() {
            this.$node.addEventListener('click', this.toggle, false);
        },
        enabled() {
            this.enabled = true;
        },
        disabled() {
            this.enabled = false;
        },
        destroy() {
            this.$node.removeEventListener('click', this.toggle);
        }
    }
);

export default oModalToggle;
```

A single element can have multiple behaviors, each instance of a behavior is scoped to itself on the node separately.

Multiple elements within the page can use the same behavior, each instance of the behavior is scoped to the DOM node that called the behavior.

Here, the first `oModalToggle` sends a custom event to request the toggling of the `login` modal, as passed through to the options via `data-omodaltoggle-panel="login"`.

The second `oModalToggle` is only enabled on medium and below breakpoints, `md-` and passes through a different set of options to request the toggle of the `product-sizes` modal.

To send messages and information between behaviors, use custom events with data attached. If you need a data store, you could use [A17 Helpers `store.js`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/store.js).

Using [Behavior collection methods](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#behavior-collection-methods) you could replace the `this.$node.addEventListener` with `this.$node.on` and remove the `this.$node.removeEventListener` and have the listeners automatically removed.
