This page will show you how to create a theme using Synergy. The example will use React for setting up [interaction interfaces](Module-Interactions) and module rendering ([view an example](#TODO) that doesn't use React). The example theme will be called `harmony` and will consist of the following modules:

* Accordion
* Button
* Colors
* Grid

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

The goal is to be able to configure any UI aspect of your app via `themes/harmony/theme.json`.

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

## Accordion

### Module Interface (accordion.jsx)

> [Learn More](#TODO) about module interfaces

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
### Module Structure (accordion.scss)

> [Learn More](#TODO) about structuring modules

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

> [Learn More](#TODO) about module interactions

```js
export default {
    toggle: event => {
        const panel = event.target.closest('[data-component="panel"]');

        panel.modifier('active', 'toggle');
    }
}
```

### Module Configuration (accordion.json)

> [Learn More](#TODO) about module configuration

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

```scss
```

```jsx
```

```json
```

## Colors

```scss
```

```json
```

## Grid

```scss
```

```json
```