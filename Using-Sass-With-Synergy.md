Synergy by default uses JavaScript to handle a module's styles ([learn more](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules)). You can alternatively use Sass for styling your modules.

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

* [Importing Sass File Into The Interface](#importing-sass-file-into-the-interface)
* [Single App Sass file](#single-app-sass-file)
* [Creating a Sass Module](#creating-a-sass-module)
* [Themes](#themes)
* [Environment Variables](#environment-variables)

## Importing Sass File Into The Interface

The best way to inject your module's Sass styles into your app is by importing the module's Sass file into your [module's interface](https://github.com/One-Nexus/Synergy/wiki/Module-Interface), ensuring you have an appropriate loader (e.g. [Webpack's Sass Loader](https://github.com/webpack-contrib/sass-loader)).

##### Example

###### Accordion.jsx

```jsx
import layout from './layout.scss';

...
```

###### config.js

> Learn more about using [JavaScript/JSON for configuration](#TODO)

```js
export default (theme) => ({
    'name': 'accordion',
    ...
});
```

###### layout.scss

> You must import the `Cell` library into module's Sass file

> Ensure your Sass compiler is setup to use the [Synergy-Sass-Importer](https://github.com/One-Nexus/Synergy-Sass-Importer)

```scss
@import '~@onenexus/cell/dist/cell';
@import 'config.js';

@include module {
    ...
}
```

>__Tip:__ Checkout the[`sass-resource-loader`](https://github.com/shakacode/sass-resources-loader) package if you want to avoid having to import Cell into every module's Sass file

## Single App Sass file

Alternatively, you can go a bit more old-school and have a single `.css` file for your app, which will require a corresponding `app.scss` file or equivalent thereof.

Taking an `Accordion` module as an example, the project may resemble the following (note the `app.scss` file):

```
|-- modules
|   |-- Accordion
|   |   |-- Accordion.jsx
|   |   |-- configuration.js
|   |   |-- interactions.js
|   |   |-- styles.scss
|-- app.scss
```

Import all required modules' corresponding Sass files:

###### app.scss

```scss
@import '/modules/Accordion/styles';
...
```

###### Import `app.scss` Into Your App

> Ensure you have the correct Sass/Scss loaders setup

```js
import './app.scss';
...
```

## Creating a Sass Module

> See the [styles](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#styles) section of the [Module Realms](https://github.com/One-Nexus/Synergy/wiki/Module-Realms) page for more information

> See the [Creating a Module](https://github.com/One-Nexus/Cell/wiki/Creating-a-Module#example-structure) page of the [Cell Wiki](https://github.com/One-Nexus/Cell/wiki) for more information

### Module Configuration

> [Learn more about Module Configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration)

> [Learn more about configuring a module with Cell](https://github.com/One-Nexus/Cell/wiki/Module-Configuration)

When using Sass, you will either have to duplicate any required configuration in the module's Sass file, or use [JavaScript/JSON configuration](#todo) for your modules.

###### modules/Accordion/configuration.js

```js
export default (theme) => ({
    'name': 'accordion',
    'someOption': true,
    ...
});
```

###### modules/Accordion/styles.scss

> [Ensure your Sass compiler is setup to allow JavaScript/JSON imports](https://github.com/One-Nexus/Cell/wiki/JSON-Configuration)

* Use the [`this()`](https://github.com/One-Nexus/Cell/wiki/Utility-Functions#this) utility function to retrieve configuration values

```scss
// configuration will now exist under the `$config` variable
@import 'configuration.js';

@include module {
    @if this('someOption') {
        color: red;
    }
    ...
}
```

> [Learn how to apply cosmetic styles to your modules using configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration#apply-cosmetic-styles-via-configuration)

### Sass-Level Configuration

> N.B: If using Synergy as recommended it's unlikely you would require Sass-level configuration

You can make the module configurable at the Sass level by wrapping it in a mixin that accepts a custom options argument and then including the mixin passing your custom configuration values. 

This is really only useful if you have a single CSS file for your app and include your mixins separatly from where they are defined (as opposed to importing your module's Sass file into the [module interface](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#interface)).

* Use the `config()` utility function to merge default and custom configuration values
* Use the [`this()`](https://github.com/One-Nexus/Cell/wiki/Utility-Functions#this) utility function to retrieve configuration values 

###### modules/Accordion/styles.scss

```scss
// default configuration will now exist under the `$config` variable
@import 'configuration.js';

@mixin Accordion($custom: ()) {
    // merge default and custom configuration
    $config: config($config, $custom);

    @include module($config) {
        color: this('someOption');
        ...
    }
}
```

###### Usage

```scss
@import 'modules/Accordion/styles.scss';

@include Accordion((
    'someOption': red
));
```

## Themes

> [Learn more about Synergy themes](https://github.com/One-Nexus/Synergy/wiki/Themes)

If you use themes in conjunction with JavaScript for your module's configuration, your configuration can exist as a function that accepts a `theme` argument, exposing your theme to your module's configuration. In addition to this, your theme can also be exposed to Sass (accessible by calling the `$theme` variable in Sass).

Themes can exist either as JSON or JavaScript files. If your theme exists as a JavaScript file, it must export either an object or a function that returns an object. If exporting a function, the function can accept a single argument to act as a [foundation theme](#TODO) on which subsequent themes will be based off (this is to avoid having to duplicate common properties between themes, whilst allowing you to use those properties' values in themes themselves).

> See the [Synergy-Sass-Importer wiki](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki) for full documentation

###### modules/Accordion/config.js

```js
export default (theme) => ({
    'name': 'accordion',
    'someOption': theme.someProperty || false,
    ...
});
```

###### modules/Accordion/styles.scss

```scss
@import 'config.js';

@include module {
    @debug this('someOption'); // keep reading to see how this should output `true`
    ...
}
```

###### foundation.js

> Unlike configuration and themes, your foundation file (if you use one) must export a plain JavaScript object (i.e not a function)

```js
export default {
    someProperty: false,
    colors: {
        primary: 'red',
        secondary: 'blue'
    },
    sizes: {
        primary: '12px',
        secondary: '16px'
    }
};
```

###### themes/myTheme.js

> Inside your theme file, the `theme` argument can be used to pass foundation and theme values within the theme itself, by ensuring properties are added as a function that returns the desired value ([learn more](#theme-as-a-function))

```js
export default (theme) => ({
    someProperty: true,
    colors: {
        secondary: 'green'
    },
    someNewThing: {
        someProperty: () => theme.colors.primary // 'red'
    },
    modules: {
        // Module configuration can be overwritten by themes (see - https://git.io/fjBww)
        Accordion: {
            'color': () => theme.colors.secondary // 'green',
            'font-size': () => theme.sizes.primary // '12px',
            'font-weight': 'bold' // static values do not need to be passed as functions
        }
    }
    ...
});
```

### Ensuring Theme Values Are Exposed To Sass

If using themes, some setup to your local environment is required to ensure Node exposes your themes to Sass (as well as to ensure hot-reloading works properly, if you use hot-reloading).

> See the [Passing Themes to Sass Through Node](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki/Passing-Themes-to-Sass-Through-Node) page of the Synergy-Sass-Importer wiki.

## Environment Variables

You can pass [environment variables](https://github.com/One-Nexus/Synergy/wiki/Environment-Variables) to the Sass realm, or in other words set globals variables in Sass during compile time through node.

### Using Webpack

* import `transformJStoSass` from [`sass-json-importer`](https://github.com/One-Nexus/sass-json-importer) (installed with Synergy)
* pass data as argument to `transformJStoSass` function and assign to [`data` property of `sass-loader`](https://github.com/webpack-contrib/sass-loader#environment-variables)

###### webpack.config.babel.js

```js
import { transformJStoSass } from '@onenexus/sass-json-importer';

export default function(env) {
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
                                data: transformJStoSass({
                                    someProperty: 'someValue'
                                }),
                                ...
                            }
                        }
                    ]
                }
            ] 
        },
        ...
    }
```

...`someProperty` will now be available in Sass:

```scss
@debug $someProperty; // outputs 'someValue'
```

### Using Synergy-Sass-Importer

> See the [`CAST_TO_SASS`](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki/Passing-Themes-to-Sass-Through-Node#CAST_TO_SASS) option of Synergy-Sass-Importer