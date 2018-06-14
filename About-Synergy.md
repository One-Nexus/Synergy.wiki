_Synergy allows you to create, style and interact with modular and configurable UI components_

Synergy is a framework for creating modular and configurable user-interfaces with APIs for [Sass](Sass), [JavaScript](JavaScript) and [JSX](Using-With-React).

The Synergy library consists of:

##### Sass - [learn more](Sass)

> https://github.com/esr360/Synergy/blob/master/dist/_synergy.scss

```scss
@import '../PATH/TO/synergy';
```

##### JavaScript - [learn more](JavaScript)

> https://github.com/esr360/Synergy/blob/master/dist/synergy.web.js

```js
import { Synergy } from 'Synergy';
```

##### JSX - [learn more](Using-With-React)

> https://github.com/esr360/Synergy/blob/master/dist/synergy.js

```jsx
import { 
    Synergize, 
    Module, 
    Component, 
    Group, 
    Wrapper 
} from 'Synergy';
```

The primary goal of Synergy is to allow for the creation of sane and abstract web user-interfaces, isolated from all content and substance, which can be easily modified and manipulated with no risk of unexpected or unwanted changes. Synergy makes it easy to understand your entire project's UI from a bird's-eye view, giving you the freedom you need whilst constraining everything else.

This makes Synergy the perfect tool for creating [front-end styleguides](https://www.nngroup.com/articles/front-end-style-guides/).

As far as Synergy is concerned, there is no such thing as a backend. Synergy focuses on dry markup with clean and sane naming conventions which allow for equally clean and sane styles to be written using the Synergy Sass mixins, to create configurable modules. 

A module can be thought of as an abstract UI Element. A module should allow for all expected aspects to be configured without having to touch any source code. Synergy's JavaScript framework allows for simple and smooth interactions to easily be created for modules.

At its core, Synergy follows the core philosophy of separating _code_ by markup, presentation and functionality (HTML, CSS and JS), whilst simultaneously following the philosophy of separating _files_ by _concern_ (as opposed to technology).

This means that if using Synergy to its full potential, your project architecture will look something like:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|   |   |-- accordion.js
```

Instead of:

```
|-- assets
|   |-- js
|   |   |-- accordion.js
|   |-- sass
|   |   |-- _accordion.scss
```

So whilst a 'Module' should be thought of as its own thing, within each one lies some Sass for styles and JS for functionality (where applicable). Since Synergy's focus is very much the "look and feel", many modules will not require JavaScript. In the cases where a module _does_ require corresponding JavaScript, configuration can be shared between the Sass and JS in the form of a JSON file:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|   |   |-- accordion.jsx
|   |   |-- accordion.js
|   |   |-- accordion.json
```

Synergy's naming convention is based upon having Modules, Components, and Modifiers. As such, no CSS class names will be used in a module's Sass or JS - any element of interest will in theory either be a parent module or a component of a module, and can be accessed appropriately using one of the Synergy mixins.

An `accordion` module may have markup similar to the following:

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">Accordion Title</div>
        <div class="accordion_content">
            ...
        </div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">Accordion Title</div>
        <div class="accordion_content">
            ...
        </div>
    </div>
</div>
```

```scss
@import 'accordion.json';

@mixin accordion($custom: ()) {

    $accordion: config($accordion, $custom);

    @include module {
        @include component('panel') {
            @include modifier('active') {
                ...
            }
            ...
        }

        @include component('title') {
            ...
        }

        @include component('content') {
            ...
        }
    }

}
```

```js
function accordion(element) {

    const panels = element.component('panel');
    
    panels.forEach(panel => {
        const title = panel.component('title')[0];
        const content = panel.component('content')[0];

        title.addEventListener('click',() => {
            panel.modifier('active', 'toggle');
        }, false);
    });

}
```

By limiting ourselves to the concept of Modules, Components, and Modifiers, we can get the functionality we require, where we require it, when we require it; nothing more, nothing less. In an ideal world, the only thing JS would be doing when using Synergy is adding and removing modifiers to modules and components when certain interactions are made.