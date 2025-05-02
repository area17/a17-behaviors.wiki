# Setup

* Required CSS
* Importing multiple behaviors
* Vite setup
* Webpack setup

## 🧪 Required CSS

To enable breakpoint checking we need a way for the JavaScript to easily be able to determine the currently active breakpoint, this simple CSS allows this.

Set up `:root` variables changing a `--breakpoint` value at each of your breakpoints, with the name of your breakpoint. If using [A17 Tailwind Plugins](https://www.npmjs.com/package/@area17/a17-tailwind-plugins) or [A17 SCSS Utilities](https://github.com/area17/scss-utilities) then this set up is likely done for you.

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

## ⚙️ Importing multiple behaviors

As the number of behavior increases, you may not want to import them all into your main application JavaScript.

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import accordion from './behaviors/accordion';
import readMore from './behaviors/readMore';
import showAlert from './behaviors/showAlert';
...

document.addEventListener('DOMContentLoaded', () => {
    manageBehaviors.init({
        accordion,
        readMore,
        showAlert,
        ...
    }, {
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    });
});
```

You may choose to make a stub file to import your behaviors into. For example we often use a `/src/behaviors/index.js`:

```JavaScript
export { default as accordion } from './behaviors/accordion';
export { default as readMore } from './behaviors/readMore';
export { default as showAlert } from './behaviors/showAlert';
```

And then in our `application.js`:

```JavaScript
import { manageBehaviors } from '@area17/a17-behaviors';
import * as Behaviors from './behaviors';
...

document.addEventListener('DOMContentLoaded', () => {
    manageBehaviors.init(Behaviors, {
        breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    });
});
```

## Building JS files with A17 Behaviors

### Key difference between `dev` and `prod`

Is sending `process.env.MODE = 'development'` instead of `process.env.MODE = 'production'`. This allows for additional debugging options when running behaviors in the browser. If you don't require them, then you don't need to send any `process.env.MODE`.

### ⚙️ Vite setup

See [Vite's setup guide](https://vite.dev/guide/) to set up your project with Vite, it should pick up your application JS and the only thing you may want to do is to include `process.env.MODE` to swap between `development` and `production` modes.

#### Sending `process.env.MODE` inside `vite.config.js`

```JavaScript
import { resolve } from 'path'
import { defineConfig } from 'vite'
import environmentPlugin from 'vite-plugin-environment'

export default ({ mode }) => defineConfig({
    plugins: [
        environmentPlugin({
            MODE: mode,
        })
    ],
});
```

#### Dynamic behaviors with Vite

Dynamic behaviors allow you to load behaviors as and when you require them, as opposed to bundling all your behaviors in your main application JS file. They require a little extra config based on your build stack to build and chunk the files.

**Note** Versions before `v0.5.0` didn't support dynamic behaviors with Vite due to some limitations from [Rollup](https://github.com/rollup/plugins/tree/master/packages/dynamic-import-vars#limitations)

##### Step 1 - Add `@` alias inside `vite.config.js`

```JavaScript
resolve: {
    alias: {
        '@': resolve(__dirname, './src'), // this is the path your JavaScript folder
    }
},
```

This gives Vite somewhere to base its import glob from.

##### Step 2 - Install [vite-plugin-environment](https://github.com/ElMassimo/vite-plugin-environment)

```shell
$ npm install vite-plugin-environment
```

This makes it easier for us to specify `process.env` variables during the Vite build.

##### Step 3 - Set some `env` vars in `vite.config.js`

Add `process.env` variables to tell A17 Behaviors and Vite where to find dynamically loaded behaviors:

```JavaScript
plugins: [
    environmentPlugin({
        MODE: mode,
        BUILD: 'vite', // tells behaviors to use Vite build mode
        BEHAVIORS_PATH: '/behaviors-dynamic', // the folder inside your JavaScript folder to find your behavior files
        BEHAVIORS_EXTENSION: 'js', // the extension of your JS files
    })
],
```

So, our `vite.config.js` could be something like:

```JavaScript
import { resolve } from 'path'
import { defineConfig } from 'vite'
import environmentPlugin from 'vite-plugin-environment'

export default ({ mode }) => defineConfig({
    plugins: [
        environmentPlugin({
            MODE: mode,
            BUILD: 'vite',
            BEHAVIORS_PATH: '/behaviors-dynamic',
            BEHAVIORS_EXTENSION: 'js',
        })
    ],
    resolve: {
        alias: {
            '@': resolve(__dirname, './src'),
        }
    },
    root: resolve(__dirname, './src'),
    build: {
        outDir: resolve(__dirname, './public'),
        emptyOutDir: true,
        assetsDir: '.',
    }
});
```

##### Step 4 - Add a Vite import glob to the FE application JS

Finally we need to tell Vite to go explore your JS directory to create chunks of all the dynamic behaviors to import when required and also to help Vite build a manifest of what files to import. We do this by passing a `dynamicBehaviors` option to `manageBehaviors`.

**Note:** this `import.meta.glob` is specific to Vite and will break any Webpack builds.

```JavaScript
manageBehaviors.init(Behaviors, {
    breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    dynamicBehaviors: import.meta.glob('@/behaviors/*.js'), // NEW
});
```

#### Component folders

What if all your behavior JS files aren't located in one single folder, but instead you have multiple component files and you want to use dynamic imports?

Eg:

```
.
+-- /components/
|   +-- /accordion/
|       +-- accordion.js
|   +-- /readMore/
|       +-- readMore.js
+-- /src/
|   +-- application.js
|   +-- behaviors.js
```

Well, in this case, you have 2 options.

* Alias behaviors
* Specify `process.env.BEHAVIORS_COMPONENT_PATHS`

##### Alias behaviors

The simplist method is to use the Vite config above and make behavior aliases:

```
.
+-- /components/
|   +-- /accordion/
|       +-- accordion.js
|   +-- /readMore/
|       +-- readMore.js
|
+-- /src/
|   +-- application.js
|   +-- behaviors.js
|   +--
|   +-- /behaviors/
|       +-- accordion.js
|       +-- readMore.js
```

Where `/src/behaviors/accordion.js` contains:

```JavaScript
import accordion from '../../components/accordion/accordion';

export default accordion;
```

And now Vite will create chunks of all the behaviors as though all your behavior src files lived in the same folder, you can split between critical and dynamic as needed.

##### Specify `process.env.BEHAVIORS_COMPONENT_PATHS`

With the following file structure:

```
.
+-- /components/
|   +-- /accordion/
|       +-- accordion.js
|   +-- /readMore/
|       +-- readMore.js
+-- /src/
|   +-- application.js
|   +-- behaviors.js
```

###### Step 1 - Add `@` alias inside `vite.config.js`

```JavaScript
resolve: {
    alias: {
        '@': resolve(__dirname, './src'), // this is the path your JavaScript folder
    }
},
```

This gives Vite somewhere to base its import glob from.

###### Step 2 - Install [vite-plugin-environment](https://github.com/ElMassimo/vite-plugin-environment)

```shell
$ npm install vite-plugin-environment
```

This makes it easier for us to specify `process.env` variables during the Vite build.

###### Step 3 - Set some `env` vars in `vite.config.js`

Add `process.env` variables to tell A17 Behaviors and Vite where to find dynamically loaded behaviors:

```JavaScript
plugins: [
    environmentPlugin({
        MODE: mode,
        BUILD: 'vite', // tells behaviors to use Vite build mode
        BEHAVIORS_EXTENSION: 'js', // the extension of your JS files
        BEHAVIORS_COMPONENT_PATHS: { // name/path key/value pairs for each dynamic behavior
          accordion: '/components/accordion/accordion.js',
          readMore: '/components/readMore/readMore.js',
        },
    })
],
```

So, our `vite.config.js` could be something like:

```JavaScript
import { resolve } from 'path'
import { defineConfig } from 'vite'
import environmentPlugin from 'vite-plugin-environment'

export default ({ mode }) => defineConfig({
    plugins: [
        environmentPlugin({
            MODE: mode,
            BUILD: 'vite',
            BEHAVIORS_EXTENSION: 'js',
            BEHAVIORS_COMPONENT_PATHS: {
              accordion: '/components/accordion/accordion.js',
              readMore: '/components/readMore/readMore.js',
            },
        })
    ],
    resolve: {
        alias: {
            '@': resolve(__dirname, './src'),
        }
    },
    root: resolve(__dirname, './src'),
    build: {
        outDir: resolve(__dirname, './public'),
        emptyOutDir: true,
        assetsDir: '.',
    }
});
```

###### Step 4 - Add a Vite import glob to the FE application JS

Finally we need to tell Vite to go explore your JS directory to create chunks of all the dynamic behaviors to import when required and also to help Vite build a manifest of what files to import. We do this by passing a `dynamicBehaviors` option to `manageBehaviors`.

**Note:** this `import.meta.glob` is specific to Vite and will break any Webpack builds.

```JavaScript
manageBehaviors.init(Behaviors, {
    breakpoints: ['xs', 'sm', 'md', 'lg', 'xl', 'xxl'],
    dynamicBehaviors: import.meta.glob('@/components/**/*.js'), // NEW
});
```

You can also specify multiple locations for Vite to check:

```JavaScript
dynamicBehaviors: import.meta.glob(['@/behaviors-dynamic/*.js', '@/components/**/*.js']),
```

#### A mix of components and shared behaviors

It is possible to combine `BEHAVIORS_PATH` and `BEHAVIORS_COMPONENT_PATHS`. When attempting to load a dynamic behavior, `manageBehaviors` will first try `BEHAVIORS_COMPONENT_PATHS` to find a match and then try the `BEHAVIORS_PATH`:

```JavaScript
environmentPlugin({
    MODE: mode,
    BUILD: 'vite',
    BEHAVIORS_PATH: '/behaviors-dynamic',
    BEHAVIORS_EXTENSION: 'js',
    BEHAVIORS_COMPONENT_PATHS: {
      accordion: '/components/accordion/accordion.js',
      readMore: '/components/readMore/readMore.js',
    },
})
```

**Note:** this is not currently possible with Webpack, only with Vite

### ⚙️ Webpack setup

#### Installation

```console
$ npm install @area17/a17-behaviors
$ npm install webpack
$ npm install webpack-cli
$ npm install webpack-merge
$ npm install webpack-watch-files-plugin
```

#### Webpack config

Webpack configuration is a world and mystery all to itself sometimes. This setup guide assumes Webpack 5. Your exact set up will change depending on your project needs, this example intentionally keeps it simple.

This set up is split into 3 files:

* `webpack.common.js` - shared set up between environments
* `webpack.dev.js` - development specific setup (you may want to include [Webpack dev server](https://webpack.js.org/configuration/dev-server/) here)
* `webpack.prod.js` - production code specific set up

For dynamic behaviors, there is a little more Webpack setup required, see [Dynamic behaviors](https://github.com/area17/a17-behaviors/wiki/Dynamic-behaviors).

##### `webpack.common.js`

```JavaScript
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
    publicPath: process.env.ASSET_PATH || '/'
  }
};
```

##### `webpack.dev.js`

```JavaScript
const webpack = require('webpack');
const path = require('path');
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'development',
  devtool: 'inline-source-map',
  plugins: [
    new webpack.DefinePlugin({
      'process.env.MODE': JSON.stringify('development'),
    }),
  ]
});
```

##### `webpack.prod.js`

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

##### Build JS

In your terminal, in your project root directory:

```console
$ webpack --config webpack.dev.js
```

#### Dynamic behaviors with Webpack

Dynamic behaviors allow you to load behaviors as and when you require them, as opposed to bundling all your behaviors in your main application JS file. They require a little extra config based on your build stack to build and chunk the files.

Dynamic behaviors with Webpack are powered by [Webpack Dynamic Imports](https://webpack.js.org/guides/code-splitting/#dynamic-imports).

##### File structure

Firstly, lets assume the following folder structure:

```
.
+-- /src/
|   +-- application.js
|   +-- behaviors.js
|   +-- /behaviors/
|       +-- accordion.js
|       +-- readMore.js
```

That is, all your behavior JS files are in the same folder.

The file names of your behaviors must match the behavior name - so if your behavior is called `accordion` your behavior JS filename will be `accordion.js`. When you run Webpack in production mode you may notice that it creates a chunk with a name like `845.js` - don't rename this, Webpack keeps a manifest internally for dynamic loading.

##### Additional optional depedency

[webpack-watch-files-plugin](https://www.npmjs.com/package/webpack-watch-files-plugin):

```bash
$ npm install webpack-watch-files-plugin
```

Why? Dynamically imported behaviors aren't imported into the main application JS and so Webpack's watcher may not pick up on changes to dynamically imported behaviors, this `WatchExternalFilesPlugin` makes watching of dynamically imported behaviors more reliable.

##### Webpack config

We need to send through some additional `process.env` variables:

```JavaScript
new webpack.DefinePlugin({
  'process.env.BEHAVIORS_PATH': JSON.stringify('/src/behaviors/'), // required for dynamically loaded behaviors, tells A17-Behaviors where your behavior JS files live
  'process.env.BEHAVIORS_EXTENSION': JSON.stringify('js') // required for dynamically loaded behaviors, tells A17-Behaviors what your JS file extension is
}),
```

So, our `webpack.common.js` would be something like:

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
      files: ['./src/behaviors/*.js']
    }),
    new webpack.DefinePlugin({
      'process.env.BEHAVIORS_PATH': JSON.stringify('/src/behaviors/'),
      'process.env.BEHAVIORS_EXTENSION': JSON.stringify('js')
    }),
  ]
};
```

This will make `process.env.BEHAVIORS_PATH` and `process.env.BEHAVIORS_EXTENSION` available as variables within your application JavaScript.

And now Webpack will create chunks of all the behaviors in `/src/behaviors/` ready for importing when required by `manageBehaviors`. This may include critical behaviors already included in the main bundle which may mean your build task takes a fraction longer than it has to. So, you could instead scope your behaviors into different folders:

```
.
+-- /src/
|   +-- application.js
|   +-- behaviors.js
|   +--
|   +-- /behaviors-critical/
|       +-- accordion.js
|   +-- /behaviors-dynamic/
|       +-- readMore.js
```

Then point `'process.env.BEHAVIORS_PATH'` to `JSON.stringify('/src/behaviors-dynamic/')` and make sure your references in `behaviors.js` point to `/behaviors-critical/`.

##### Component folders

What if all your behavior JS files aren't located in one single folder, but instead you have multiple component files and you want to use dynamic imports?

Eg:

```
.
+-- /components/
|   +-- /accordion/
|       +-- accordion.js
|   +-- /readMore/
|       +-- readMore.js
+-- /src/
|   +-- application.js
|   +-- behaviors.js
```

Well, in this case, you have 2 options.

* Alias behaviors
* Specify `process.env.BEHAVIORS_COMPONENT_PATHS`

###### Alias behaviors

The simplist method is to use the Webpack config above and make behavior alises:

```
.
+-- /components/
|   +-- /accordion/
|       +-- accordion.js
|   +-- /readMore/
|       +-- readMore.js
|
+-- /src/
|   +-- application.js
|   +-- behaviors.js
|   +--
|   +-- /behaviors/
|       +-- accordion.js
|       +-- readMore.js
```

Where `/src/behaviors/accordion.js` contains:

```JavaScript
import accordion from '../../components/accordion/accordion';

export default accordion;
```

And now Webpack will create chunks of all the behaviors as though all your behavior src files lived in the same folder, you can split between critical and dynamic as needed.

###### Specify `process.env.BEHAVIORS_COMPONENT_PATHS`

Since `v0.1.8` you can also specify `process.env.BEHAVIORS_COMPONENT_PATHS` within your Webpack config.

Your file structure:

```
.
+-- /components/
|   +-- /accordion/
|       +-- accordion.js
|   +-- /readMore/
|       +-- readMore.js
+-- /src/
|   +-- application.js
|   +-- behaviors.js
```

Specifying `process.env.BEHAVIORS_COMPONENT_PATHS`:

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
      files: ['./components/**/*.js']
    }),
    new webpack.DefinePlugin({
      'process.env.BEHAVIORS_EXTENSION': JSON.stringify('js')
      'process.env.BEHAVIORS_PATH': JSON.stringify('/components/'),
      'process.env.BEHAVIORS_COMPONENT_PATHS': {
        'accordion': JSON.stringify('accordion/'),
        'readMore': JSON.stringify('readMore/')
      },
    }),
  ]
};
```

And now Webpack will create chunks of all the JavaScript files it finds in `/components/` ready for importing when required by `manageBehaviors`; with the caveat being that this may include making chunks for JavaScript files you don't want chunks generating for and so your build task may take a fraction longer than necessary but now we don't have the same option splitting critical from dynamic behaviors.

