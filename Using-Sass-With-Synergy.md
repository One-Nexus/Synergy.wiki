Synergy by default uses JavaScript to handle a module's styles ([learn more](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules)). You can alternatively use Sass for styling your modules.

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

* [Importing Sass File Into The Interface](#importing-sass-file-into-the-interface)
* [Single App Sass file](#single-app-sass-file)
* [Creating a Sass Module](#creating-a-sass-module)
* [Themes](#themes)
* [Environment Variables](#environment-variables)

> Checkout [Synergy-Boilerplate-Sass](https://github.com/One-Nexus/Synergy-Boilerplate-Sass) for a minimal working demo

## Importing Sass File Into The Interface

The best way to inject your module's Sass styles into your app is by importing the module's Sass file into your [module's interface](https://github.com/One-Nexus/Synergy/wiki/Module-Interface), ensuring you have an appropriate loader (e.g. [Webpack's Sass Loader](https://github.com/webpack-contrib/sass-loader)).

##### Example

###### Accordion.jsx

```jsx
import layout from './layout.scss';

...
```

###### config.js

> Learn more about using [JavaScript/JSON for configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#configuration)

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
|   |   |-- config.js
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

When using Sass, you will either have to duplicate any required configuration in the module's Sass file, or use [JavaScript/JSON configuration](https://github.com/One-Nexus/Cell/wiki/JavaScript-Configuration) for your modules and import them into Sass:

###### modules/Accordion/config.js

```js
export default (theme) => ({
    'name': 'accordion',
    'someOption': true,
    ...
});
```

###### modules/Accordion/styles.scss

> [Ensure your Sass compiler is setup to allow JavaScript/JSON imports](https://github.com/One-Nexus/Cell/wiki/JavaScript-Configuration)

* Use the [`this()`](https://github.com/One-Nexus/Cell/wiki/Utility-Functions#this) utility function to retrieve configuration values

```scss
// configuration will now exist under the `$config` variable
@import 'config.js';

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
@import 'config.js';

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

If you use themes in conjunction with JavaScript/JSON for your module's configuration, your configuration can exist as a function that accepts a `theme` argument, exposing your theme to your module's configuration, or it can exist as a plain object. In addition to this, your theme can also be exposed to Sass (accessible by calling the `$theme` variable in Sass).

Synergy uses [Synergy-Sass-Importer](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki) for handling JavaScript/JSON imports in Sass. Please see the [Synergy-Sass-Importer wiki]((https://github.com/One-Nexus/Synergy-Sass-Importer/wiki)) for documentation on using themes with Synergy and Sass.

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

> See the [`APP`](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki/Passing-Themes-to-Sass-Through-Node#APP) option of Synergy-Sass-Importer