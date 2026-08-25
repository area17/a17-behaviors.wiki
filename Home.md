![A17 Behaviors](https://raw.githubusercontent.com/area17/a17-behaviors/refs/heads/main/logo.png)

&nbsp;

A17 Behaviors is a lightweight JavaScript framework designed to seamlessly attach JavaScript functions (behaviors) to HTML elements using declarative `data-behavior` attributes.

It helps keep your JavaScript modular, discoverable, and maintainable by clearly showing which behaviors apply to each DOM node.

## Why use it?

- Put behavior declarations in the markup with `data-behavior`
- Keep JavaScript modular and tied to a component root node
- Let the library initialize and destroy behaviors as the DOM changes
- Support lazy initialization and dynamic imports when needed
- Keep responsive behavior logic close to the behavior itself

## The core idea

You declare a behavior in HTML:

```html
<button data-behavior="showAlert">Click me</button>
```

You write a behavior module:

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

You register it once in your application entry:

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

## Start here

If you are new to the library, read these in order:

1. [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started)
2. [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
3. [Behavior Patterns](https://github.com/area17/a17-behaviors/wiki/Behavior-Patterns)
4. [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)

## Look things up

If you already use the library and just need a specific topic:

- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors) for `init()`, `add()`, `scan()`, options, and debugging
- [API Reference](https://github.com/area17/a17-behaviors/wiki/API-Reference) for a concise public API lookup
- [Getting Started](https://github.com/area17/a17-behaviors/wiki/Getting-Started) for install, bootstrap, breakpoint CSS, and first setup
- [Vite and Webpack Setup](https://github.com/area17/a17-behaviors/wiki/Vite-and-Webpack-Setup) for Vite and Webpack
- [Core Concepts](https://github.com/area17/a17-behaviors/wiki/Core-Concepts) for the mental model behind the library
- [Behavior Patterns](https://github.com/area17/a17-behaviors/wiki/Behavior-Patterns) for advanced authoring patterns
- [Extending a behavior](https://github.com/area17/a17-behaviors/wiki/Extending-a-behavior)
- [More examples](https://github.com/area17/a17-behaviors/wiki/More-examples)
- [Contributing](https://github.com/area17/a17-behaviors/wiki/Contributing) if you want to help maintain the project
