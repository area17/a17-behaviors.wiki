## 1. Install the package

```bash
npm install @area17/a17-behaviors
```

## 2. Add a behavior to your markup

Use `data-behavior` on the root node for the interaction:

```html
<button class="a-btn" data-behavior="showAlert">
  Click me
</button>
```

The value of `data-behavior` is the behavior name the library will look for.

## 3. Create the behavior module

Create a behavior file such as `src/behaviors/showAlert.js`:

```javascript
import { createBehavior } from '@area17/a17-behaviors';

const showAlert = createBehavior(
  'showAlert',
  {
    handleClick() {
      window.alert('Hello world');
    },
  },
  {
    init() {
      this.$node.on('click', this.handleClick);
    },
  }
);

export default showAlert;
```

What this does:

- `createBehavior()` defines a behavior module
- `init()` runs when the matching DOM node is found
- `this.$node` is the node with `data-behavior="showAlert"`
- `.on()` attaches the listener and cleans it up automatically when the behavior is destroyed

## 4. Add the breakpoint CSS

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

See:
- [`this.isBreakpoint()`](https://github.com/area17/a17-behaviors/wiki/API-Referenc#thisisbreakpointquery)
- [Media scoping](https://github.com/area17/a17-behaviors/wiki/Behavior-Patterns#media-scoping)

If you already use A17 Tailwind plugins or A17 SCSS utilities, this may already exist in your project.

## 5. Register behaviors in your application entry

In your main application JavaScript:

```javascript
import { manageBehaviors } from '@area17/a17-behaviors';
import showAlert from './behaviors/showAlert';

document.addEventListener('DOMContentLoaded', () => {
  manageBehaviors.init(
    {
      showAlert,
    },
    {
      breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    }
  );
});
```

This does two things:

- loads the behaviors you pass in
- scans the document for matching `data-behavior` declarations and initializes them

## 6. Understand the default flow

After `manageBehaviors.init()` runs:

1. the library looks for matching behavior declarations in the DOM
2. it creates an instance of each matching behavior
3. it runs each behavior's `init()` lifecycle method
4. it watches for later DOM changes and initializes or destroys behaviors as needed

## Typical project structure

A common setup looks like this:

```text
src/
  application.js
  behaviors/
    index.js
    showAlert.js
```

For example:

```javascript
// src/behaviors/index.js
export { default as showAlert } from './showAlert';
```

```javascript
// src/application.js
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';

document.addEventListener('DOMContentLoaded', () => {
  manageBehaviors.init(Behaviors, {
    breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  });
});
```

## Additional setup patterns

### Organizing behavior imports

As the number of behaviors grows, it helps to gather them in one module.

### Exposing `manageBehaviors` globally

You do not need to do this for normal use.

It can help if you want easier inspection in the browser console during development.

For the debug helpers available in development mode, see [Behavior Debugging](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging).

### No critical behaviors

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

## Next

Read these next:

- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
- [Behavior Patterns](https://github.com/area17/a17-behaviors/wiki/Behavior-Patterns)
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
- [Vite and Webpack Setup](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup)
