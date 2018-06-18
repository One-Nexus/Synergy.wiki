* [Overview](#overview)
* [HTML](#html)
* [Sass](#sass)
* [JavaScript](#javascript)
* [React/JSX](#reactjsx)
* [Nested Modifiers](#nested-modifiers)

## Overview

A modifier can be applied to both modules and components, and allows for variants of the module to be used. There is no limit to the number of modifiers that can be applied to an element.

```html
<button class="button-round-large">Button</button>
```

## HTML

```html
<div class="modal-large">
    ...
</div>
```

## Sass

> [Learn more](Sass-Mixin-–-Modifier)

```scss
@include module('modal') {
    @include modifier('large') {
        ...
    }
}
```

## JavaScript

> [Learn more](JavaScript#method---modifiermodifier-operatorcallback)

```js
Synergy('modal', modal => {
    if (modal.modifier('large')) {
        // do something if modal has `large` modifier
    }
    // add modifier of 'foo'
    modal.modifier('foo', 'add');
});
```

## React/JSX

> [Learn more](Using-With-React)

```jsx
<Module name='modal' modifiers={['large']}>
    ...
</Module>
```

###### Alternatively

```jsx
<Module name='modal' large>
    ...
</Module>
```

## Nested Modifiers

> See the [Sass Mixin - Modifier page](Sass-Mixin-–-Modifier#nested-modifiers)