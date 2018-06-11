This page will show you how to create a theme using Synergy. The example will use React for setting up [interaction interfaces](Module-Interactions) and module rendering. The example theme will be called `harmony` and will consist of the following modules:

* Accordion
* Button
* Colors
* Grid

> This example is for demonstration purposes only. For brevity, some parts of code will be left out. For more examples (and more complete examples), checkout the [Synergy theme examples](#TODO).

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
    // Exposing `theme` to the window before
    // rendering our app ensures we can safely
    // access the values from within our modules
    window.theme = theme;

    return (
        <div>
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

> The formation of `app.scss` has deliberately been structured to resemble the corresponding `app.jsx` file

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

```scss
@import 'accordion.json';

@mixin accordion($custom: ()) {
    // Merge default and custom config
    $accordion: config($accordion, $custom);

    @include module {}
}
```

```js
// Module Interactions
export default {
    toggle: event => {
        const panel = event.target.component('panel').closest();

        panel.modifier('active', 'toggle');
    }
}
```

```jsx
import React from 'react';
import { Synergize, Module, Component } from 'Synergy';

import defaults from './accordion.json';
import interactions from './accordion.js';

// Merge default and custom config
const config = Object.assign(defaults, window.theme.accordion);

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title" onClick={interactions.toggle}>
                    {title}
                </Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);

export default Accordion;
```

```json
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