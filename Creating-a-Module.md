A Synergy module can serve different purposes, and can be created and included in various ways depending on its purpose.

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

```javascript
Synergy('foo', function() {
    ...
});
```

The purpose of the this example is to generate CSS styles for a UI element. The purpose of the second example is to globally expose configuration to other modules - such as global project colors, breakpoints and typography.

##### Sass

```scss
@mixin foo($custom:()) {
    $foo: config((
        ...
    ), $custom) !global;
}
```

##### JavaScript

> The below JavaScript example assumes you have a global `app` object

```javascript
function foo(custom) {
    app.foo = deepextend({
        ...
    }, custom);
}
```

Naturally, the two can be combined to create a module whose purpose is to generate styles for a UI element whilst also exposing its configuration globally:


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

```javascript
function foo(custom) {

    app.foo = deepextend({
        ...
    }, custom);

    Synergy('foo', function() {
        ...
    });

}
```