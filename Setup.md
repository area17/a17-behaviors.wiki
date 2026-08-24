## Purpose

This page covers application-level setup.

Use it for:

- the required breakpoint CSS
- your application entry file
- organizing behavior imports
- choosing whether to expose `manageBehaviors` globally

For the runtime API, use [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors).

## Required CSS

Responsive behavior features depend on the current breakpoint being available in CSS.

Set a `--breakpoint` custom property on `:root` and update it at each breakpoint:

```css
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
```

If you are already using A17 Tailwind plugins or A17 SCSS utilities, this may already exist in your project.

## Application entry

The standard setup is to initialize behaviors once on `DOMContentLoaded`.

```javascript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';

document.addEventListener('DOMContentLoaded', () => {
  manageBehaviors.init(Behaviors, {
    breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  });
});
```

This:

- registers the behaviors you imported
- sets up the runtime observers
- scans the document for behavior declarations

## Organizing behavior imports

As the number of behaviors grows, it helps to gather them in one module.

For example:

```javascript
// src/behaviors/index.js
export { default as accordion } from './accordion';
export { default as readMore } from './readMore';
export { default as showAlert } from './showAlert';
```

Then in your application entry:

```javascript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';

document.addEventListener('DOMContentLoaded', () => {
  manageBehaviors.init(Behaviors, {
    breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  });
});
```

## Exposing `manageBehaviors` globally

You do not need to do this for normal use.

It can be useful if you want easier inspection in the browser console during development.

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

For the debug helpers available in development mode, see [Behavior Debugging](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging).

## No critical behaviors

You can initialize the runtime without passing a behavior collection:

```javascript
import { manageBehaviors } from '@area17/a17-behaviors';

document.addEventListener('DOMContentLoaded', () => {
  manageBehaviors.init(null, {
    breakpoints: ['sm', 'md', 'lg', 'xl'],
  });
});
```

This is useful if you intend to load everything dynamically.

In practice, most projects still preload some behaviors for above-the-fold or mission-critical interactions.

## Build setup

Vite and Webpack-specific setup for dynamic behavior loading is documented separately in [Vite and Webpack Setup](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup).

## Related pages

- [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started)
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
- [Behavior Debugging](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging)
- [Vite and Webpack Setup](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup)
