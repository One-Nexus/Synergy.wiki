Synergy used to be a library for [writing sane and modular Sass](https://github.com/esr360/Synergy/tree/1.0.0). Today, Synergy offers tools for creating modular and configurable UI components in [Sass](https://github.com/esr360/Synergy/wiki/Sass), [JavaScript](https://github.com/esr360/Synergy/wiki/JavaScript) and [React](https://github.com/esr360/Synergy/wiki/Using-With-React). Synergy's core philosophy is to be as DRY and extensible as possible to allow for easy maintenance and scaling.

## So Why Use Synergy?

Synergy is a unique collection of tools and can be used to solve many different problems in many different ways. Some of the main offerings of Synergy are:

* [Create configurable modules](#create-configurable-modules)
* [Create themes](#create-themes)
* [Smarter selectors & dryer markup](#smarter-selectors--dryer-markup)
* [Render modules using JSX/React](#render-modules-using-jsxreact)

### Create Configurable Modules

> [View example](https://github.com/esr360/Synergy/tree/release/3.10.0#example)

Synergy can be used to create modules using [Sass](https://github.com/esr360/Synergy/wiki/Sass#creating-a-module), [JavaScript](https://github.com/esr360/Synergy/wiki/JavaScript#creating-a-module) and [React](https://github.com/esr360/Synergy/wiki/Using-With-React#creating-a-module) that all have a [single source of configuration](https://github.com/esr360/Synergy/wiki/Configuring-a-Module#shared-configuration) in the form of a JSON file. Modules can be configured to add [modifiers](https://github.com/esr360/Synergy/wiki/What-Is-a-Modifier) and apply any other cosmetic styles to [modules](https://github.com/esr360/Synergy/wiki/What-Is-a-Module) and [components](https://github.com/esr360/Synergy/wiki/What-Is-a-Component). Configuration can be used to contain any value or property you like where you can then make use of it within your module's `.scss`, `.js` and `.jsx` files.

###### Example of shared configuration

Given a folder structure similar to the following:

```
|-- modules
|   |-- grid
|   |   |-- grid.js
|   |   |-- grid.json
|   |   |-- grid.scss
```

Inside `grid.json`:

```json
{
    "grid": {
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

Inside `grid.scss`:

```sass
@import 'grid.json'; // config is now accessible under the `$grid` variable

$breakpoint_tablet: map-get-deep($grid, 'breakpoints', 'break-3');

@media (min-width: $breakpoint_tablet) {
    // do something when screen width is at least 940px
}
```

Inside `grid.js`:

```js
import config from './grid.json';

const breakpoint_tablet = config.grid.breakpoints['break-3'];

if (window.matchMedia(`(min-width: ${breakpoint_tablet})`).matches) {
    // do something when screen width is at least 940px
}
```

### Create Themes

> [View example](https://github.com/esr360/Synergy/wiki/Creating-a-Theme)

Synergy can be used to create themes allowing you to customise your modules' properties and values without touching the source code. Each theme can exist merely as a single, separate JSON file, containing your customized properties/values. Depending on how you structure your modules, you could make the same webpage look unrecognisable by tweaking a few values in a JSON file, with no risk of breaking anything.

### Smarter Selectors & Dryer Markup

Using BEM ([example source](http://eu.battle.net/heroes/en/)):

```
panels-list__item panels-list__item--blog panels-list__item--featured panels-list__item--no-summary panels-list__item--image
```

Using Synergy:

```
panelsList_item-blog-featured-noSummary-image
```

Using Synergy with original BEM syntax:

```
panels-list__item--blog--featured--no-summary--image
```

Synergy takes advantage of CSS attribute wildcard selectors. By looking for classes which contain certain strings as opposed to looking for specific classes, your markup can be much more flexible, allowing you to chain modifiers and components, removing the need for any repetition (i.e. no more 'button button--large button--round').

### Render Modules Using JSX/React

> [Learn more](Using-With-React) about using Synergy with JSX/React

```jsx
import React from 'react';
import { Module, Component } from 'Synergy';

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title">{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);

const App = () => (
    <Accordion modifiers={['foo', 'bar']} panels={[
        {title: 'foo', content: 'bar'},
        {title: 'fizz', content: 'buzz'},
    ]} />, 
);

export default App;
```

##### Render output:

```html
<div class="accordion-foo-bar">
    <div class="accordion_panel">
        <div class="accordion_title">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```