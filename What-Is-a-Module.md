* [Overview](#overview)
* [HTML](#html)
* [Sass](#sass)
* [JavaScript](#javascript)
* [React/JSX](#reactjsx)
* [Nested Modules](#nested-modules)

## Overview

A module is a UI element that represents any isolatable part of an app/page layout. Modules can be comprised of any combination of `.scss`, `.js`, `.json` and `.jsx` (or any other template engine such as handlebars `.hbs`) files. Each module should have a unique name/identifier. They can have modifier variants ([modifiers](What-Is-a-Modifier)) as well as [child components](What-Is-a-Component) which can also have modifiers.

* [Create a Sass Module](https://github.com/esr360/Synergy/wiki/Sass)
* [Create a JavaScript Module](https://github.com/esr360/Synergy/wiki/JavaScript)
* [Create a React Module](https://github.com/esr360/Synergy/wiki/Using-With-React)

A module will typically resemble the following structure:

```
|-- modules
|   |-- modals
|   |   |-- modals.js
|   |   |-- modals.jsx
|   |   |-- modals.json
|   |   |-- modals.scss
|   |   |-- README.md
```

> _Source_: [One-Nexus/Modals](https://github.com/esr360/One-Nexus/tree/master/src/ui/modules/elements/modal)

### HTML

```html
<div class="modal">
    ...
</div>
```

### Sass

> [Learn more](Sass-Mixin-–-Module)

```scss
@include module('modal') {
    ...
}
```

### JavaScript

> [Learn more](JavaScript)

```js
Synergy('modal', modal => {
    ...
});
```

### React/JSX

> [Learn more](Using-With-React)

```jsx
<Module name='modal'>
    ...
</Module>
```

## Nested Modules

Modules can be nested within one another:

###### Button module nested within a Modal module

```html
<div class="modal">
    <button class="button-round-danger">Close</button>
    ...
</div>
```

```scss
@include module('modal') {
    @include module('button') {
        // do something to all buttons within modals
    }
}
```

However, if you wish to be more explicit, you could instead treat any nested modules as [Components](What-Is-a-Component) of the parent module:

```html
<div class="modal">
    <button class="modal_action-close">Close</button>
    ...
</div>
```

Using the the [`_module` mixin](Sass-Mixin-–-Extend#_module-alias) (`extend` mixin alias), you can extend your desired `button` styles into your modal's `close` action:

```scss
@include module('button') {
    @include modifier('round') {
        border-radius: 4px;
    }
    @include modifier('danger') {
        background: red;
    }
}

@include module('modal') {
    @include component('action') {
        @include modifier('close') {
            @include _module('button', ('round', 'danger'));
        }
    }
}
```

###### Output

```css
[class*="button-"][class*="-round"], 
[class*="modal_action-"][class*="-close"] {
  border-radius: 4px;
}

[class*="button-"][class*="-danger"], 
[class*="modal_action-"][class*="-close"] {
  background: red;
}
```