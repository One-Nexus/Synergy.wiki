A component can be thought of as a "sub-module" of the main parent module. A component is any element within a module:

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
    const content = modal.component('content')[0]; // returns HTMLElement
});
```

##### React JSX

Render the above HTML using React:

```jsx
const Modal = ({title, content, modifiers}) => (
    <Module name='modal' modifiers={modifiers}>
        <Component name='title'>{title}</Component>
        <Component name='content'>{content}</Component>
        <Component name='close'>Close Modal</Component>
    </Module>
);
```

```jsx
ReactDOM.render(<Modal title='Modal Title' content='Modal Content' />, document.getElementById('app'));
```