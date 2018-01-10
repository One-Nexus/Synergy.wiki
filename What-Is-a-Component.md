
A component can be thought of as a "sub-module" of the main parent module. A component is any element wihin a module:

```html
<div class="modal">
    <div class="modal_title">Modal Title</div>
    <div class="modal_content">Modal Content</div>
    <div class="modal_close">Close Modal</div>
</div>
```

Working with components:

##### HTML

```html
<div class="modal">
    <div class="modal_content">

    </div>
</div>
```

##### Sass

> [Read More](Sass-Mixin-–-Component)

```scss
@include module('modal') {
    @include component('content') {

    }
}
```

##### JS

> [Read More](JavaScript#method---componentcomponent-operator)

```js
Synergy('modal', modal => {
    // get this modal's content component
    const content = modal.component('content')[0];
});
```

##### React JSX

Render the above HTML using React:

```jsx
const Modal = ({content, modifiers}) => (
    <Module name='modal' modifiers={modifiers}>
        <Component name='content'>{content}</Component>
    </Module>
);
```

```jsx
ReactDOM.render(<Modal content={...} />, document.getElementById('app'));
```