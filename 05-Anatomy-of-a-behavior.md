The basic structure of your behaviors are as follows:

```HTML
<div data-behavior="MyBehavior">
  ...
</div>
```

If the behavior module is not already loaded, then then an attempt to `import` the module will be made and then the behavior will have its `init` run.

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const MyBehavior = createBehavior(
  'MyBehavior',
  {
    // behavior methods
  },
  {
    // lifecycle methods
    init() {
    },
    enabled() {
    },
    resized() {
    },
    mediaQueryUpdated() {
    },
    intersectionIn() {
    },
    intersectionOut() {
    },
    disabled() {
    },
    destroy() {
    },
  }
);

export default MyBehavior;
```

## Parameters

`createBehavior` expects 3 parameters, all of them are required:

1. `string` - the name of the behavior
2. `object` - behavior `methods`, can be empty
3. `object` - behavior `lifecycle`, can be empty

## Lifecycle methods:

All lifecycle methods are optional, although if you fail to specify an `init` the behavior won't be initialised.

* `init`
* `enabled`
* `resized`
* `mediaQueryUpdated`
* `disabled`
* `intersectionIn`
* `intersectionOut`
* `destroy`

`manageBehaviors` will run the lifecycle method `init` when the node is in the DOM.

If there is a media query for running specified and the current media query qualifies the function to run, or if there is no media query for running set - then after `init` the `enabled` function runs. `enabled` is optional, if you don't need media query switching then you don't need to include this method.

There are optional helper methods, `resized` and `mediaQueryUpdated` which give you quick hooks to these global events. If you don't need them, don't include them.

`disabled` is the antithesis of `enabled`. If you set the media option then `enabled` runs if the current media query passes and `disabled` runs when it doesn't.

And `destroy` is the antithesis of `init` - this runs when the node is removed from the DOM. Any behavior will be automatically wiped on `destroy`.

`intersectionIn` and `intersectionOut` run when the element comes in and out of the viewport, with a background `IntersectionObserver`. Access to the `IntersectionObserver` options is via a named option:

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const MyBehavior = createBehavior(
  'MyBehavior',
  {
    // behavior methods
  },
  {
    // lifecycle methods
    init() {
      this.options.intersectionOptions = {
        rootMargin: '20%',
      }
    }
  }
);
```

## Methods, variables and `this`

Take the following example:

```HTML
<div class="mybehavior" data-mybehavior-limit="1312">
  <button data-mybehavior-btn>Click me</button>
  <ul>
    <li data-mybehavior-item>foo</li>
    <li data-mybehavior-item>bar</li>
    <li data-mybehavior-item>baz</li>
  </ul>
</div>
```

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const MyBehavior = createBehavior(
  'MyBehavior',
  {
    handleBtnClick(e) {
      e.preventDefault();
      this.clicked = true;
      alert(this.options.limit);
      // `this.options` is automatically parsed as an object, based on what is declared in the HTML
      // { myoption: "true" } ... no type coercion FYI, so 'true' will be a string not a boolean!
    },
  },
  {
    init() {
      // this.$node - the DOM node this behavior is attached to
      this.clicked = false; // `this.clicked` is an internal variable, it will be available in all methods and lifecycle functions
      this.$btn = this.getChild('btn'); // `this.$btn` is another internal variable, the use of `$` here is to denote a DOM node, `getChild('btn')` looks for `[data-mybehavior-btn]` element within the `this.$node` element
      this.$btn.addEventListener('click', this.handleBtnClick); // attach the `handleBtnClick` method as a click handler for `this.$btn`
    },
    destroy() {
      // remove any listeners, intervals etc.
      this.$btn.removeEventListener('click', this.handleBtnClick); // clean up
      // this.btn is destroyed automatically
    },
  }
);

export default MyBehavior;
```

Methods and variables you can use within your `lifecycle` functions and behavior `methods` are:

`this` - is auto-binded to the behavior instance, so for this example `this` would be `MyBehavior`

`this.$node` - the node that the data-behavior is attached to, the container node

`this.options` - an object of behavior options read from the container node. With the example above it would be `{ limit: "1312" }`. Note there is no type coercion, everything is passed as a string and so you may need to convert numbers, boolean and JSON to your desired format. Options are scoped to the behavior name, so in this example `data-mybehavior-limit="1312"`

`this.getChild()` - looks inside the container to find a child node. Child nodes have a data attribute, scoped to the behavior name and so `this.getChild('btn')` will look for a node with a data attribute of `data-mybehavior-btn` (essentially it performs `this.$node.querySelector(['data-mybehavior-btn'])`). You can also pass a context through, if you want to target an element outside of your `this.$node` - `this.getChild('btn', document)` would look for a node with a data attribute of `data-mybehavior-btn` anywhere in the `document` (essentially it performs `document.querySelector(['data-mybehavior-btn'])`).

`this.getChildren()` - looks inside the container to find a collection of child nodes. Child nodes have a data attribute, scoped to the behavior name and so `this.getChildren('item')` will look for a nodes with a data attribute of `data-mybehavior-item` (essentially it performs `this.$node.querySelectorAll(['data-mybehavior-item'])`). You can also pass a context through, if you want to target elements outside of your `this.$node` - `this.getChildren('item', document)` would look for a node with a data attribute of `data-mybehavior-item` anywhere in the `document` (essentially it performs `document.querySelectorAll(['data-mybehavior-item'])`).

`this.isBreakpoint(breakpoint)` - where `breakpoint` is a breakpoint, eg. `xlarge` or `sm` - compares the given breakpoint with the currently active CSS breakpoint. You can pass modifiers `+` and `-` to make `let isMediumPlus = this.isBreakpoint('md+');`.

### Sub Behaviors


```HTML
<div class="MyBehavior" data-mybehavior-limit="1312" data-sub1-foo="bar">
  <button data-mybehavior-btn>Click me</button>
  <ul data-sub1-list>
    <li data-mybehavior-item>&nbsp;</li>
    <li data-mybehavior-item>&nbsp;</li>
    <li data-mybehavior-item>&nbsp;</li>
  </ul>
</div>
```

```JavaScript
import { createBehavior } from '@area17/a17-behaviors';
import sub1 from './sub1.js';
import sub3 from './sub3.js';

const MyBehavior = createBehavior(
  'MyBehavior',
  {
    // Behavior methods
  },
  {
    init() {
      this.$btn = this.getChild('btn'); // looks for `[data-mybehavior-btn]` element

      // sub behaviors
      this.addSubBehavior(sub1);
      this.addSubBehavior('sub2');
      this.addSubBehavior(sub3, this.$btn, { options: {
          parentNode: this.$node
      }});
    },
    destroy() {
      // remove any listeners, intervals etc.
      this.$btn.removeEventListener('click', this.handleBtnClick);
      // this.btn is destroyed automatically
      // sub behaviors are destroyed automatically
    },
  }
);

export default MyBehavior;
```

A behavior can also launch a sub behavior if required. Adding a sub behavior tells the main `manageBehaviors` instance to initialise the behavior and it is then tracked as any other, which means any behavior named options and behavior named children in and on the parent node, will be accessible to the sub behaviors.

`this.addSubBehavior(sub1);` - runs the imported `sub1` behavior `init` method. It will be able to see the `foo` option set on the parent node, and find the `<ul data-sub1-list>` with `this.getChild('list')`.

`this.addSubBehavior('sub2');` - if a behavior with name `sub2` is already imported into the application, either by another behavior, another JS file or in the application.js then it will have its `init` method run. If not, then a dynamic `import` will attempt to load and `init` the behavior.

`this.addSubBehavior(sub3);` - runs the imported `sub3` behavior `init` method, this time passes in which node to attach the behavior to (default is same as parent) and also passes through some options.
