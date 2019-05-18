* [Overview](#overview)
* [Configuration Levels](#configuration-levels)
* [Utilising Project Theme](#utilising-project-theme)
* [Apply Cosmetic Styles Via Configuration](#apply-cosmetic-styles-via-configuration)
* [Generate JSON Config Using Node.js](#generate-json-config-using-nodejs)

## Overview

One of the most powerful aspects of Synergy is the ability to configure modules. Synergy allows you to to isolate and abstract all configurable aspects of your UI from the source code and have them stored as configuration, allowing you to modify and update your UI without having to touch any code.

A module's configuration is controlled by the [`configuration realm`](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#configuration), typically as a separate `configuration.{js|json}` file.

* [Learn more about JavaScript configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#javascript)
* [Learn more about JSON configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#json)
* [Learn more about configuration when using Sass for styles](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#sass)
* [Learn more about configuration when using themes](https://github.com/One-Nexus/Synergy/wiki/Themes#overriding-modules)

## Configuration Levels

There are three layers of configuration from which your modules can receive properties, with the highest (third) level taking precedence:

1. Module-level configuration
2. Theme-level configuration
3. Project-level configuration

Project-level configuration will trump theme-level configuration which will trump module-level configuration. This is to allow for overriding module properties at either the theme and/or project level.

### Module-Level Configuration

This is essentially a module's default configuration. Changing a value at this level will affect all instances of the module, and is handled via the module's [configuration realm](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#configuration).

###### ./src/modules/accordion/config.js

```js
export default () => ({
    'name': 'accordion',
    'color': 'red',
    ...
});
```

### Theme-Level Configuration

> [Learn more about creating themes](https://github.com/One-Nexus/Synergy/wiki/Themes)

Configuration for modules can be handled at the theme level. This allows you to override a module's default configuration depending on your theme. Configuration for modules should be added within a `modules` object. The key for your module's configuration should reflect the module's private name.

###### ./src/themes/myTheme.js

```js
export default {
    'modules': {
        'Accordion': {
            'name': 'accordion',
            'color': 'blue',
            ...
        }
    }
}
```

...Accordions will now have a `color` value of `blue` in their configuration, overriding the default value of `red`.

### Project-Level Configuration

It's possible to have a top-level configuration file (to be treated as the "app" or "project" level configuration). Should you need to provide configuration for a module that takes precedence over all themes, you can control it here. As with theme-level configuration, configuration for modules should exist within a `modules` object, which in turn exists within a `ui` object (this is to make it clear that `modules` refers to the UI of your project, otherwise it could be confused for things like node modules, as 'module' is a fairly generic term).

###### ./app.json

```js
{
    "ui": {
        "modules": {
            "Accordion": {
                "name": "accordion",
                "color": "green",
                ...
            }
        }
    }
}
```

...Accordions will now have a `color` value of `green` in their configuration, overriding the theme's value of `blue`.

## Utilising Project Theme

> [Learn more about themes when using Synergy](https://github.com/One-Nexus/Synergy/wiki/Themes)

If your project has a theme (or a global object containing properties to share between Synergy modules), you can expose it to your module's configuration. Your configuration should exist as a JavaScript function that returns the configuration object. The function should expose a `theme` argument ([learn more](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#javascript)).

###### modules/Accordion/config.js

```js
export default (theme) => ({
    'name': 'accordion',
    'color': theme.colors.primary
    ...
});
```

> See the [`Synergy.theme()` method](https://github.com/One-Nexus/Synergy/wiki/Themes#synergytheme) to learn how to expose your theme to your modules

If you use JSON for configuration (or want to access configuration in Sass), all values must be hard-coded. You can, however, dynamically generate JSON configuration files from JavaScript (which can then be imported into Sass), should you need configuration to exist statically as JSON. See the [Generate JSON Config From JavaScript](#generate-json-config-from-javascript) section of this page.

## Apply Cosmetic Styles Via Configuration

> See the [CSS at Scale: Cosmetic vs Layout Properties](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/CSS-at-Scale:-Cosmetic-vs-Layout-Properties) article for more information

CSS can be retrieved from configuration and automatically applied to your modules and components when rendering them, allowing you to keep your module's source code free from any trivial/configurable CSS properties. Module configuration properties are tested against a [list of known CSS properties](https://github.com/esr360/Synergy/blob/master/src/scss/utilities/_css-properties.scss), and if a match is found, the option is treated as a CSS property. You should only use this feature for [*cosmetic*](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/CSS-at-Scale:-Cosmetic-vs-Layout-Properties#the-separation) properties, and not [*layout*](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/CSS-at-Scale:-Cosmetic-vs-Layout-Properties#the-separation) properties.

> Using Sass for styles instead of JavaScript? See the [Using Sass with Synergy](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy) page

* [Pass Cosmetic Styles to Modules](#pass-cosmetic-styles-to-modules)
* [Pass Cosmetic Styles to Components](#pass-cosmetic-styles-to-components)
* [Pass Cosmetic Styles to Sub-Components](#pass-cosmetic-styles-to-sub-components)
* [Pass Cosmetic Styles to Modifiers](#pass-cosmetic-styles-to-modifiers)
* [Configuration Keywords](#configuration-keywords)

### Pass Cosmetic Styles to Modules

###### modules/button/assets/configuration.js

> [Learn more about the configuration realm](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#configuration)

```js
export default () => ({
    'name': 'button',
    'letter-spacing': '-1px',
    'text-transform': 'uppercase'
})
```

...the above `letter-spacing` and `text-transform` properties will be treated as CSS values and applied to `button` modules when rendered.

### Pass Cosmetic Styles to Components

> [Learn more about Components](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#components)

#### Magic Method

* Pass configuration/CSS for a component to a key named after your component (e.g. `panel`); if Synergy can find a corresponding component within the module the styles will be applied

###### modules/accordion/assets/configuration.js

```js
export default () => ({
    'name': 'accordion',
    
    panel: {
        'padding': '1em'
    }
})
```

...the above `padding` property will be treated as CSS and applied to `panel` components of `accordion` modules.

#### Muggle Method

* You can be more explicit if you have concerns about conflicts, and pass configuration for a component to a key that resembles `component(foo)` where `foo` is the name of the component

###### modules/accordion/assets/configuration.js

```js
export default () => ({
    'name': 'accordion',
    
    'component(panel)': {
        'padding': '1em'
    }
})
```

Or alternatively by prepending the key with `_` which is the default [component glue](https://github.com/One-Nexus/Synergy/wiki/Environmental-Variables):

```js
export default () => ({
    'name': 'accordion',
    
    '_panel': {
        'padding': '1em'
    }
})
```

### Pass Cosmetic Styles to Sub-Components

> [Learn more about Sub-Components](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#sub-components)

#### Magic Method

* Pass configuration/CSS for a sub-component to a key named after your sub-component (e.g. `item`); if Synergy can find a corresponding sub-component the styles will be applied

> Caution: In the below example you could not also have `item` as a Component of `header` as Synergy wouldn't know whether `item` should be treated as a Component of the `header` Module or a Sub-Component of the `navigation` Component; if both exist, it will be treated as a Component of the `header` module

###### modules/header/assets/configuration.js

```js
export default () => ({
    'name': 'header',
    
    navigation: {
        item: {
            'padding': '1em'
        }
    }
})
```

...the above `padding` property will be treated as CSS and applied to `item` sub-components of the `navigation` component of the `header` module.

#### Muggle Method

* You can be more explicit if you have concerns about conflicts, and pass configuration for a sub-component to a key that resembles `sub-component(foo)` where `foo` is the name of the sub-component

###### modules/accordion/assets/configuration.js

```js
export default () => ({
    'name': 'header',
    
    navigation: {
        'sub-component(item)': {
            'padding': '1em'
        }
    }
})
```

### Pass Cosmetic Styles to Modifiers

> [Learn more about modifiers](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modifiers)

* Pass configuration for a modifier to a key that resembles `modifier(foo)` where `foo` is the name of the modifier
* Modifiers can be applied to components/sub-components

###### modules/accordion/assets/configuration.js

```js
export default () => ({
    'name': 'accordion',
    
    'modifier(small)': {
        'width': '75%'
    },

    panel: {
        'modifier(open)': {
            'background': 'blue'
        }
    }
})
```

Or alternatively by prepending the key with `-` which is the default [modifier glue](https://github.com/One-Nexus/Synergy/wiki/Environmental-Variables):

```js
export default () => ({
    'name': 'accordion',
    
    '-small': {
        'width': '75%'
    },

    panel: {
        '-open': {
            'background': 'blue'
        }
    }
})
```

...the above `width` value of `75%` will be applied to `accordion` modules that are rendered with a `small` modifier, and the above `background` value of `blue` will be applied to `panel` components that have the `open` modifier.

### Configuration Keywords

Certain keywords unlock special behaviour for configuration. 

* [name](#name)
* [:hover](#hover)
* [:focus](#hover)
* [active](#active)

#### name

The `name` keyword is required for a Synergy module's configuration - the value acts as the module namespace when rendering the module. This can essentially be thought of as the public-facing module name, as opposed to the private/internal one.

#### :hover

> Apply CSS to the `hovered` state of a module/component by passing CSS keys and values to the `:hover` property

```js
export default () => ({
    name: 'accordion',

    panel: {
        ':hover': {
            'background': 'green'
        }
    }
})
```

...the above `background` value of `green` will be applied to `panel` components when they are hovered.

#### :focus

> Apply CSS to the `focused` state of a module/component by passing CSS keys and values to the `:focus` property

```js
export default () => ({
    name: 'button',

    ':focus': {
        'outline': '3px solid red'
    }
})
```

#### active

The `active` keyword does two things:

* Applies CSS to modules/components that have the `active` modifier
* Applies CSS to modules/components that are considered to be [_activated_](https://developer.mozilla.org/en-US/docs/Web/CSS/:active)

```js
export default () => ({
    name: 'button',

    'active': {
        'background': 'blue'
    }
})
```

------

__Note:__ Remember that we are not treating this feature as `CSS-in-JSON` - we are still treating it as general *configuration* from which we cleverly determine CSS properties that only account for *cosmetic* changes, so the end configuration may contain non-CSS properties:

> Synergy encourages encapsulating CSS keys with single quotes, and non-CSS keys with no quotes

```js
export default () => ({
    name: 'accordion',

    panel: {
        defaultOpen: true,

        ':hover': {
            triggerAnalytics: true,

            'background': 'green'
        }
    }
})
```

This apparent contamination of concerns (mixing CSS properties with non-CSS properties) may seem confusing/unintuitive at first, but the rationale is that keeping all configurable aspects of a module in one place is a concern of greater importance than keeping cosmetic and layout CSS properties of a module in the same place. For more information see the [CSS at Scale: Cosmetic vs Layout Properties](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/CSS-at-Scale:-Cosmetic-vs-Layout-Properties) article.

## Generate JSON Config Using Node.js

If you're using Sass, you can still use JavaScript to handle your modules' configuration. One-Nexus provides a tool called [`generate-JSON-config`](https://github.com/One-Nexus/generate-JSON-config/wiki), which essentially generates JSON files for your modules at compile time which can then be imported by your modules' Sass files. This allows you to harness the power of [themes](https://github.com/One-Nexus/Synergy/wiki/Themes) whilst still being able to use Sass without compromising on Developer Experience.