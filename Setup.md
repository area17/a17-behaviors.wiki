- [Required CSS](#Required-CSS)
- [Importing multiple behaviors](#Importing-multple-behaviors)
- [manageBehavior options](#manageBehaviors-Options)
  - [With critical behaviors](#with-critical-behaviors)
  - [Without exposing a global `behaviors` object](#without-exposing-a-global-behaviors-object)
  - [Critical behaviors](#no-critical-behaviors)
  - [Data attribute options](#data-attribute-options)
  - [Intersection options](#intersection-Options)
- [manageBehavior events](#manageBehaviors-Events)
- [manageBehavior methods](#manageBehaviors-Methods)
  - [add](#add)
- [Behavior debugging](#Behavior-debugging)

⭐️ For information on building your JavaScript in Vite and Webpack, see **[Building JS files with A17 Behaviors](https://github.com/area17/a17-behaviors/wiki/Building-JS-files-with-A17-Behaviors)**

---

## 🧪 Required CSS

To enable breakpoint checking we need a way for the JavaScript to easily be able to determine the currently active breakpoint, this simple CSS allows this.

Set up `:root` variables changing a `--breakpoint` value at each of your breakpoints, with the name of your breakpoint. If using [A17 Tailwind Plugins](https://www.npmjs.com/package/@area17/a17-tailwind-plugins) or [A17 SCSS Utilities](https://github.com/area17/scss-utilities) then this set up is likely done for you.

```CSS
<style>
    :root {
      --breakpoint: 'xs';
    }
    @media screen and (min-width: 544px) {
      :root {
        --breakpoint: 'sm';
      }
    }
    @media screen and (min-width: 650px) {
      :root {
        --breakpoint: 'md';
      }
    }
    @media screen and (min-width: 990px) {
      :root {
        --breakpoint: 'lg';
      }
    }
    @media screen and (min-width: 1300px) {
      :root {
        --breakpoint: 'xl';
      }
    }
    @media screen and (min-width: 1520px) {
      :root {
        --breakpoint: 'xxl';
      }
    }
</style>
```

## ⚙️ Importing multiple behaviors

As the number of behavior increases, you may not want to import them all into your main application JavaScript.

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import accordion from './behaviors/accordion';
import readMore from './behaviors/readMore';
import showAlert from './behaviors/showAlert';
...

document.addEventListener('DOMContentLoaded', () => {
    manageBehaviors.init({
        accordion,
        readMore,
        showAlert,
        ...
    }, {
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'], // tell this app what your breakpoint names are, in size order, manageBehaviors will read a CSS variable and compare for media scoped behaviors
    });
});
```

You may choose to make a stub file to import your behaviors into. For example we often use a `/src/behaviors/index.js`:

```JavaScript
export { default as accordion } from './behaviors/accordion';
export { default as readMore } from './behaviors/readMore';
export { default as showAlert } from './behaviors/showAlert';
```

And then in our `application.js`:

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';
...

document.addEventListener('DOMContentLoaded', () => {
    manageBehaviors.init(Behaviors, {
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'], // tell this app what your breakpoint names are, in size order, manageBehaviors will read a CSS variable and compare for media scoped behaviors
    });
});
```

## `manageBehaviors` Options

### Exposing a global `behaviors` object

Useful for [Behavior debugging](#Behavior-debugging):

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors'; // Critical behaviors

window.A17 = window.A17 || {};

document.addEventListener('DOMContentLoaded', () => {
    // expose manageBehaviors
    window.A17.behaviors = manageBehaviors;
    // init behaviors!
    window.A17.behaviors.init(Behaviors, {
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    });
});
```

### Without exposing a global `behaviors` object

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors'; // Critical behaviors

document.addEventListener('DOMContentLoaded', () => {
    // init behaviors!
    manageBehaviors.init(BehaviorsBehaviors, {
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    });
});
```

### No "critical behaviors"

Maybe you want to dynamically load all your behaviors for the smallest possible initial JavaScript load:

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';

document.addEventListener('DOMContentLoaded', () => {
    manageBehaviors.init(null, {
        breakpoints: ['sm', 'md', 'lg', 'xl']
    });
});
```

**Note:** It is likely you're going to want to bundle and import at least some of your behaviors, for key items above the fold and mission critical items.

### Data attribute options

If you don't want to use `data-behavior` as your binding attribute, you can alter this:

```JavaScript
manageBehaviors.init(Behaviors, {
  dataAttr: 'action',
  lazyAttr: 'action-lazy',
  breakpoints: ['sm', 'md', 'lg', 'xl']
});
```

Then you'd want to use `data-action` and `data-action-lazy` in your markup:

```HTML
<button data-action="showAlert">Click me</button>
```

⭐️ For information about lazy behaviors, see [Lazy behaviors](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior#lazy-behaviors).

### Intersection options

For lazy behaviors, `manageBehaviors` uses an [`IntersectionObserver`](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) to watch for elements entering the viewport. The default `rootMargin` is set to `20%` - that is, when the element comes within 20% of the viewport, the observer reports an intersection. You can change this threshold and the the other [`IntersectionObserver` options](https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver/IntersectionObserver#parameters) by setting `intersectionOptions`:

```JavaScript
  manageBehaviors.init(Behaviors, {
    intersectionOptions: {
      rootMargin: '50%',
    },
    breakpoints: ['sm', 'md', 'lg', 'xl']
  });
```

## `manageBehaviors` Events

`manageBehaviors` also fires some events that may come in useful to you (they're used inside of `manageBehaviors` and `createBehaviors`):

* a debounced resize event: `window.addEventListener('resized', () => {});`
* a media query changed event: `window.addEventListener('mediaQueryUpdated', () => {});`

Also, `window.A17.currentMediaQuery` will always be kept up-to-date with the current media query.

## `manageBehaviors` Methods

### add

If you've exposed `manageBehaviors` in your application JavaScript set up:

```JavaScript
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

#### Adding single behaviors via script tags

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

if (window.A17 && window.A17.behaviors && typeof window.A17.behaviors.add === 'function') {
    window.A17.behaviors.add(createBehavior('singularAdded',
        {
          setBar(val) {
            this.bar = val;
          },
          alert() {
            window.alert('foo');
          }
        },
        {
          init() {
            this.foo = 'bar';
            this.setBar('baz');
          },
          destroy() {
          }
        }
    ));
}
```

And then, include via HTML:

```HTML
<script src="/newBehavior.js" async="true"></script>
```

Or, dynamically via JavaScript:

```JavaScript
let behaviorScript = document.createElement('script');
behaviorScript.async = true;
behaviorScript.src = '/newBehavior.js';
document.body.appendChild(behaviorScript);
```

#### Adding multiple behaviors via script tags

```JavaScript
export { default as newBehavior } from './behaviors/newBehavior';
export { default as anotherNewBehavior } from './behaviors/anotherNewBehavior';

if (window.A17 && window.A17.behaviors && typeof window.A17.behaviors.add === 'function') {
  window.A17.behaviors.add(newBehavior);
  window.A17.behaviors.add(anotherNewBehavior);
}
```

And then, include via HTML:

```HTML
<script src="/newBehaviors.js" async="true"></script>
```

Or, dynamically via JavaScript:

```JavaScript
let behaviorsScript = document.createElement('script');
behaviorsScript.async = true;
behaviorsScript.src = '/newBehaviors.js';
document.body.appendChild(behaviorsScript);
```

#### Adding behaviors inline via script tags

```HTML
<script>
document.addEventListener('DOMContentLoaded', () => {
  if (window.A17 && window.A17.behaviors && typeof window.A17.behaviors.add === 'function') {
    window.A17.behaviors.add(
      'inline',
      {
        setBar(val) {
          this.bar = val;
        },
        alert() {
          window.alert('foo');
        }
      },
      {
        init() {
          this.foo = 'bar';
          this.setBar('baz');
        },
        destroy() {
        }
      }
    );
  }
});
</script>
```

## Behavior debugging

**`dev` mode only**

⭐️ See [Key difference between `dev` and `prod`](https://github.com/area17/a17-behaviors/wiki/Building-JS-files-with-A17-Behaviors#Key-difference-between-dev-and-prod) for a run down on the differences between `dev` and `prod` modes.

If you've exposed `manageBehaviors` in your application JavaScript set up:

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';

window.A17 = window.A17 || {};

document.addEventListener('DOMContentLoaded', () => {
    window.A17.behaviors = manageBehaviors;
    window.A17.behaviors.init(Behaviors, {
        breakpoints: ['sm', 'md', 'lg', 'xl']
    });
});
```

Then, in "development" mode, in your browser console you'll be able to see

```JavaScript
window.A17.behaviors
// active: Map(7), add: ƒ addBehaviors(behaviors), callMethod: ƒ behaviorProp(bName, bNode, prop, value), getBehaviors: ƒ nodeBehaviors(bNode), getProp: ƒ behaviorProp(bName, bNode, prop, value), getProps: ƒ behaviorProperties(bName, bNode), init: ƒ init(loadedBehaviorsModule, opts), loaded: {…}, initBehavior: ƒ initBehavior(bName, bNode, config = {}), setProp: ƒ behaviorProp(bName, bNode, prop, value)
```

Which will allow you some debugging options for your behaviors.

* `window.A17.behaviors.loaded` - A list of all loaded behavior modules in memory (not necessarily all active).
* `window.A17.behaviors.active` - Is a map of DOM nodes and the behaviors attached to them. Drilling down into them you can see the options, properties and methods of those behaviors.
* `window.A17.behaviors.getBehaviors(node)` - returns the behaviors currently active on DOM node `node` and their properties
* `window.A17.behaviors.getProps('myBehavior', node)` - returns the properties from the `myBehavior` behavior running on DOM node `node`
* `window.A17.behaviors.getProp('myBehavior', node, 'foo')` - returns the value of `this.foo` from the `myBehavior` behavior running on DOM node `node`
* `window.A17.behaviors.setProp('myBehavior', node, 'foo', 'bar')` - sets the value of `this.foo` to `bar` in the `myBehavior` behavior running on DOM node `node`
* `window.A17.behaviors.callMethod('myBehavior', node, 'alert')('param')` - calls the method `alert` in the `myBehavior` behavior running on DOM node `node`, with optional parameters

---

## ✅ Next Steps

Now that you're set up, check out:

* [Building JS files with A17 Behaviors](https://github.com/area17/a17-behaviors/wiki/Building-JS-files-with-A17-Behaviors) - to learn how to build a project with A17 Behaviors
* [Anatomy of a behavior](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior) - to learn how behaviors are structured
