A `module interaction` is a method that is called when a defined `user interaction` occurs on a module or component.

Example interactions/methods:

* `toggle`
* `show`
* `hide`
* `open`
* `close`

Typically, a module interaction will either add or remove a [`modifier`](#TODO) on the target module/component.

###### Basic Example

Given the following markup:

```html
<div class="module1">
    <div class="module1_component">Call Method onClick</div>
</div>
```

And the following interaction/method:

```js
function method(event) {
    event.target.modifier('foo', 'set');
}
```

Calling the above method `onClick` of `module1_component` would yield the following HTML:

```html
<div class="module1">
    <div class="module1_component-foo">Call Method onClick</div>
</div>
```

## Adding an Interaction (HTML + JS)

```html
<div class="accordion">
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

> Define a method by creating a function, and then use the `Synergy()` function to target DOM elements and call the method when appropriate ([learn more](JavaScript#creating-a-module)

```js
// Toggle method
function toggle() {
    const operator = this.modifier('active') ? 'unset' : 'set';

    this.modifier('active', operator);   
}

Synergy('accordion', accordion => {
    const panels = accordion.component('panel');

    panels.forEach(panel => {
        panel.component('title', title => {
            title.addEventListener('click', toggle.bind(panel), false);
        });
    });
});
```

## Adding an Interaction (React)
