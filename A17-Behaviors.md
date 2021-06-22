A framework for attaching JavaScript behaviors (interactions, events, manipulations) to DOM nodes.

[AREA 17](http://www.area17.com/) has been using a form of `data-behavior` binding to JavaScript functions since 2012. Originally inspired by [ElementalJS](https://github.com/elementaljs/elementaljs), introduced to us by [Adam Berlin](https://github.com/berlin-ab) and [John Barker](https://github.com/j16r).

The primary aims of "behaviors" are:

* quickly and easily and clearly link JavaScript functions/interactions to DOM nodes
* quickly and easily allow JavaScript code splitting
* have a low learning curve
* give some clear order to how to organise JavaScript DOM functions
* work with a modular design system
* doesn't require multiple `if (targetNode) doThing()` checks
* make life easier

## Basic example

```HTML
<button data-behavior="showAlert">Click me</button>
```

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

Behavior options, lazy behaviors, dynamically imported behaviors, set up and debugging options will all be covered in this wiki.