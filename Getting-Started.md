## Goal

Get one behavior working as quickly as possible.

By the end of this page you will have:

- declared a behavior in markup
- created the behavior module
- registered it with `manageBehaviors`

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

## 4. Register behaviors in your application entry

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

## 5. Understand the default flow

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

## Next

Read these next:

- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior) for lifecycle methods, child selectors, options, and listener cleanup
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors) for `init()`, `add()`, `scan()`, and dynamic DOM handling
- [Setup](https://github.com/area17/a17-behaviors/wiki/Setup) for required breakpoint CSS and app-level setup details
