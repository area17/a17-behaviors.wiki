A17 Behaviors have principally been developed to work with a [Webpack](https://webpack.js.org/) build process. The build includes both ESM and CommonJS modules.

This setup guide will talk through:

* installing `a17-behaviors` and `webpack`
* a note on `a17-behaviors` dependencies
* a file structure,
* a basic Webpack set up,
* required CSS
* creating a behavior,
* importing behaviors,
* and finally, initialising behavior management.

## Installation

```console
$ npm install @area17/a17-behaviors
$ npm install webpack
$ npm install webpack-cli
$ npm install webpack-merge
$ npm install webpack-watch-files-plugin
```

## `a17-behaviors` dependencies

`a17-behaviors` has a dependency on [`a17-helpers`](https://www.npmjs.com/package/@area17/a17-helpers) for:

* [`isBreakpoint`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/isBreakpoint.js) - a utility to compare a given breakpoint name with the currently displayed breakpoint, allows straight comparisons like "is breakpoint medium?" (`isBreakpoint('md')`) and also, more useful comparisons like "is breakpoint larger than medium?" (`isBreakpoint('md+')`), used when wanting to trigger behaviors at certain breakpoints
* [`purgeProperties`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/purgeProperties.js) - a utility to remove all properties from an object, used when destroying behaviors on DOM nodes removed from the document
* [`resized`](https://code.area17.com/a17/a17-helpers/-/blob/master/src/utility/resized.js) - a debounced resize event which also keeps track of the currently active breakpoint

## File structure

For the purposes of this setup guide, lets assume the following folder structure:

```
.
+-- /src/
|   +-- application.js
|   +-- behaviors.js
|   +-- /behaviors/
|       +-- myBehavior.js
|       +-- anotherBehavior.js
```

These paths you'll alter to suit project set up.

## Webpack config

Webpack configuration is a world and mystery all to itself sometimes. This setup guide assumes Webpack 5. For dynamically loaded behaviors, we're using [Webpack Dynamic Imports](https://webpack.js.org/guides/code-splitting/) and we need to pass some `process.env` variables through. Your exact set up will change depending on your project needs, this example intentionally keeps it simple.

This set up is split into 3 files:

* `webpack.common.js` - shared set up between environments
* `webpack.dev.js` - development specific setup (you may want to include [Webpack dev server](https://webpack.js.org/configuration/dev-server/) here)
* `webpack.prod.js` - production code specific set up

### `webpack.common.js`

```JavaScript
const path = require('path');
const webpack = require('webpack');
const WatchExternalFilesPlugin = require('webpack-watch-files-plugin').default;

module.exports = {
  entry: {
    application: './src/application.js',
  },
  output: {
    filename: '[name].js',
    path: path.resolve(__dirname, 'public'),
    clean: true,
    publicPath: process.env.ASSET_PATH || '/'
  },
  plugins: [
    new WatchExternalFilesPlugin({
      files: [
        './src/behaviors/*.js' // dynamically imported behaviors aren't imported into the main application JS and so Webpack's watcher may not pick up on changes to dynamically imported behaviors, this `WatchExternalFilesPlugin` makes watching of dynamically imported behaviors more reliable 
      ]
    }),
    new webpack.DefinePlugin({
      'process.env.BEHAVIORS_PATH': JSON.stringify('/src/behaviors/'), // required for dynamically loaded behaviors, tells A17-Behaviors where your behavior JS files live
      'process.env.BEHAVIORS_EXTENSION': JSON.stringify('js') // required for dynamically loaded behaviors, tells A17-Behaviors what your JS file extension is
    }),
  ]
};
```

### `webpack.dev.js`

```JavaScript
const webpack = require('webpack');
const path = require('path');
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'development',
  devtool: 'inline-source-map',
  devServer: {
    contentBase: './dist',
  },
  plugins: [
    new webpack.DefinePlugin({
      'process.env.MODE': JSON.stringify('development'),
    }),
  ]
});
```

### `webpack.prod.js`

```JavaScript
const webpack = require('webpack');
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'production',
  plugins: [
    new webpack.DefinePlugin({
      'process.env.MODE': JSON.stringify('production'),
    }),
  ],
});
```

### Key difference between `dev` and `prod`

Is sending `process.env.MODE = 'development'` instead of `process.env.MODE = 'production'`. This allows for additional debugging options when running behaviors in the browser. If you don't require them, then you don't need to send any `process.env.MODE`.

## Required CSS

To enable breakpoint checking we need a way for the JavaScript to easily be able to determine the currently active breakpoint, this simple CSS allows this.

Set up `:root` variables changing a `--breakpoint` value at each of your breakpoints, with the name of your breakpoint. If using [A17's Tailwind](https://www.npmjs.com/package/@area17/a17-tailwind-plugins) plugins or [A17's SCSS](https://www.npmjs.com/package/@area17/a17-boilerplate) set up, this is likely done for you.

We *could* use `window.matchMedia` for this instead, but, it would mean sharing and comparing breakpoint information and its easier just to read it from a CSS variable.

```CSS
<style>
    :root {
      --breakpoint: xs;
    }
    @media screen and (min-width: 544px) {
      :root {
        --breakpoint: sm;
      }
    }
    @media screen and (min-width: 650px) {
      :root {
        --breakpoint: md;
      }
    }
    @media screen and (min-width: 990px) {
      :root {
        --breakpoint: lg;
      }
    }
    @media screen and (min-width: 1300px) {
      :root {
        --breakpoint: xl;
      }
    }
    @media screen and (min-width: 1520px) {
      :root {
        --breakpoint: xxl;
      }
    }
</style>
```

## Creating a behavior - `myBehavior.js`


```JavaScript
import { createBehavior } from '@area17/a17-behaviors';

const myBehavior = createBehavior('myBehavior',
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

export default myBehavior;
```

## Importing behaviors (Critical behaviors) - `src/behaviors.js`

```JavaScript
export { default as myBehavior } from './behaviors/myBehavior';
export { default as anotherBehavior } from './behaviors/anotherBehavior';
```

Of course, in your project, you're likely to have many "critical" behaviors.

## Initialising behavior management - `src/application.js`

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors'; // Critical behaviors

window.A17 = window.A17 || {}; // currently namespaced name *is* important

document.addEventListener('DOMContentLoaded', () => {
    // expose manageBehaviors
    window.A17.behaviors = manageBehaviors;
    // init behaviors!
    window.A17.behaviors.init(Behaviors, {
      breakpoints: ['sm', 'md', 'lg', 'xl']; // tell this app what your breakpoint names are, in size order, manageBehaviors will read a CSS variable and compare for media scoped behaviors, default is ['xs', 'sm', 'md', 'lg', 'xl', 'xxl']
    });
});
```
