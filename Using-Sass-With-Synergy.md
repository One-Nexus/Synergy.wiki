Synergy by default uses JavaScript to handle a module's styles ([learn more](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules)). You can alternatively use Sass for styling your modules.

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

* [Setup](#setup)
* [Importing Sass File Into Modules](#importing-sass-file-into-modules)
* [Single App Sass file](#single-app-sass-file)
* [Global Variables Via Webpack](#global-variables-via-webpack)

> Checkout [Synergy-Boilerplate-Sass](https://github.com/One-Nexus/Synergy-Boilerplate-Sass) for a minimal working demo

## Setup

Using Sass with Synergy requires [Synergy-Sass-Importer](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki) in the build pipeline. Synergy comes with [Cell](https://github.com/One-Nexus/Cell) as a dependency, which comes with Synergy-Sass-Importer as a dependency, which means it does not need to be installed separatly. Simply pass Synergy-Sass-Importer as an [importer](https://sass-lang.com/documentation/js-api#importer) in your Sass's configuration.

#### Using Webpack

```js
// ES6 Imports
import SassJSONImporter from '@onenexus/synergy-sass-importer';

// OR CommonJS
const SassJSONImporter = require('@onenexus/synergy-sass-importer');

export default function() {
  return {
    ...
  
    module: { 
      rules: [ 
        {
          test: /\.scss$/,
          use: [
            {
              loader: 'sass-loader', 
              options: {
                sassOptions: {
                  importer: SynergySassImporter
                }
              }
            }
          ]
        }
      ]
    },
  
    ...
  }
}
```

#### `.sassrc.js`

> Useful if using something like [Parcel.js](https://parceljs.org/)

```js
const SassJSONImporter = require('@onenexus/synergy-sass-importer');

module.exports = {
  importer: SynergySassImporter
}
```

## Importing Sass Files Into Modules

The best way to inject your Module's Sass styles into your app is by importing the Module's Sass file into your Module's main JSX/JS/index file, ensuring you have an appropriate loader (e.g. [Webpack's Sass Loader](https://github.com/webpack-contrib/sass-loader)).

> See the [Creating a Module page](https://github.com/One-Nexus/Cell/wiki/Creating-a-Module) of the Cell wiki for more information on how to use Cell

##### Example

###### /modules/Accordion/index.jsx

```jsx
import './layout.scss';

...
```

###### /modules/Accordion/config.js

> Learn more about using [JavaScript/JSON for configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#configuration)

```js
export default (theme) => ({
  'name': 'accordion',
  ...
});
```

###### /modules/Accordion/layout.scss

> You must import the `Cell` library into the Module's Sass file

> Ensure your Sass compiler is setup to use [Synergy-Sass-Importer](https://github.com/One-Nexus/Synergy-Sass-Importer)

```scss
@import '~@onenexus/cell/dist/cell';
@import 'config.js';

@include module {
  ...
}
```

>__Tip:__ Checkout the[`sass-resource-loader`](https://github.com/shakacode/sass-resources-loader) package if you want to avoid having to import Cell into every module's Sass file

###### Importing Theme Into `layout.scss` 

If your project has a [theme](https://github.com/One-Nexus/Synergy/wiki/Themes), and [your Module's configuration uses the theme](https://github.com/One-Nexus/Lucid/wiki/Config#exposing-the-theme-to-modules-config) (as shown above), then you must also import the `theme` into your Module's Sass file (e.g. `/modules/Accordion/layout.scss`) ([learn more](https://github.com/One-Nexus/Synergy-Sass-Importer#themes)) *before* importing its corresponding config file:

```scss
@import '~@onenexus/cell/dist/cell';
@import '../../themes/myTheme.js';
@import 'config.js';

@include module {
  ...
}
```

>__Tip:__ Checkout the[`sass-resource-loader`](https://github.com/shakacode/sass-resources-loader) package if you want to avoid having to import the theme into every module's Sass file

## Single App Sass file

Alternatively, you can go a bit more old-school and have a single `.css` file for your app, which will require a corresponding `app.scss` file or equivalent thereof.

Taking an `Accordion` module as an example, the project may resemble the following (note the `app.scss` file):

```
|-- modules
|   |-- Accordion
|   |   |-- index.jsx
|   |   |-- config.js
|   |   |-- layout.scss
|-- app.scss
```

Import all required Modules' corresponding Sass files:

> This method allows you to only import the Cell library once

###### app.scss

```scss
@import '~@onenexus/cell/dist/cell';
@import '/modules/Accordion/layout';
...
```

###### Import `app.scss` Into Your App

> Ensure you have the correct Sass/Scss loaders setup

```js
import './app.scss';
...
```

## Global Variables Via Webpack

You can set globals variables in Sass during compile time through Node via Webpack.

* import `transformJStoSass` from [`@onenexus/synergy-sass-importer`](https://github.com/One-Nexus/synergy-sass-importer) (installed with Synergy)
* pass data as argument to `transformJStoSass` function and assign to [`prependData` property of `sass-loader`](https://github.com/webpack-contrib/sass-loader#prependdata)

###### webpack.config.babel.js

```js
import { default as SassJSONImporter, transformJStoSass } from '@onenexus/synergy-sass-importer';

export default function() {
  return {
    ...
  
    module: { 
      loaders: [ 
        {
          test: /\.scss$/,
          use: [
            ...
            {
              loader: 'sass-loader', 
              options: {
                prependData: transformJStoSass({
                  someProperty: 'someValue',
                  someObject: {
                    someNestedProperty: 42
                  }
                }),
                sassOptions: {
                  importer: SynergySassImporter
                }
              }
            }
          ]
        }
      ]
    },

    ...
  }
}
```

...now within your Sass:

```scss
@debug $someProperty; // 'someValue'
@debug map-get($someObject, 'someNestedProperty'); // 42
```