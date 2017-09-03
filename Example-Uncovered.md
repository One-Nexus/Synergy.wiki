This page will breakdown the module example from the Overview section.

```
|-- modules
|   |-- header
|   |   |-- _header.scss
|   |   |-- header.js
|   |   |-- header.json
|-- app.scss
|-- app.js
```

#### header.json

Synergy abstracts a new layer on-top of your UI module's styles and scripts to isolate all configurable aspects in the form of a JSON file:

```json
{
    "header": {
        "name": "header",
        "background": "#04E2C1",
        "height": "100px",
        "text-color": "#EFFCFA",
        "link-color": "#FFFFFF",
        "logo": {
            "image-path": "../../images/header.png",
            "height": "50px",
            "width": "200px",
            "padding": "20px 0"
        },
        "dark": {
            "enabled": false,
            "background": "#353535",
            "text-color": "#F7F7F7",
            "link-color": "#04E2C1"
        },
        "sticky": {
            "enabled": false,
            "offset": 0
        }
    }
}
```

Any items in the above configuration which correspond to a valid CSS property name will automatically be injected into the final CSS output, even if the values are not referenced in the below `_header.scss` file.

#### _header.scss

Using the Synergy Sass mixins, the foundation for the module's CSS can be written, hard-coding only the core styles for the module - with a goal of being to be able to change anything about the header without ever touching this file again (touching only the above `header.json` file):

```scss
// This path is relative to `app.scss`
@import './modules/header/header.json';
// importing the above file now exposes the $header variable
// which is where the default header config is stored

// $custom will be where any custom configuration
// is passed when the mixin is included
@mixin header($custom: ()) {

    // update the $header variable to store merged default and 
    // custom configuration using the custom `config()` function
    $header: config($header, $custom);

    @include module {

        // Any top level config key's which are valid CSS properties
        // (e.g. 'height' and 'background') will be injected here

        // because 'text-color' isn't a valid CSS property, it won't be
        // injected here - it needs to be mapped to a valid CSS property
        color: this('text-color');
        // `this()` is a custom function to fetch
        // configuration from the $header variable

        a {
            color: this('link-color');
        }

        @include component('logo') {
            // CSS properties found within the 'logo' configuration
            // item will automatically be injected here because it
            // matches the name of this component
            background-image: url(this('logo', 'image-path'));
            background-size: cover;
            display: inline-block;
            vertical-align: middle;
        }

        // There is no desire or requirement to make these properties
        // and values configurable, so they are hard coded
        @include modifier('fixed') {
            position: fixed;
            width: 100%;
            top: 0;
        }

        @include option('dark') {
            // CSS properties found within the 'dark' configuration
            // item will automatically be injected here because it
            // matches the name of this option

            // because 'text-color' isn't a valid CSS property, it won't be
            // automatically injected here - it needs to be mapped to a valid 
            // CSS property - i.e. 'color'
            color: this('dark', 'text-color');

            a {
                color: this('dark', 'link-color');
            }
        }

    }

}
```

##### CSS Output

Including the above `header()` mixin produces the following CSS:

```css
.header,
[class*='header-'] {
    color: #EFFCFA;
    background: #04E2C1;
    height: 100px;
}
.header a,
[class*='header-'] a {
    color: #FFFFFF;
}
.header_logo,
[class*='header_logo-'] {
    background-image: url('../../images/header.png');
    background-size: cover;
    display: inline-block;
    vertical-align: middle;
    height: 50px;
    width: 200px;
    padding: 20px 0;
}
[class*='header-'][class*='-fixed'] {
    position: fixed;
    width: 100%;
    top: 0;
}
[class*='header-'][class*='-dark'] {
    background: #353535;
    color: #F7F7F7;
}
[class*='header-'][class*='-dark'] a {
    color: #04E2C1;
}
```

#### header.js

Modules, components and modifiers can easily be manipulated using the Synergy function and methods:

```js
import { Synergy } from '../../app';
// 'config' is the default configuration
import config from './header.json';

// 'custom' is where custom configuration will be passed
export function header(custom) {

    // 'header' finds all header modules
    Synergy('header', (header, options) => {

        // `header` is a single header module reference
        // `options` is an object containing merged 'config' and 'custom'

        const stickyOffset = options.sticky.offset || header.offsetTop;
        // `header.component('logo')` returns all logo components found 
        // within the current 'header'
        const logo = header.component('logo')[0];

        // `header.modifier('sticky')` returns a boolean value
        if (options.sticky.enabled || header.modifier('sticky')) {
            window.addEventListener('load', stickyHeaderHandler);
            window.addEventListener('scroll', stickyHeaderHandler);
        }

        function stickyHeaderHandler() {
            const operator = (window.scrollY > stickyOffset) ? 'set' : 'unset';

            // you can 'set' or 'unset' a modifier using the `modifier()` method
            header.modifier('fixed', operator);
            logo.modifier('small', operator);
        }

    }, config, custom);

}
```

#### app.scss

```scss
@import '../node_modules/Synergy/dist/synergy';

@import './modules/header/header';

@include header();

// Custom values can be passed to the header
// mixin when including it 
@include header ((
    'background': #04E2C1,
    'logo': (
        'height': 30px,
        'width': 170px
    ),
    'dark': (
        'enabled': true
    )
));
```

#### app.js

```js
import { Synergy } from 'Synergy';
export { Synergy };

import { header } from './modules/header/header';

header();

// Custom values can be passed to the header
// function when calling it
header ({
    background: '#04E2C1',
    logo: {
        height: '30px',
        width: '170px'
    },
    dark: {
        enabled: true
    }
});
```

#### HTML Usage

Given the above, we would now be able to use any of the following markup examples:

```html
<header class="header">
    <div class="header_logo"></div>
</header>
```

```html
<!-- This is the equivilent of setting `dark.enabled` in `header.json` to `true` -->
<header class="header-dark">
    <div class="header_logo"></div>
</header>
```

```html
<!-- This is the equivilent of setting `sticky.enabled` in `header.json` to `true` -->
<header class="header-sticky">
    <div class="header_logo"></div>
</header>
```

```html
<!-- This is the equivilent of setting both `dark.enabled` and `sticky.enabled` in `header.json` to `true` -->
<header class="header-dark-sticky">
    <div class="header_logo"></div>
</header>
```