### Structure

```
|-- UI
|   |-- modules
|   |   |-- accordion
|   |   |   |-- accordion.js
|   |   |   |-- accordion.json
|   |   |   |-- accordion.jsx
|   |   |   |-- accordion.scss
|   |-- app.scss
|   |-- app.{js|jsx}
```

### Fundamental Styles (`accordion.scss`)

> [Learn more](https://github.com/esr360/Synergy/wiki/Sass#isolating-configurable-styles) about module styles

```scss
// Import the Synergy Sass library - that's all you need (for Sass)
@import '../../node_modules/Synergy/dist/synergy';

// Using `node-sass-json-importer` allows you to import JSON files
// into Sass - each top-level entry in the JSON file is available 
// in Sass by the `$key` variable, so in this example the config 
// would now be accessible by the `$accordion` variable
// - https://github.com/Updater/node-sass-json-importer
@import 'accordion.json';

// `$custom` is where custom configuration values will be passed to
@mixin accordion($custom: ()) {

    // The `config` function will merge default accordion config
    // (`$accordion`) with any custom config (`$custom`)
    $config: config($accordion, $custom);

    // Because the config has a `name` property, the module knows
    // to use that value as the module name
    @include module {
        @include component('panel') {
            // You can use regular CSS within modules and components
            &:not(:last-child) {
                // `this($value...)` is a shorthand for 
                // `map-get($config, $value...)`, so the below code 
                // fetches the value from the `$config` variable 
                // created by the above `config()` function
                margin-bottom: this('panel', 'vertical-rhythm');
            }

            @include modifier('active') {
                // Here, the `toggle` and `content` components are
                // being overwritten when the `panel` component has
                // the `active` modifier
                @include component('toggle') {
                    transform: rotate(90deg);
                }

                @include component('content') {
                    display: block;
                }
            }
        }

        // CSS is passed as a Sass map to the second property of the
        // `component` mixin, allowing the values to be accessed 
        // internally by Synergy before being compiled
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

### Accordion Interface - JSX (`accordion.jsx`)

> [Learn more](Module-Interactions#the-interaction-interface) about _module interfaces_

```jsx
import React from 'react';
import { Module, Component } from 'Synergy';

import config from './accordion.json';

// Synergy is perfect for creating presentation components using 
// Functional Stateless Components instead of React Classes, the 
// below is otherwise just standard ES6/JSX syntax
// - https://javascriptplayground.com/functional-stateless-components-react/
export default Accordion = ({ panels, ...props }) => (
    <Module name={config.name} {...props}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title" onClick={toggle}>
                    <Component name='toggle' /> {title}
                </Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);

function toggle(event) {
    // Components are rendered with a `data-component` attribute,
    // allowing for easy DOM manipulation
    const panel = event.target.closest('[data-component="panel"]');
    
    // The below assumes you have added the Synergy `modifier`
    // method to the `Element` Prototype
    panel.modifier('active', 'toggle');
}
```

> You could move the toggle interaction (and any other module interactions) into a [separate `accordion.js` file](Module-Interactions#import-existing-interaction-method)

### Accordion Interface - Plain JavaScript (`accordion.js`)

```js
import { Synergy } from 'Synergy';

import config from './accordion.json';

export default function accordion() {
    // `accordion` will reference the accordion DOM element
    Synergy(config.name, accordion => {
        // `panel` will reference each accordion panel DOM element
        accordion.component('panel', panel => {
            // `title` will reference the panel title DOM element
            panel.component('title', title => {
                title.addEventListener('click', toggle.bind(panel), false);
            });
        });
    });
}

function toggle() {
    // The below assumes you have added the Synergy `modifier`
    // method to the `Element` Prototype
    this.modifier('active', 'toggle');
}
```

### Accordion Configuration (`accordion.json`)

> [Learn more](https://github.com/esr360/Synergy/wiki/Configuring-a-Module) about module configuration

> This is where cosmetic (and hence configurable) styles are applied to the module and its components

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
            // `hover` is a special keyword which will apply CSS
            // values when the element is hovered
            "hover": {
                "background": "#2E3882",
                "color": "white",
                // `component()` is a way of targeting components
                "component(toggle)": {
                    "color": "white"
                }
            },
            // `active` is a special keyword which will apply CSS
            // values when the element has the `active` modifier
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
        // Synergy knows that `content` is in reference to an
        // existing component because the `component('content')`
        // mixin is called in `accordion.scss`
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

### Loading Styles (`app.scss`)

```scss
@import '/modules/accordion/accordion';

@include accordion();
```

###### With Custom Options

```scss
@import '/modules/accordion/accordion';

// Existing values can be overwritten and new values can be added
@include accordion((
    'panel': (
        'vertical-rhythm': 2em
    ),
    'title': (
        'background': #06d2ff,
        'color': white
    )
));
```

### Render Using React (`app.jsx`)

```html
<div id="demo"></div>
```

```js
import React from 'react';
import ReactDOM from 'react-dom';

import Accordion from './modules/accordion/accordion.jsx';

ReactDOM.render(
    <Accordion panels={[
        {title: 'foo', content: 'bar'},
        {title: 'fizz', content: 'buzz'},
    ]} />, 

    document.getElementById('demo')
);
```

### Or Initialise Using Plain HTML/JavaScript (`app.js`)

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">
            <div class="accordion_toggle"></div> foo
        </div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">
            <div class="accordion_toggle"></div> fizz
        </div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

```js
import accordion from './modules/accordion/accordion.js';

// Call the `accordion` function after the DOM has loaded
accordion();
```