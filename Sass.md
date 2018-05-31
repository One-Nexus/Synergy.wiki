* [Overview](#TODO)
* [Installation/Setup](#TODO)
* [Creating a Module](#TODO)
* [Main Mixins](#TODO)
* [Utility Mixins & Functions](#TODO)

## Overview

* Synergy works with both Ruby and Node Sass
* Synergy requires Sass 3.4+
* To import configuration as JSON, Synergy requires [node-sass-json-importer](https://github.com/Updater/node-sass-json-importer)

## Installation/Setup

To use Synergy in your Sass project, simply import the Sass library into your project:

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
            <th>Property</th>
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
            <td>Enable to create a modifier when using the <a href"Sass-Mixin---Option">Option mixin</a></td>
        </tr>
        <tr>
            <td><code>sass-config-parser</code></td>
            <td>null</td>
            <td>Name of optional custom Sass function to parse module configuration</td>
        </tr>
    </tbody>
</table>

#### [Main Mixins](Sass-Mixins)

* [Module](Sass-Mixin-–-Module)
* [Component](Sass-Mixin-–-Component)
* [Modifier](Sass-Mixin-–-Modifier)
* [Option](Sass-Mixin-–-Option)
* [Value](Sass-Mixin-–-Value)
* [Extend](Sass-Mixin-–-Extend)
* [Context](Sass-Mixin-–-Context)

#### [Utility Mixins & Functions](Sass-Utilities)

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