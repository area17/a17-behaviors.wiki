## Purpose

This page covers Vite and Webpack configuration for A17 Behaviors.

Use it for:

- passing development or production mode
- Vite configuration
- Webpack configuration
- the extra configuration needed for dynamic behavior loading

If you only need the normal application bootstrap, use [Setup](https://github.com/area17/a17-behaviors/wiki/Setup).

For the concept of critical vs dynamically imported behaviors, see [Core Concepts](https://github.com/area17/a17-behaviors/wiki/Core-Concepts).

## What is required vs optional

### Required for most projects

You usually only need:

- your normal application entry
- `manageBehaviors.init(...)`
- breakpoint CSS from [Setup](https://github.com/area17/a17-behaviors/wiki/Setup)

### Optional

You only need the rest of this page if you want:

- development-only debug helpers
- dynamically imported behaviors
- Vite or Webpack-specific dynamic loading support

## Development vs production

The library checks `process.env.MODE` to decide whether to expose development-only debugging helpers.

- `development` enables the extra debug surface
- `production` keeps that surface out of the runtime

If you do not need those helpers, you do not have to pass `process.env.MODE`.

## Vite

## Basic mode setup

For Vite, the main thing to pass through is `MODE`.

```javascript
import { defineConfig } from 'vite';
import environmentPlugin from 'vite-plugin-environment';

export default ({ mode }) =>
  defineConfig({
    plugins: [
      environmentPlugin({
        MODE: mode,
      }),
    ],
  });
```

## Dynamic behavior loading with Vite

If you want behaviors to load on demand, Vite needs extra configuration.

### What to configure

You need:

- `BUILD: 'vite'`
- a `dynamicBehaviors` import glob passed to `manageBehaviors.init(...)`
- either `BEHAVIORS_PATH` or `BEHAVIORS_COMPONENT_PATHS`

### Simple folder setup

If your dynamic behaviors live in one folder, pass `BEHAVIORS_PATH` and `BEHAVIORS_EXTENSION`.

Example `vite.config.js`:

```javascript
import { resolve } from 'path';
import { defineConfig } from 'vite';
import environmentPlugin from 'vite-plugin-environment';

export default ({ mode }) =>
  defineConfig({
    plugins: [
      environmentPlugin({
        MODE: mode,
        BUILD: 'vite',
        BEHAVIORS_PATH: '/behaviors-dynamic',
        BEHAVIORS_EXTENSION: 'js',
      }),
    ],
    resolve: {
      alias: {
        '@': resolve(__dirname, './src'),
      },
    },
  });
```

Then in your application code:

```javascript
manageBehaviors.init(Behaviors, {
  breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  dynamicBehaviors: import.meta.glob('@/behaviors-dynamic/*.js'),
});
```

### Component-folder setup

If behaviors live inside component folders, use `BEHAVIORS_COMPONENT_PATHS`.

Example:

```javascript
environmentPlugin({
  MODE: mode,
  BUILD: 'vite',
  BEHAVIORS_EXTENSION: 'js',
  BEHAVIORS_COMPONENT_PATHS: {
    accordion: '/components/accordion/accordion.js',
    readMore: '/components/readMore/readMore.js',
  },
});
```

Then use a glob that covers those files:

```javascript
manageBehaviors.init(Behaviors, {
  breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
  dynamicBehaviors: import.meta.glob('@/components/**/*.js'),
});
```

You can also pass multiple locations:

```javascript
dynamicBehaviors: import.meta.glob([
  '@/behaviors-dynamic/*.js',
  '@/components/**/*.js',
]);
```

### Alias-wrapper option

If you want a simpler setup, you can create wrapper files in one behaviors folder and point Vite at that folder instead of mapping every component path explicitly.

That usually keeps the runtime setup easier to understand.

## Webpack

## Basic mode setup

For Webpack, pass `process.env.MODE` through `DefinePlugin`.

Development example:

```javascript
const webpack = require('webpack');

new webpack.DefinePlugin({
  'process.env.MODE': JSON.stringify('development'),
});
```

Production example:

```javascript
const webpack = require('webpack');

new webpack.DefinePlugin({
  'process.env.MODE': JSON.stringify('production'),
});
```

## Dynamic behavior loading with Webpack

Dynamic behavior loading with Webpack is based on dynamic imports.

The simplest setup assumes all dynamic behaviors live in one folder and their filenames match their behavior names.

### Required env values

Pass these through `DefinePlugin`:

```javascript
new webpack.DefinePlugin({
  'process.env.BEHAVIORS_PATH': JSON.stringify('/src/behaviors'),
  'process.env.BEHAVIORS_EXTENSION': JSON.stringify('js'),
});
```

This tells the runtime where to look when it needs to import a behavior dynamically.

### Example structure

```text
src/
  application.js
  behaviors/
    accordion.js
    readMore.js
```

### Common setup shape

```javascript
const path = require('path');
const webpack = require('webpack');

module.exports = {
  entry: {
    application: './src/application.js',
  },
  output: {
    filename: '[name].js',
    path: path.resolve(__dirname, 'public'),
    clean: true,
  },
  plugins: [
    new webpack.DefinePlugin({
      'process.env.MODE': JSON.stringify('development'),
      'process.env.BEHAVIORS_PATH': JSON.stringify('/src/behaviors'),
      'process.env.BEHAVIORS_EXTENSION': JSON.stringify('js'),
    }),
  ],
};
```

## Notes

- Behavior filenames should match behavior names when using path-based dynamic imports.
- Vite supports `dynamicBehaviors` through `import.meta.glob(...)`.
- Webpack uses path-based dynamic import resolution instead.
- Vite can combine `BEHAVIORS_PATH` and `BEHAVIORS_COMPONENT_PATHS`.
- That mixed approach is not supported the same way in the Webpack path.

## Choosing an approach

If you are starting fresh:

- use normal imported behaviors first
- add dynamic loading only where it solves a real bundle-size problem
- prefer the simplest folder shape that matches your project

If your project already uses component folders heavily, either:

- map them with `BEHAVIORS_COMPONENT_PATHS`, or
- create wrapper behavior files in one place

## Related pages

- [Core Concepts](https://github.com/area17/a17-behaviors/wiki/Core-Concepts)
- [Setup](https://github.com/area17/a17-behaviors/wiki/Setup)
- [Managing Behaviors](https://github.com/area17/a17-behaviors/wiki/Managing-Behaviors)
- [Behavior Debugging](https://github.com/area17/a17-behaviors/wiki/Behavior-Debugging)
