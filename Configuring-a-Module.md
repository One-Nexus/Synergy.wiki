```js
{ Module | Component | Modifier }: {
    { Component }    : {...},
    { Modifier }     : {...},
    { CSS Property } : "...",
    { Event Handler }: "..."
}
```

Synergy allows you to configure your modules with customizable options. Configuration can be contained at a Sass/JavaScript level, with each module's `.scss` and `.js` files having their own configuration, or you can store a module's configuration in a JSON file, and have it be shared between the Sass and JavaScript.

### Separate Configuration

#### Sass (_header.scss)

```scss
@mixin header($custom: ()) {

    $header: config((
        'bg-color' : black,
        'top'      : 50px
    ), $custom);

    @include module('header') {
        display: block;
        background-color: this('bg-color');
        margin-top: this('top');
    }

}
```

```scss
@include header((
    'bg-color' : blue,
    'top'      : 30px
));
```

###### CSS Output

```css
.header, [class*='header-'] {
    display: block;
    background-color: blue;
    margin-top: 30px;
}
```

#### JavaScript (header.js)

```js
function header(custom) {

    const defaults = {
        sticky: true
        top: '50px'
    }

    app.Synergy('header', (header, options) => {
        ...
    }, defaults, custom);

}
```

**Tip:** Configuration can be infinitely nested, like so:

```scss
@mixin global($custom: ()) {

    $global: config((
        
        // Options
        'typography': (
            'sizes': (
                'size-1'      : 1em,
                'size-2'      : 1.2em,
                'size-3'      : 1.6em
            ),
            'colors': (
                'primary'     : red,
                'secondary'   : blue,
                'validation'  : (
                    'valid'   : #19d36d,
                    'invalid' : #d32828
                )
            )
        )
        
    ), $custom) !global;
    
    ...
        
}
```

### Shared Configuration

#### header.json

```json
{
    "header": {
        "bg-color": "black",
        "top": "50px",
        "sticky": true
    }
}
```
#### Sass (_header.scss)

> Ensure you have [node-sass-json-importer](https://github.com/esr360/Synergy/wiki/Installation#node-sass) setup

```scss
@import 'header.json';

@mixin header($custom: ()) {

    $header: config($header, $custom);

    @include module('header') {
        display: block;
        background-color: this('bg-color');
        margin-top: this('top');
    }

}
```
#### JavaScript (header.js)

```js
import defaults from './header.json';

function header(custom) {

    app.Synergy('header', (header, options) => {
        ...
    }, defaults, custom);

}
```

### Configuration Types

For all intents and purposes, there are 2 types of options; bools and non-bools. A bool option is one whose value determines whether or not some styles should be applied. A non-bool option is one whose value is used as a value for a CSS property. In the below example there is one of each.

```scss
@mixin header($custom: ()) {

    $header: config((
        'dark' : false,
        'top'  : 50px
    ), $custom);

    @include module('header') {
        
        margin-top: this('top');
        
        @include option('dark') {
            background-color: black;
        }
        
    }
        
}
```

###### CSS Output

```css
.header, [class*='header-'] {
    margin-top: 50px;
}
[class*='header-'][class*='-dark'] {
    background-color: black;
}
```

#### Bool Options

To conditionally apply styles when a certain option's value is `true`, checkout the [`option` mixin](Sass-Mixin-–-Option).

#### Non-Bool Options

To conditionally apply styles when a certain option's value is set to a specified value, checkout the [`value` mixin](Sass-Mixin-–-Value).

#### Pass Custom CSS to Modules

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

##### Pass CSS to a Component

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

##### Pass CSS to a Modifier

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

### Keyword Options

Certain keywords unlock special behaviour for configuration. 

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