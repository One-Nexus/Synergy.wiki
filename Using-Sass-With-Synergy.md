Synergy by default uses JavaScript to handle a module's styles ([learn more](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules)). You can alternatively use Sass for styling your modules.

> Synergy uses [Cell](#TODO) for styling modules with Sass

If using Sass to style your Synergy modules, it will be assumed that your project has a global Sass file that your app consumes; if not, you'll need to create one.

Taking an `accordion` module as an example, the project may now resemble the following (note the `app.scss` file):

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

The first thing is to ensure that the app is importing any modules it requires:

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
        "someOption": "blue",
        ...
    }
}
```

###### modules/accordion/assets/styles.scss

> [Ensure your Sass compiler is setup to allow JSON imports](#TODO)

* Pass `$config` to the `module` mixin
* Use the [`option()`] utility function to retrieve configuration values 

```scss
// configuration will now exist under the `$config` variable
@import 'configuration.json';

@include module($config) {
    color: option($config, 'someOption');
    ...
}
```

### Sass-Level Configuration

You can make the module configurable at the Sass level by wrapping it in a mixin that accepts a custom options argument and then including the mixin passing your custom configuration values.

* Use the `config()` utility function to merge default and custom configuration values
* Use the [`this()`] utility function to retrieve configuration values 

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