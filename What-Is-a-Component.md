* [Overview](#overview)
* [HTML](#html)
* [Sass](#sass)
* [JavaScript](#javascript)
* [React/JSX](#reactjsx)
* [Nested Components](#nested-components)

## Overview

A component can be thought of as a 'sub-module' of the main parent module. A component is any element within a module:

```html
<div class="modal">
    <div class="modal_title">Modal Title</div>
    <div class="modal_content">Modal Content</div>
    <div class="modal_close">Close Modal</div>
</div>
```

## HTML

```html
<div class="modal">
    <div class="modal_content">
        ...
    </div>
</div>
```

## Sass

> [Read More](Sass-Mixin-–-Component)

```scss
@include module('modal') {
    @include component('content') {
        ...
    }
}
```

## JavaScript

> [Learn more](JavaScript#method---componentcomponent-operatorcallback)

```js
Synergy('modal', modal => {
    modal.component('content', content => {

    });
});
```

## React/JSX

> [Learn more](Using-With-React)

```jsx
<Module name='modal'>
    <Component name='content'>
        ...
    </Component>
</Module>
```

## Nested Components

> See the [`Sass Mixin - Component` page](Sass-Mixin-–-Component#nested-components)