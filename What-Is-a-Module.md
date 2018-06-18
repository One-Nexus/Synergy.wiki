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

Working with modules:

#### HTML

```html
<div class="modal">
    ...
</div>
```

#### Sass

> [Learn more](Sass-Mixin-–-Module)

```scss
@include module('modal') {
    ...
}
```

#### JavaScript

> [Learn more](JavaScript)

```js
Synergy('modal', modal => {
    ...
});
```

#### React JSX

> [Learn more](Using-With-React)

```jsx
<Module name='modal'>
    ...
</Module>
```