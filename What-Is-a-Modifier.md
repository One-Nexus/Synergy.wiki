
A modifier can be applied to both modules and components, and allows for variants of the module to be used. There is no limit to the number of modifiers that can be applied to an element.

```html
<button class="button-round-large">Button</button>
```

Working with modifiers:

##### HTML

```html
<div class="modal-large">

</div>
```

##### Sass

> [Read More](Sass-Mixin-–-Modifier)

```scss
@include module('modal') {
    @include modifier('large') {

    }
}
```

##### JS

> [Read More](JavaScript#method---modifiermodifier-operator)

```js
Synergy('modal', modal => {
    if (modal.modifier('large')) {
        // do something if modal has `large` modifier
    }
    // set modifier of 'foo'
    modal.modifier('foo', 'set');
});
```