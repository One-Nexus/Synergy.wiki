This page will show you how to create a theme using Synergy. The example will use React for setting up [interaction interfaces](Module-Interactions) and module rendering. The example theme will be called `harmony` and will consist of the following modules:

* Button
* Accordion
* Grid
* Colors
* Typography

> This example is for demonstration purposes only. For brevity, some parts of code will be left out.

## File Structure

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
|   |   |-- colors.js
|   |   |-- colors.json
|   |   |-- colors.scss
|   |-- grid
|   |   |-- grid.js
|   |   |-- grid.json
|   |   |-- grid.scss
|   |-- typography
|   |   |-- typography.js
|   |   |-- typography.json
|   |   |-- typography.scss
|-- themes
|   |-- harmony
|   |   |-- theme.js
|   |   |-- theme.json
|   |   |-- theme.scss
|-- app.scss
|-- app.jsx
```

The goal is to be able to configure any UI aspect of your app via `themes/harmony/theme.json`.

## Setup The App

### app.scss

```scss
@import 'PATH/TO/synergy';

// Utilities
@import 'modules/colors/colors';
@import 'modules/grid/grid';
@import 'modules/typography/typography';

// Elements
@import 'modules/accordion/accordion';
@import 'modules/button/button';

// Themes
@import 'themes/harmony/theme';
```

### app.jsx

```jsx
import React from 'react';
import ReactDOM from 'react-dom';

// Utilities
import colors from './modules/colors/colors';
import grid from './modules/grid/grid';
import typography from './modules/typography/typography';

// Elements
import accordion from './modules/accordion/accordion.js';
import button from './modules/accordion/button.js';

// Themes
import harmony from './themes/harmony/harmony';

// React Components
import Accordion from './modules/accordion/accordion.jsx';
import Button from './modules/accordion/button.jsx';

// App to Render
const App = ({ theme }) => {
    // Call the theme to expose configuration
    theme({ colors, grid, typography, accordion, button });

    return (
        <div>
            <Accordion panels={...} />
            <Button>My Synergy Button</Button>
            <Button round success>My Custom Button</Button>
        </div>
    )
};

// Render App
ReactDOM.render(<App theme={harmony} />, document.getElementById('root'));
```

### theme.scss

```scss
// Config
@import 'theme.json';

// Utilities
@include colors();
@include grid();
@include typography();

// Elements
@include accordion();
@include button();
```

### theme.js

```js
// Config
import defaults from './theme.json';

export default function(custom) {
    const options = Object.assign(defaults.theme, custom);

    custom.colors(options.colors);
}
```

## Accordion

## Button

## Colors

## Grid

## Typography