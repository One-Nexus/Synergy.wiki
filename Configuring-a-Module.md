* [Overview](#TODO)
* [Sass-Level Configuration](#sass-level-configuration)
* [JavaScript-Level Configuration](#javascript-level-configuration)
* [Shared Configuration (Single Source of Truth)](#shared-configuration)
* [Usage](#usage)

## Overview

One of the most powerful aspects of Synergy is the ability to configure modules. Synergy allows you to to isolate and abstract all configurable aspects of your UI from the source code and have them stored as configuration, allowing you to modify and update your UI without having to touch any code.

Configuration can be contained at a Sass/JavaScript level, with each module's `.scss` and `.js` files having their own configuration, or you can store a module's configuration in a JSON file, allowing it to be shared between the Sass and JavaScript ([which opens up the possibilities of themes](Creating-a-Theme)).

## Sass-Level Configuration

> Default values are defined in the module's `.scss` file

```scss
@mixin header($custom: ()) {
    $header: config((
        'bg-color': black,
        'top': 50px
    ), $custom);

    @include module('header') {
        display: block;
        background-color: this('bg-color');
        margin-top: this('top');
    }
}
```

> Custom values are passed when including the module

```scss
@include header((
    'bg-color': blue,
    'top': 30px
));
```

## JavaScript-Level Configuration

> Default values are defined in the module's `.js` file

```js
function header(custom) {
    const defaults = {
        sticky: true
        top: '50px'
    }

    Synergy('header', (header, options) => {
        console.log(options.sticky);
        console.log(options.top);
        ...
    }, defaults, custom);
}
```

> Custom values are passed when including the module

```js
header({
    sticky: false,
    top: '30px'
});
```

### Using React

> Instead of config we can use [React's defaultProps method](https://reactjs.org/docs/react-without-es6.html#declaring-default-props)

```jsx
const Header = props => (
    <Module name={props.name}>{props.children}</Module>
);

Header.defaultProps = {
    name: 'header',
    sticky: true
};
```

> Custom values are passed when including the module

```jsx
<Header sticky={false}>...</Header>
```

## Shared Configuration

Configuration will now have a single source of truth in a `.json` file; hence the below examples have had their ability to pass custom configuration when including them removed. There is nothing stopping you from combining the ability to have a default configuration file whilst also allowing custom options to be passed when calling the module, or from any other source.

> [Learn about creating themes](Creating-a-Theme) with Synergy

#### header.json

```json
{
    "header": {
        "name": "header",
        "bg-color": "black",
        "top": "50px",
        "sticky": true
    }
}
```
#### Sass (header.scss)

* Ensure you have [node-sass-json-importer](https://github.com/esr360/Synergy/wiki/Installation#node-sass) setup

```scss
@import 'header.json';

@mixin header() {
    $header: config($header);

    @include module(this('name')) {
        display: block;
        background-color: this('bg-color');
        margin-top: this('top');
    }
}
```

#### JavaScript (header.js)

```js
import config from './header.json';

function header() {
    Synergy(config.name, header => {
        console.log(config.sticky);
        console.log(config.top);
        ...
    });
}
```

#### React/JSX (header.jsx)

```jsx
import config from './header.json';

const Header = props => (
    <Module name={config.name} sticky={config.sticky}>{props.children}</Module>
);
```

## Usage

```js
[Module | Component | Modifier]: {
    [Component]: {...},
    [Modifier]: {...},
    [CSS Property]: "...",
    [Event Handler]: "...",
    [Custom Property]: *
}
```

* [Pass Custom CSS to Modules](#pass-custom-css-to-modules)
* [Pass Custom CSS to Components](#pass-custom-css-to-components)
* [Pass Custom CSS to Modifiers](#pass-custom-css-to-modifiers)
* [Configuration Keywords](#configuration-keywords)
* [Custom Property](#custom-property)

### Pass Custom CSS to Modules

CSS can be passed straight to modules, components and modifiers when including them, allowing you to keep your module's source code free from any trivial CSS styles. Module configuration properties are tested against a [list of known CSS properties](https://github.com/esr360/Synergy/blob/master/src/scss/utilities/_css-properties.scss), and if a match is found, the option is treated as a CSS property.

```json
{
    "buttons": {
        "letter-spacing": "-1px",
        "text-transform": "uppercase"
    }
}
```

###### CSS Output

```css
.button, [class*="button-"] {
    letter-spacing: -1px;
    text-transform: uppercase;
}
```

### Pass Custom CSS to Components

There are two ways to pass CSS to a component using configuration. The first way is by preprending the key of your property with the component glue (default is '_'):

```json
{
    "buttons": {
        "_wrapper": {
            "overflow": "hidden",
            "margin-bottom": "10px"
        }
    }
}
```

###### CSS Output

```css
.button_wrapper, [class*="button_wrapper-"] {
    overflow: hidden;
    margin-bottom: 10px;
}
```

The second way involves passing the same key (e.g. `_wrapper`) without the prepended glue:

```json
{
    "buttons": {
        "wrapper": {
            "overflow": "hidden",
            "margin-bottom": "10px"
        }
    }
}
```

The above styles will only be output if the source `buttons()` mixin includes the `wrapper` component:

```scss
@mixin buttons($custom: ()) {

    $buttons: config((
        // default config
    ), $custom);

    @include module {
        
        ...

        @include component('wrapper');

        // Or if you need to include default `wrapper` styles:
        @include component('wrapper') {
            display: block;
            ...
        }

    }

}
```

###### CSS Output

```css
.button, [class*="button-"] {
    ...
}
.button_wrapper, [class*="button_wrapper-"] {
    display: block;
    overflow: hidden;
    margin-bottom: 10px;
}
```

### Pass Custom CSS to Modifiers

Pass CSS to a modifier by prepending the key of they property with the modifier glue (default is '-'):

```json
{
    "buttons": {
        "-foo": {
            "text-transform": "uppercase"
        }
    }
}
```

###### CSS Output

```css
[class*='button-'][class*='-foo'] {
    text-transform: uppercase;
}
```

You can target modules and components to an infinite depth:

```json
{
    "buttons": {
        "_foo": {
            "content": "alpha",
            "-bar": {
                "content": "beta",
                "-baz": {
                    "content": "gamma",
                    "_fizz": {
                        "content": "delta"
                    }
                }
            }
        }
    }
}
```

###### CSS Output

```css
.button, [class*="button-"] {
    ...
}
.button_foo, [class*='button_foo-'] {
    content: 'alpha';
}
[class*='button_foo-'][class*='-bar'] {
    content: 'beta';
}
[class*='button_foo-'][class*='-bar'][class*='-baz'] {
    content: 'gamma';
}
[class*='button_foo-'][class*='-bar'][class*='-baz'] .buttons_foo_fizz,
[class*='button_foo-'][class*='-bar'][class*='-baz'] [class*='button_foo_fizz-'] {
    content: 'delta';
}
```

### Configuration Keywords

Certain keywords unlock special behaviour for configuration. 

* [Name](#name)
* [Hover](#hover)
* [Active](#active)

#### Name

By passing a value to the `name` property, you do not need to pass a parameter to the `module` mixin (the value set by `name` will be used instead) ([learn more](Sass-Mixin-–-Module#modules)).

```json
{
    "header": {
        "name": "header"
    }
}
```

```scss
@import 'header.json';

@mixin header($custom: ()) {
    $header: config($header, $custom);

    @include module {
        ...
    }
}
```

#### Hover

Apply CSS to the `hovered` state of a module/component by passing CSS keys and values to the `hover` option:

```json
{
    "buttons": {
        "hover": {
            "background": "blue"
        }
    }
}
```

###### CSS Output

```css
.button:hover, [class*="button-"]:hover {
    background: blue;
}
```

#### Active

Apply CSS to a module/component with an applied `active` modifier:

```html
<div class="button-active">Active Button</div>
```

```json
{
    "buttons": {
        "active": {
            "background": "blue"
        }
    }
}
```

###### CSS Output

```css
[class*="button-"][class*="-active"] {
    background: blue;
}
```
### Custom Property

Naturally you can add any key:value pair you like and use it however you want in your module.

```json
{
    "buttons": {
        "myProp": "hello"
    }
}
```

```scss
@import 'header.json';

@mixin header() {
    $header: config($header);

    @include module('header') {
        @if this('myProp') == 'hello' {
            // add styles
        }
    }
}
```

```js
import config from './header.json';

function header() {
    Synergy('header', header => {
        if (config.myProp === 'hello') {
            // do something
        }
    });
}
```