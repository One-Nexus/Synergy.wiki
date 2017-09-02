
> [View Real Example](https://git.io/vHDX7) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-module)

The `module()` mixin is what generates the selectors for your module. The mixin accepts 2 parameters:

* `$modules` {string|list} - the name of your module(s) (optional)
* `$type` {string} - this defines how the mixin generates the selectors for your component(s) ['flex'] (optional)

```scss
@include module('header') {
    ...
}
```

If `$modules` is not defined, it will look for a `name` value in your module's config. This is an alternative way of using the `module()` mixin:

```scss
@mixin header($custom: ()) {
    
    $header: config((
        'name' : 'header'
    ), $custom);
    
    @include module {
        ...   
    }
        
}
```

`$modules` is usually a single value but can also be a list, eg. `('header', 'footer')`, should you wish to apply styles to more than one module. For such instances, an *alias* mixin of `modules()` is available:

```scss
@include modules(('header', 'footer')) {
    ...
}
```

`$type` can be one of three values: `flex` (default), `chain` or `static`. By default, `flex` is enabled for all componenets. To globally change the default type from `flex` to something else, pass your specified value to the `$selector-type` variable before importing Synergy.

```scss
// Re-define default selector type
$selector-type: 'chain';

// Import Synergy
@import 'path/to/synergy'

// Modules
...
```

##### Flex

```scss
@include module('header', 'flex') {
    ...
}
```

This is the default value for a module; it creates selectors for both `.module` and `[class*="module-"]`, allowing you to use both the naked module as well as modifiers. Whilst this is the most flexible option, it does mean the generated CSS is slightly greater, which is what the other 2 options are for.

###### CSS Output

```css
.header, [class*="header-"] {
    ...
}
```

> If using the global default `$type` value of `flex`, you do not need to pass a second parmeter here to achieve the `flex` option

##### Chain

```scss
@include module('header', 'chain') {
    ...
}
```

###### CSS Output

```css
[class*="header-"] {
    ...
}
```

The chain option should be used if you are looking to optimise your CSS output, and you know your module will not exist as a naked selector without modifiers. Ie - this option outputs only `[class*="module-"]`, thefore you cannot use `.module` to achieve any styles.

##### Static

```scss
@include module('header', 'static') {
    ...
}
```

###### CSS Output

```css
.header {
    ...
}
```

The static option creates only the naked selector for your module; ie - `.selector`, meaning no modifiers or components can be used. This option is only available for consistency; it could make more sense to just write `.module` instead of using the mixin in this case - I'll let you think about that one.

##### Nesting Modules

It is possible to nest modules within one another:

```scss
@include module('header') {
    @include module('button') {
        ...
    }
}
```

###### CSS Output

```css
.header .button, .header [class*='button-'],
[class*='header-'] .button, [class*='header-'] [class*='button-'] {
    ...
}
```

##### Advanced Example

```scss
@include modules(('header', 'footer'), 'static') {
    ...
}

@include module('header', 'static') {
    ...
}

@include module('footer') {
    ...
}
```

###### CSS Output

```css
.header, .footer {
    ...
}
.header {
    ...
}
.footer, [class*="footer-"] {
    ...
}
```