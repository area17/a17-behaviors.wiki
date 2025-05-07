# Setup

* Required CSS
* Importing multiple behaviors
* Vite setup
* Webpack setup

## 🧪 Required CSS

To enable breakpoint checking we need a way for the JavaScript to easily be able to determine the currently active breakpoint, this simple CSS allows this.

Set up `:root` variables changing a `--breakpoint` value at each of your breakpoints, with the name of your breakpoint. If using [A17 Tailwind Plugins](https://www.npmjs.com/package/@area17/a17-tailwind-plugins) or [A17 SCSS Utilities](https://github.com/area17/scss-utilities) then this set up is likely done for you.

```CSS
<style>
    :root {
      --breakpoint: xs;
    }
    @media screen and (min-width: 544px) {
      :root {
        --breakpoint: sm;
      }
    }
    @media screen and (min-width: 650px) {
      :root {
        --breakpoint: md;
      }
    }
    @media screen and (min-width: 990px) {
      :root {
        --breakpoint: lg;
      }
    }
    @media screen and (min-width: 1300px) {
      :root {
        --breakpoint: xl;
      }
    }
    @media screen and (min-width: 1520px) {
      :root {
        --breakpoint: xxl;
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
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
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
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    });
});
```

## `manageBehaviors` Options

### With "critical behaviors"

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors'; // Critical behaviors

window.A17 = window.A17 || {}; // currently namespaced name *is* important
window.A17.breakpoints = ['xs', 'sm', 'md', 'lg', 'xl', 'xxl']; // tell this app what your breakpoint names are, in size order, manageBehaviors will read a CSS variable and compare for media scoped behaviors

document.addEventListener('DOMContentLoaded', () => {
    // expose manageBehaviors
    window.A17.behaviors = manageBehaviors;
    // init behaviors!
    window.A17.behaviors.init(Behaviors);
});
```

### Without exposing a global `behaviors` object

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors'; // Critical behaviors

window.A17 = window.A17 || {}; // currently namespaced name *is* important
window.A17.breakpoints = ['xs', 'sm', 'md', 'lg', 'xl', 'xxl']; // currently, breakpoints need to be exposed globally for breakpoint checking to work

document.addEventListener('DOMContentLoaded', () => {
    // init behaviors!
    manageBehaviors.init(Behaviors);
});
```

### No "critical behaviors"

Maybe you want to dynamically load all your behaviors for the smallest possible initial JavaScript load:

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';

window.A17 = window.A17 || {};

document.addEventListener('DOMContentLoaded', () => {
    window.A17.behaviors = manageBehaviors;
    window.A17.behaviors.init(null, {
        breakpoints: ['sm', 'md', 'lg', 'xl']
    });
});
```

Note: It is likely you're going to want to bundle and import at least some of your behaviors, for key items above the fold and mission critical items.

### Data attribute options

If you don't want to use `data-behavior` as your binding attribute, you can alter this:

```JavaScript
window.A17.behaviors = manageBehaviors;
window.A17.behaviors.init(Behaviors, {
  dataAttr: 'action',
  lazyAttr: 'action-lazy',
  breakpoints: ['sm', 'md', 'lg', 'xl']
});
```

Then you'd want to use `data-action` and `data-action-lazy` in your markup:

```HTML
<button data-action="showAlert">Click me</button>
```

### Intersection options

For lazy loaded behaviors, `manageBehaviors` uses an [`IntersectionObserver`](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) to watch for elements entering the viewport. The default `rootMargin` is set to `20%` - that is, when the element comes within 20% of the viewport, the observer reports an intersection. You can change this threshold and the the other [`IntersectionObserver` options](https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver/IntersectionObserver#parameters) by setting `intersectionOptions`:

```JavaScript
  window.A17.behaviors.init(Behaviors, {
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

