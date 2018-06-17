This page will show you how to create a theme using Synergy. The example will use React for setting up [interaction interfaces](Module-Interactions#the-interaction-interface) and module rendering ([view an example](https://gist.github.com/esr360/124bdbf91bba37ba729d4a22a3c9fd89) that doesn't use React). The example theme will be called `harmony` and will consist of the following modules:

* [Accordion](#accordion)
* [Button](#button)
* [Colors](#colors)
* [Grid](#grid)

> [View a more commented/detailed version](Example-Uncovered) of this example

## File Structure

Synergy is flexible enough for you to use whatever structure you like, but for this example we will assume the following:

```
|-- modules
|   |-- accordion
|   |   |-- accordion.js
|   |   |-- accordion.json
|   |   |-- accordion.jsx
|   |   |-- accordion.scss
|   |-- button
|   |   |-- button.json
|   |   |-- button.jsx
|   |   |-- button.scss
|   |-- colors
|   |   |-- colors.json
|   |   |-- colors.scss
|   |-- grid
|   |   |-- grid.json
|   |   |-- grid.scss
|-- themes
|   |-- harmony
|   |   |-- theme.json
|-- app.scss
|-- app.jsx
```

The goal is to be able to configure any UI aspect of your app via `themes/harmony/theme.json` ([jump to final example of `harmony.json`](#harmony)) by passing custom configuration values to your modules:

```js
{
    "theme": {
        "accordion": {
            ...
        },
        "button": {
            ...
        },
        "colors": {
            ...
        },
        "grid": {
            ...
        }
    }
}
```

## Setup The App

### app.jsx

```jsx
import React from 'react';
import ReactDOM from 'react-dom';

// Modules
import Accordion from './modules/accordion/accordion.jsx';
import Button from './modules/accordion/button.jsx';

// Themes
import harmony from './themes/harmony/theme.json';

// App to Render
const App = ({ theme }) => {
    // Expose the values of `theme` to our modules
    window.theme = theme;

    return (
        <div className='app'>
            <Accordion panels={...} />
            <Button>My Synergy Button</Button>
            <Button round success>My Custom Button</Button>
        </div>
    )
};

// Render App
ReactDOM.render(<App theme={ harmony } />, document.getElementById('root'));
```

### app.scss

> The formation of `app.scss` has deliberately been structured to resemble the above corresponding `app.jsx` file

```scss
@import 'PATH/TO/synergy';

// Modules - Utilities
@import 'modules/colors/colors';
@import 'modules/grid/grid';
@import 'modules/typography/typography';

// Modules - Elements
@import 'modules/accordion/accordion';
@import 'modules/button/button';

// Themes
@import 'themes/harmony/theme.json';

// App to render
@mixin app($theme) {
    // Expose the values of `$theme` to our modules
    $theme: $theme !global;

    // Utilities
    @include colors();
    @include grid();

    // Elements
    @include accordion();
    @include button();
}

// Render App
@include app($harmony);
```

## Colors

### colors.scss

```scss
@import 'colors.json';

@mixin colors() {
    // merge default and custom config
    $colors: config($colors, map-get($theme, 'colors')) !global;
}

// Function to get desired color palette
@function palette($palette) {
    @return map-get($colors, $palette);
}

// Function to get desired color from specific palette
@function color($palette, $color) {
    @return map-get(palette($palette), $color);
}
```

### colors.json

```json
{
    "colors": {
        "brand": {
            "brand-1": "#2E3882",
            "brand-2": "#06D2FF",
            "brand-3": "#04CEC0"
        }
    }
}
```

## Accordion

### Module Interface (accordion.jsx)

> [Learn More](Module-Interactions#the-interaction-interface) about module interfaces

```jsx
import React from 'react';
import { Module, Component } from 'Synergy';

import defaults from './accordion.json';
import interactions from './accordion.js';

export default Accordion = ({ panels, ...props }) => {
    // merge default and custom config
    const config = Object.assign(defaults.accordion, window.theme.accordion);

    return (
        <Module name={config.name} {...props}>
            {panels.map(({title, content}, index) => (
                <Component name="panel" key={index}>
                    <Component name="title" onClick={interactions.toggle}>
                        <Component name='toggle' /> {title}
                    </Component>
                    <Component name="content">{content}</Component>
                </Component>
            ))}
        </Module>
    )
};
```
### Fundamental Styles (accordion.scss)

> [Learn More](Sass#isolating-configurable-styles) about fundamental styles

```scss
@import 'accordion.json';

@mixin accordion() {
    // merge default and custom config
    $config: config($accordion, map-get($theme, 'accordion'));

    @include module {
        @include component('panel') {
            &:not(:last-child) {
                margin-bottom: this('panel', 'vertical-rhythm');
            }

            @include modifier('active') {
                @include component('toggle') {
                    transform: rotate(90deg);
                }

                @include component('content') {
                    display: block;
                }
            }
        }

        @include component('title', (
            'display': block,
            'cursor': pointer
        ));

        @include component('toggle', (
            'float': right
        ));

        @include component('content', (
            'display': none
        ));
    }
}
```

### Module Interactions (accordion.js)

> [Learn More](Module-Interactions) about module interactions

```js
export default {
    toggle: event => {
        const panel = event.target.closest('[data-component="panel"]');

        panel.modifier('active', 'toggle');
    }
}
```

### Module Configuration (accordion.json)

> [Learn More](Configuring-a-Module) about module configuration

```json
{
    "accordion": {
        "name": "accordion",
        "panel": {
            "vertical-rhythm": 0
        },
        "title": {
            "background": "transparent",
            "color": "#444444",
            "border": "1px solid rgba(black, 0.15)",
            "border-radius": 0,
            "padding": "1em",
            "transition": "0.4s",
            "hover": {
                "background": "#2E3882",
                "color": "white",
                "component(toggle)": {
                    "color": "white"
                }
            },
            "active": {
                "background": "#2E3882",
                "color": "white",
                "border-color": "transparent",
                "border-radius": 0,
                "component(toggle)": {
                    "color": "white"
                }
            }
        },
        "content": {
            "background": "white",
            "color": "#444444",
            "border": "1px solid rgba(black, 0.15)",
            "border-radius": 0,
            "padding": "1.5em"
        },
        "toggle": {
            "color": "rgba(black, 0.4)",
            "transition": "0.4s"
        }
    }
}
```

## Button

### Module Interface (button.jsx)

> [Learn More](Module-Interactions#the-interaction-interface) about module interfaces

```jsx
import React from 'react';
import { Module, Component } from 'Synergy';

import defaults from './button.json';

export default Button = props => {
    // merge default and custom config
    const config = Object.assign(defaults.button, window.theme.button);

    return (
        <Module name={config.name} {...props}>{props.children}</Module>
    )
};
```

### Fundamental Styles (button.scss)

> [Learn More](Sass#isolating-configurable-styles) about fundamental styles

```scss
@import 'button.json';

@mixin button() {
    // merge default and custom config
    $config: config($button, map-get($theme, 'button'));

    @include module {
        // Core Styles
        display: inline-block;
        vertical-align: middle;

        // Colors
        @each $key, $color in this('colors') {
            @include modifier($key) {
                background: $color;

                &:hover {
                    background: darken($color, 10%);
                }
            }
        }

        // Sizes
        @each $key, $size in this('sizes') {
            @include modifier($key) {
                font-size: $size;
            }
        }
    }
}
```

### Module Configuration (button.json)

> [Learn More](Configuring-a-Module) about module configuration

```json
{
    "button": {
        "name": "button",
        "background": "#444444",
        "color": "white",
        "padding": "0.65em 1em",
        "colors": "palette(brand)",
        "sizes": {
            "small": "10px",
            "medium": "14px",
            "large": "18px" 
        }
    }
}
```

Notice how we can use the earlier defined `palette()` function from the `colors` module as a value for our configuration. The above would be the same as:

```json
{
    "button": {
        "name": "button",
        "background": "#444444",
        "color": "white",
        "padding": "0.65em 1em",
        "colors": {
            "brand-1": "#2E3882",
            "brand-2": "#06D2FF",
            "brand-3": "#04CEC0"
        },
        "sizes": {
            "small": "10px",
            "medium": "14px",
            "large": "18px" 
        }
    }
}
```

Except that doing it the first way is not only DRYer, but it also means that updates to the `colors` module in `theme.json` will also be reflected in the buttons automatically.

## Grid

### grid.scss

```scss
@import 'grid.json';

@mixin grid() {
    // merge default and custom config
    $grid: config($grid, map-get($theme, 'grid')) !global;
}

@function breakpoint($breakpoint) {
    @return map-get-deep($grid, 'breakpoints', $breakpoint);
}
```

### grid.json

```json
{
    "grid": {
        "name": "grid",
        "breakpoints": {
            "break-0" : "0px",
            "break-1" : "460px",
            "break-2" : "720px",
            "break-3" : "940px",
            "break-4" : "1200px",
            "break-5" : "1400px"            
        }
    }
}
```

### Access Grid Values in JavaScript

Should you decide to expose the `grid` configuration to your modules' JavaScript/JSX, you can update [`app.jsx`](#appjsx) like so:

* import `modules/grid/grid.json` into `app.jsx`
* merge the values with `theme.json` (which is also imported in `app.jsx`)
* pass merged values to `<App />` through the `theme` prop

Now inside your module's `jsx` file, the grid configuration values can be accessed through `window.theme.grid`:

```jsx
function breakpoint(media, value) {
    return window.matchMedia(`(${media}: ${window.theme.grid.breakpoints[value]})`).matches;
}

const MyModule = () => {
    if (breakpoint('min-width', 'break-3')) {
        return (
            <Module name='myModule'>...</Module>
        )
    } else {
        return (
            <Module name='myModule'>...</Module>
        )
    }
};
```

> The same could be done for the [`colors`](#colors) module if you needed to access the values in your JavaScript (though with the right setup you are unlikely to need your UI's color values in your JavaScript)

## Harmony

> [Learn more](Configuring-a-Module) about configuring modules

Now it's time for us to customize our modules for our `harmony` theme. We can change anything we've already defined, add new CSS to modifiers and components, and even create new modifiers - all without touching any source code.

```js
{
    "theme": {
        "colors": {
            "brand-1": "orange",
            "brand-4": "#F72E8C"
        },
        "grid": {
            "breakpoints": {
                "break-3": "960px",
                "break-6": "1600px"
            }
        }
        "accordion": {
            "title": {
                "active": {
                    "background": "color(brand-4)"
                }
            }
        },
        "button": {
            "modifier(round)": {
                "border-radius": "6px"
            }
        }
    }
}
```

New modifiers added via configuration are now available as props to your modules:

> Because the button module creates a modifier for each color, the new `brand-4` color is hence available as a modifier for buttons

```jsx
<Button round brand-4>I'm a button!</Button>
```

###### Output

```html
<button class="button-round-brand-4">I'm a button!</button>
```