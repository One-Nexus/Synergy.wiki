A module is a UI element which can be comprised of any combination of `.scss`, `.js`, `.json` and `.jsx` files, which can optionally be imported into themes and be configured by a `theme.json`. They can have modifier variants as well as child components which can also have modifiers.

The below pseudocode represents the structure of a module:

```html
<module class="module-modifier">
    <component class="module_component-modifier">{content}</component>
</module>
```

---
__As of version 3.9, the above hypothetical pseudocode is now a reality thanks to React!__ [Read More](Render-Components)__
---

A module will typically resemble the following structure:

```
|-- modules
|   |-- modals
|   |   |-- _modals.scss
|   |   |-- modals.js
|   |   |-- modals.json
|   |   |-- README.md
```

> _Source_: [One-Nexus/Modals](https://github.com/esr360/One-Nexus/tree/master/assets/modules/elements/modals)

Working with modules:

##### HTML

```html
<div class="modal">

</div>
```

##### Sass

> [Read More](Sass-Mixin-–-Module)

```scss
@include module('modal') {

}
```

##### JS

> [Read More](JavaScript)

```js
Synergy('modal', modal => {

});
```