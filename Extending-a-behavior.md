## Purpose

This page covers `extendBehavior()`.

Use it when you want a new behavior that reuses most of an existing one but changes a few methods or lifecycle hooks.

## Signature

```javascript
extendBehavior(behavior, name, methods, lifecycle);
```

Arguments:

1. the behavior you want to extend
2. the new behavior name
3. an object of methods to add or replace
4. an object of lifecycle methods to add or replace

If a method or lifecycle hook uses the same name as the parent behavior, the new one replaces it.

## Basic example

Parent behavior:

```javascript
import { createBehavior } from '@area17/a17-behaviors';

const Parent = createBehavior(
  'Parent',
  {
    logFoo() {
      console.log(this.foo);
    },
  },
  {
    init() {
      this.foo = 'foo';
      this.logFoo();
    },
  }
);

export default Parent;
```

Extended behavior:

```javascript
import { extendBehavior } from '@area17/a17-behaviors';
import Parent from './Parent';

const Child = extendBehavior(
  Parent,
  'Child',
  {
    logFoo() {
      console.log(`foo = ${this.foo}`);
    },
  }
);

export default Child;
```

Markup:

```html
<div data-behavior="Parent"></div>
<div data-behavior="Child"></div>
```

In this example:

- `Parent` still logs `foo`
- `Child` reuses the parent behavior structure
- `Child` replaces only the `logFoo()` method

## Overriding lifecycle hooks

You can also replace lifecycle methods.

Parent behavior:

```javascript
import { createBehavior } from '@area17/a17-behaviors';

const Parent = createBehavior(
  'Parent',
  {
    logFoo() {
      console.log(this.foo);
    },
  },
  {
    init() {
      this.foo = 'parent-foo';
      this.logFoo();
    },
  }
);

export default Parent;
```

Extended behavior:

```javascript
import { extendBehavior } from '@area17/a17-behaviors';
import Parent from './Parent';

const Child = extendBehavior(
  Parent,
  'Child',
  {
    logBar() {
      console.log(this.bar);
    },
  },
  {
    init() {
      this.foo = 'child-foo';
      this.bar = 'child-bar';
      this.logFoo();
      this.logBar();
    },
  }
);

export default Child;
```

Here:

- `Child` keeps the parent's methods unless replaced
- `Child` adds a new `logBar()` method
- `Child` replaces the parent's `init()` lifecycle hook

## When extension is useful

`extendBehavior()` is useful when:

- a family of behaviors shares the same structure
- one variation only needs a small method override
- you want to keep related behavior logic close together

## When not to use it

It is probably not the right tool if:

- the child behavior is mostly different from the parent
- the shared logic is small enough to extract into plain helper functions
- the inheritance relationship makes the behavior harder to understand

In those cases, separate behaviors are usually clearer.

## Related pages

- [Writing a Behavior](https://github.com/area17/a17-behaviors/wiki/Writing-a-Behavior)
- [Anatomy of a behavior](https://github.com/area17/a17-behaviors/wiki/Anatomy-of-a-behavior)
