Behavior is only run if element comes close to being in view. If the behavior module is not already loaded, then then an attempt to `import` the module will be made and then the behavior will be initialised.

```HTML
<div data-behavior-lazy="MyBehavior">
  ...
</div>
```

With `options`:

```HTML
<div data-behavior-lazy="MyBehavior" data-mybehavior-foo="bar">
  ...
</div>
```
