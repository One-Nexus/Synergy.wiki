Synergy by default uses JavaScript to handle a module's styles ([learn more](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules)). You can alternatively use Sass for styling your modules.

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

* [Importing Sass File Into The Interface](#importing-sass-file-into-the-interface)
* [Single App Sass file](#single-app-sass-file)
* [Creating a Sass Module](#creating-a-sass-module)
* [Themes](#themes)

## Importing Sass File Into The Interface

The best way to inject your module's Sass styles into your app is by importing the module's Sass file into your [module's interface](https://github.com/One-Nexus/Synergy/wiki/Module-Interface), ensuring you have an appropriate loader (e.g. [Webpack's Sass Loader](https://github.com/webpack-contrib/sass-loader)).

##### Example

###### Accordion.jsx

```jsx
import layout from './layout.scss';

...
```

###### config.json

> It's import your configuration exists under a `config` key; this will automatically create a `$config` variable when imported into Sass

> If you want to use JavaScript for your module's configuration, you will need to generate a JSON file dynamically ([learn how](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration#generate-json-config-using-nodejs))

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

> Your config must exist as JSON in order to be imported by Sass ([learn more](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#configuration))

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

Taking an `Accordion` module as an example, the project may resemble the following (note the `app.scss` file):

```
|-- modules
|   |-- Accordion
|   |   |-- Accordion.jsx
|   |   |-- configuration.json
|   |   |-- interactions.js
|   |   |-- styles.scss
|-- app.scss
```

Import all required modules' corresponding Sass files:

###### app.scss

```scss
@import '/modules/Accordion/styles';
```

## Creating a Sass Module

> See the [styles](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#styles) section of the [Module Realms](https://github.com/One-Nexus/Synergy/wiki/Module-Realms) page for more information

> See the [Creating a Module](https://github.com/One-Nexus/Cell/wiki/Creating-a-Module#example-structure) page of the [Cell Wiki](https://github.com/One-Nexus/Cell/wiki) for more information

### Module Configuration

> [Learn more about Module Configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration)

> [Learn more about configuring a module with Cell](https://github.com/One-Nexus/Cell/wiki/Module-Configuration)

If using Sass, you will either have to duplicate any required configuration in the module's Sass file, or use [JSON configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#json) for your modules. If you want to keep the traditional `.js` configuration for a module, you will need to dynamically generate a corresponding JSON file at build time for your module's Sass file to import ([learn how](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration#generate-json-config-using-nodejs)).

###### modules/Accordion/configuration.json

```js
{
    "config": {
        "name": "accordion",
        "someOption": true,
        ...
    }
}
```

###### modules/Accordion/styles.scss

> [Ensure your Sass compiler is setup to allow JSON imports](https://github.com/One-Nexus/Cell/wiki/JSON-Configuration)

* Use the [`this()`](https://github.com/One-Nexus/Cell/wiki/Utility-Functions#this) utility function to retrieve configuration values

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

> [Learn how to apply cosmetic styles to your modules using configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration#apply-cosmetic-styles-via-configuration)

### Sass-Level Configuration

You can make the module configurable at the Sass level by wrapping it in a mixin that accepts a custom options argument and then including the mixin passing your custom configuration values. 

This is really only useful if you have a single CSS file for your app and include your mixins separatly from where they are defined (as opposed to importing your module's Sass file into the [module interface](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#interface)).

* Use the `config()` utility function to merge default and custom configuration values
* Use the [`this()`](https://github.com/One-Nexus/Cell/wiki/Utility-Functions#this) utility function to retrieve configuration values 

###### modules/Accordion/styles.scss

```scss
// default configuration will now exist under the `$config` variable
@import 'configuration.json';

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

Properties from your theme can only make their way into your module's Sass file through configuration. There is no way to access the theme directly from within your module's Sass file. You must use [JavaScript for your module's configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#javascript) and then use the [`generate-JSON-config`](https://github.com/One-Nexus/generate-JSON-config/wiki) tool to generate JSON files for your modules, which can then be imported by Sass.

###### modules/Accordion/config.js

```js
export default (theme) => ({
    'config': {
        'name': 'accordion',
        'someOption': theme.someProperty,
        ...
    }
});
```

###### modules/Accordion/styles.scss

```scss
@import 'configuration.json';

@include module {
    @debug this('someOption'); // outputs value of `theme.someProperty`
    ...
}
```