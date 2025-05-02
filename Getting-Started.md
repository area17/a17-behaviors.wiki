# Getting Started

## 📦 Installation

Install the package using npm:

```bash
npm install @area17/a17-behaviors
```

## 🧩 Basic Usage

### 1. Add a Behavior in Your HTML

Use the data-behavior attribute to declare a behavior on any DOM element:

```html
<button data-behavior="showAlert">Click me</button>
```

### 2. Create a Behavior

Define your behavior using the createBehavior function:

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const showAlert = createBehavior('showAlert',
    {
        alert(val) {
            window.alert('Hello world!');
        }
    },
    {
        init() {
            this.$node.addEventListener('click', this.alert);
        },
        destroy() {
            this.$node.removeEventListener('click', this.alert);
        }
    }
);

export default showAlert;
```

### 3. Initialize Behaviors in Your Application

Register and initialize behaviors using manageBehaviors. This is typically done in your main JavaScript entry file:

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import showAlert from './behaviors/showAlert';

document.addEventListener('DOMContentLoaded', () => {
    manageBehaviors.init({
        showAlert
    }, {
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    });
});
```

## 🧠 What’s Happening Behind the Scenes?

A17 Behaviors looks for `data-behavior="..."` in your DOM.

When a match is found, the behavior is initialized and its `init()` method is called.

If the element is removed or changed, the `destroy()` method is triggered.

## ✅ Next Steps

Now that you’ve seen a working example, check out:

* [Core Concepts](https://github.com/area17/a17-behaviors/wiki/Core-Concepts) - to learn how behaviors are structured
* [Setup](https://github.com/area17/a17-behaviors/wiki/Setup) - required CSS, importing multiple behaviors, lazy initializing, dynamic imports, and bundler integration
