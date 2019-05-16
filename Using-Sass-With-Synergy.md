Synergy by default uses JavaScript to handle a module's styles ([learn more](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules)). You can alternatively use Sass for styling your modules.

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

## Importing Sass File Into The Interface

The best way to inject your module's Sass styles into your app is by importing the module's Sass file into your [module's interface](#TODO), ensuring you have an appropriate loader (e.g. [Webpack's Sass Loader](https://github.com/webpack-contrib/sass-loader)).

##### Example

###### accordion.jsx

```jsx
import layout from './assets/layout.scss';

...
```

###### config.json

> It's import your configuration exists under a `config` key; this will automatically create a `$config` variable when imported into Sass

```js
{
    "config": {
        "name": "accordion",
        ...
    }
}
```

###### layout.scss

> You must import the `Cell` library into module's Sass file

> Your config must exist as JSON in order to be imported by Sass ([learn more](#TODO))

```scss
@import '~@onenexus/cell/dist/cell';
@import 'config.json';

@include module {
    ...
}
```

>__Tip:__ Checkout the[`sass-resource-loader`](https://github.com/shakacode/sass-resources-loader) package if you want to avoid having to import Cell into every module's Sass file

## Single App Sass file

Alternatively, you can go a bit more old-school and have a single `.css` file for your app, which will require a corresponding `app.scss` file or equivalent thereof.

Taking an `accordion` module as an example, the project may resemble the following (note the `app.scss` file):

```
|-- modules
|   |-- accordion
|   |   |-- assets
|   |   |   |-- configuration.json
|   |   |   |-- interactions.js
|   |   |   |-- styles.scss
|   |   |-- accordion.jsx
|-- app.scss
```

Import all required modules' corresponding Sass files:

###### app.scss

```scss
@import '/modules/accordion/assets/styles';
```

## Creating a Sass Module

> See the [styles](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#styles) section of the [Module Realms](https://github.com/One-Nexus/Synergy/wiki/Module-Realms) page for more information

> See the [Creating a Module](https://github.com/One-Nexus/Cell/wiki/Creating-a-Module#example-structure) page of the [Cell Wiki](https://github.com/One-Nexus/Cell/wiki) for more information

### Module Configuration

> [Learn more about Module Configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration)

> [Learn more about configuring a module with Cell](https://github.com/One-Nexus/Cell/wiki/Module-Configuration)

If using Sass, you will either have to duplicate any required configuration in the module's Sass file, or use [JSON configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#json) for your modules. If you want to keep the traditional `.js` configuration for a module, you will need to dynamically generate a corresponding JSON file at build time for your module's Sass file to import. Synergy does not currently provide an out-the-box solution for this (but it's a planned feature!).

###### modules/accordion/assets/configuration.json

```js
{
    "config": {
        "name": "accordion",
        "someOption": true,
        ...
    }
}
```

###### modules/accordion/assets/styles.scss

> [Ensure your Sass compiler is setup to allow JSON imports](#TODO)

* Use the [`this()`](#TODO) utility function to retrieve configuration values

```scss
// configuration will now exist under the `$config` variable
@import 'configuration.json';

@include module {
    @if this('someOption') {
        color: red;
    }
    ...
}
```

### Sass-Level Configuration

You can make the module configurable at the Sass level by wrapping it in a mixin that accepts a custom options argument and then including the mixin passing your custom configuration values.

* Use the `config()` utility function to merge default and custom configuration values
* Use the [`this()`](#TODO) utility function to retrieve configuration values 

```scss
// configuration will now exist under the `$config` variable
@import 'configuration.json';

@mixin accordion($custom: ()) {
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
@import 'modules/accordion/assets/styles.scss';

@include accordion((
    'someOption': red
));
```

## Themes

@TODO