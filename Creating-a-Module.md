A Synergy module can serve different purposes, and can be created and included in various ways depending on its purpose.

The two most basic forms of a Synergy module are:

```scss
@include module('foo') {
    ...
}
```

And:

```scss
@mixin foo($custom:()) {
    $foo: config((...), $custom) !global;
}
```

The purpose of the first example is to generate CSS styles for a UI element. The purpose of the second example is to create a global variable to store configuration to be accessed by other modules - such as global project colors, breakpoints and typography.

Naturally, the two can be combined to create a module whose purpose is to generate styles for a UI element whilst also exposing its configuration globally:


```scss
@mixin foo($custom:()) {

    $foo: config((...), $custom) !global;

    @include module('foo') {
        ...
    }

}
```