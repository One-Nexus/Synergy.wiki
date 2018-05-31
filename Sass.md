* [Overview](#overview)
* [Installation/Setup](#installationsetup)
* [Creating a Module](#creating-a-module)
* [Main Mixins](#main-mixins)
* [Utility Mixins & Functions](#utility-mixins--functions)

## Overview

* Synergy is used for creating modular, configurable and scalable Sass components
* Works with both Ruby and Node Sass
* Requires Sass 3.4+
* Follows the naming convention `module_component-modifier`
* To import configuration as JSON, Synergy requires [node-sass-json-importer](https://github.com/Updater/node-sass-json-importer)

## Installation/Setup

> Head over to the [installation](Installation) page for installation instructions

To use Synergy in your Sass project, simply import the Synergy Sass library into your project:

```scss
@import 'PATH/TO/synergy';
```

If you have installed Synergy via NPM this might look like:

```scss
@import '../../node_modules/Synergy/dist/synergy';
```

### Global Synergy Variables

Synergy makes use of default Sass variables which can be overwritten by re-defining them in your project.

<table>
    <thead>
        <tr>
            <th>Variable</th>
            <th>Default Value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>module-namespace</code></td>
            <td>null</td>
            <td>Prepend all selectors with a specified namespace</td>
        </tr>
        <tr>
            <td><code>modifier-glue</code></td>
            <td>'-'</td>
            <td>The glue to use when appending modifiers to a selector</td>
        </tr>
        <tr>
            <td><code>component-glue</code></td>
            <td>'_'</td>
            <td>The glue to use when appending components to a selector</td>
        </tr>
        <tr>
            <td><code>selector-type</code></td>
            <td>'flex'</td>
            <td>The <a href="https://github.com/esr360/Synergy/wiki/Sass-Mixin-%E2%80%93-Module#flex">default selector type</a> ('flex'|'chain'|'static')</td>
        </tr>
        <tr>
            <td><code>extend-options</code></td>
            <td>true</td>
            <td>Enable to create a modifier when using the <a href"https://github.com/esr360/Synergy/wiki/Sass-Mixin-%E2%80%93-Option">Option mixin</a></td>
        </tr>
        <tr>
            <td><code>sass-config-parser</code></td>
            <td>null</td>
            <td>Name of optional custom Sass function to parse module configuration</td>
        </tr>
    </tbody>
</table>

```scss
$module-namespace: 'synergy__'
$modifier-glue: '--';
$component-glue: '__';

// `header_wrapper-large` would now become `synergy__header__wrapper--large`

@import 'PATH/TO/Synergy';
```

## Creating a Module

With Synergy imported, it's now possible to create a module:

```scss
@include module('button') {
    display: inline-block;
    padding: 6px 10px;
    background: blue;
}
```

###### Output

```css
.button, [class*="button-"] {
    display: inline-block;
    padding: 6px 10px;
    background: blue;
}
```

### Make reusable and configurable

To make this module reusable and configurable, it needs to be supplied to a mixin:

```scss
@mixin button($options: ()) {
    @include module('button') {
        display: inline-block;
        padding: map-get($options, 'padding');
        background: map-get($options, 'background');
    }
}
```

###### Usage

```scss
@include button((
    'padding': 6px 10px;
    'background': blue;
));
```

### Adding Default Options

```scss
@mixin button($custom: ()) {
    $options: map-merge-deep((
        'padding': 6px 10px,
        'background': blue
    ), $custom);

    @include module('button') {
        display: inline-block;
        padding: map-get($options, 'padding');
        background: map-get($options, 'background');
    }
}
```

###### Usage

```scss
@include button();

// with custom options
@include button((
    'padding': 0.6em 1em;
    'background': #2E3882;
));
```

### Making Use of Synergy

To ensure all Synergy features are available to your module, you should make use of the [`config`](http://esr360.github.io/Synergy/docs/sass/#undefined-function-config) function for handling your module's default and custom configuration, and the [`this`](http://esr360.github.io/Synergy/docs/sass/#undefined-function-this) function for retrieving module values from the configuration.

```scss
@mixin button($custom: ()) {
    $button: config((
        'padding': 6px 10px,
        'background': blue
    ), $custom);

    @include module('button') {
        display: inline-block;
        padding: this('padding');
        background: this('background');
    }
}
```

To ensure that you don't get duplicate property entries when overwriting options, you can optionally pass the properties to the [`core` mixin](#TODO):

```scss
@mixin button($custom: ()) {
    $button: config((
        'padding': 6px 10px,
        'background': blue
    ), $custom);

    @include module('button') {
        display: inline-block,

        @include core((
            padding: this('padding'),
            background: this('background')
        ));
    }
}
```

If your configuration's property name corresponds to a matching CSS property, you can shorten it like so:

```scss
@mixin button($custom: ()) {
    $button: config((
        'padding': 6px 10px,
        'background': blue
    ), $custom);

    @include module('button') {
        display: inline-block,

        @include core(('padding', 'background'));
    }
}
```

### Isolating Configurable Styles

One of the benefits of Synergy is the ability to isolate configurable styles from your module's source code. The idea is that if a CSS property exists only for cosmetic effect, then it does not need to be hard coded in the module (we have already handled keeping hard-coded _values_ out of the module, but we also want to keep hard coded cosmetic properties out of the module as well).

```scss
@mixin button($custom: ()) {
    $button: config((
        'padding': 6px 10px,
        'background': blue
    ), $custom);

    @include module('button') {
        display: inline-block;
    }
}
```

The `module` mixin is smart enough to know which properties in the configuration are CSS properties, and will treat them as such - meaning you can keep your structural and layout CSS properties separate from your cosmetic CSS properties.

### Moving configuration to JSON

This is completely optional, but it allows your configuration to be shared between your module's Sass and JS. Using [node-sass-json-importer](https://github.com/Updater/node-sass-json-importer) you can simply do:

###### button/button.json

```json
{
    "button": {
        "name": "button",
        "padding": "6px 10px",
        "background": "blue"
    }
}
```

###### button/button.scss

```scss
@import 'button.json';

@mixin button($custom: ()) {
    $button: config($button, $custom);

    @include module {
        display: inline-block;
    }
}
```

### Adding Modifiers

```scss
@import 'button.json';

@mixin button($custom: ()) {
    $button: config($button, $custom);

    @include module {
        display: inline-block;

        @include modifier('round') {
            border-radius: 8px;
        }

        @include modifier('large') {
            font-size: 21px;
            padding: 10px 16px;
        }

        @include modifier('success') {
            background: green;
        }
    }
}
```

###### Output

```css
[class*="button-"][class*="-round"] {
    border-radius: 8px;
}

[class*="button-"][class*="-large"] {
    font-size: 21px;
    padding: 10px 16px;
}

[class*="button-"][class*="-success"] {
    background: green;
}
```

###### Usage

```html
<button class="button-large">Button</button>
<button class="button-round">Button</button>
<button class="button-success">Button</button>
<button class="button-large-round-success">Button</button>
```

Again, cosmetic modifier styles can also be applied via configuration so you need not hard code them in the module:

###### Method 1

```scss
@include accordion((
    modifier('round'): (
        border-radius: 8px
    ),
    ...
));
```

###### Method 2

```scss
@include accordion((
    -round: (
        border-radius: 8px
    ),
    ...
));
```

Naturally the properties can be included as part of the default configuration:

```json
{
    "button": {
        "name": "button",
        "padding": "6px 10px",
        "background": "blue",
        "-round": {
            "border-radius": "8px"
        },
        "-large": {
            "font-size": "21px",
            "padding": "10px 16px"
        },
        "-success": {
            "background": "green" 
        }
    }
}
```

This makes sense because the above modifiers are only used to apply cosmetic variants to the module; and if the same module is to be used within multiple themes (which is a [feature of Synergy](Creating-a-Theme)) then you have the flexibility of being able to not only have different _values_ for different themes, but also different _properties_.

### Creating a Component

```scss
@import 'button.json';

@mixin button($custom: ()) {
    $button: config($button, $custom);

    @include module {
        display: inline-block;

        @include component('icon') {
            display: inline-block;
            vertical-align: middle;
            height: 16px;
            width: 16px;
        }
    }
}
```

###### Output

```css
.button_icon, [class*="button_icon-"] {
    display: inline-block;
    vertical-align: middle;
    height: 16px;
    width: 16px;
}
```

###### Usage

```html
<button class="button">
    <div class="button_icon">...</div> Button
</button>
```

`height` and `width` are arguably cosmetic properties and could be added to the configuration:

###### Method 1

```scss
@include accordion((
    component('icon'): (
        height: 24px,
        width: 24px
    ),
    ...
));
```

###### Method 2

```scss
@include accordion((
    // Synergy is already aware that this property is for 
    // a component, so no need to prepend it with `_`
    icon: (
        height: 24px,
        width: 24px
    ),
    ...
));
```

Leaving us with:

```scss
@import 'button.json';

@mixin button($custom: ()) {
    $button: config($button, $custom);

    @include module {
        display: inline-block;

        @include component('icon') {
            display: inline-block;
            vertical-align: middle;
        }
    }
}
```

And again the properties can be added to the default configuration:

```json
{
    "button": {
        "name": "button",
        "padding": "6px 10px",
        "background": "blue",
        "icon": {
            "height": "24px",
            "width": "24px"
        }
    }
}
```

## Main Mixins

Synergy comes with the following mixins to help create and structure your modules in the most efficient way possible:

* [Module](Sass-Mixin-–-Module)
* [Component](Sass-Mixin-–-Component)
* [Modifier](Sass-Mixin-–-Modifier)
* [Option](Sass-Mixin-–-Option)
* [Value](Sass-Mixin-–-Value)
* [Extend](Sass-Mixin-–-Extend)
* [Context](Sass-Mixin-–-Context)

## Utility Mixins & Functions

Synergy comes with the following tools/utilities which are used internally by Synergy, but are also available in any projects which import Synergy:

* [Config](http://esr360.github.io/Synergy/docs/sass/#undefined-function-config)
* [CSS Properties](http://esr360.github.io/Synergy/docs/sass/#undefined-variable-css-properties)
* [Enabled](http://esr360.github.io/Synergy/docs/sass/#undefined-function-enabled)
* [Get Styles](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-get-styles)
* [Module Tree](http://esr360.github.io/Synergy/docs/sass/#undefined-function-module-tree)
* [Option](http://esr360.github.io/Synergy/docs/sass/#undefined-function-option)
* [Remove Components](http://esr360.github.io/Synergy/docs/sass/#undefined-function-remove-components)
* [Remove Modifiers](http://esr360.github.io/Synergy/docs/sass/#undefined-function-remove-modifiers)
* [Selector](http://esr360.github.io/Synergy/docs/sass/#undefined-function-selector)
* [Setting](http://esr360.github.io/Synergy/docs/sass/#undefined-function-setting)
* [This](http://esr360.github.io/Synergy/docs/sass/#undefined-function-this)
* [Value Enabled](http://esr360.github.io/Synergy/docs/sass/#undefined-function-value-enabled)