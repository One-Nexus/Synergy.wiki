A Synergy module can serve different purposes, and can be created and included in various ways depending on its purpose.

> Checkout the [One-Nexus modules](https://github.com/esr360/One-Nexus/tree/b717ac8221f2045227915dc57d041b0265f2e8ae/src/ui/modules) for a comprehensive collection of various module examples.

The first most basic form of a Synergy module is:

##### html

```scss
<div class="foo">
    ...
</div>
```

##### Sass

```scss
@include module('foo') {
    ...
}
```

##### JavaScript

```js
Synergy('foo', function(foo) {
    ...
});
```

##### (optional) React component to render above HTML

```jsx
const Foo = ({content, modifiers}) => (
    <Module name='foo' modifiers={modifiers}>{content}</Module>
);
```

```jsx
ReactDOM.render(<Foo content={...} />, document.getElementById('app'));
```

The purpose of the this example is to generate CSS styles and JS interactions for a UI element. The purpose of the next example is to globally expose properties to other modules - useful for things such as global project colors, breakpoints and typography (_utility_ modules).

##### Sass

```scss
@mixin foo($custom:()) {
    $foo: config((
        ...
    ), $custom) !global;
}
```

##### JavaScript

> The below JavaScript example assumes you have a global `app` object and the [`deepextend` Node module](https://www.npmjs.com/package/deep-extend) installed

```javascript
export function foo(custom) {
    app.foo = deepextend({
        ...
    }, custom);
}
```

The two can be combined to create a module whose purpose is to generate styles and interactions for a UI element whilst also exposing its configuration globally:

##### Sass

```scss
@mixin foo($custom:()) {

    $foo: config((
        ...
    ), $custom) !global;

    @include module('foo') {
        ...
    }

}
```

##### JavaScript

```javascript
export function foo(custom) {

    app.foo = deepextend({
        ...
    }, custom);

    Synergy('foo', function(foo) {
        ...
    });

}
```

Setting up your module, you should have a file structure resembling:

```
|-- node_modules
|-- src
|   |-- assets
|   |   |-- modules
|   |   |   |-- foo
|   |   |   |   |-- _foo.scss
|   |   |   |   |-- foo.js
|   |   |-- app.js
|   |   |-- app.scss
```

Taking a look inside `app.scss`, we import Synergy and then import and include our `foo` module, passing any custom options as required:

```scss
@import '../../node_modules/Synergy/dist/synergy';
@import 'modules/foo/foo';

@include foo((
    ...
));
```

It's pretty much the same story for the JavaScript:

```javascript
import { Synergy }  from 'Synergy';
import { foo } from './modules/foo/foo';

foo({
    ...
});
```

To read about how to create themes and separate your function/mixin imports and inclusions, checkout the [Creating a Theme](Creating-a-Theme) page.