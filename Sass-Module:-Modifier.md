
> [View Real Example](https://git.io/vHDXx) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-modifier)

The `modifier()` mixin generates the selector for any modifiers for your module, for example a **small** or **large** modifier. This mixin accepts the following paramters:

* `$modifiers` {string|list} - the name of the desired modifier(s) (required)
* `$special` {string} - set a special operator (optional)
* `$glue` {string} - the glue to chain components to modules ['_'] (required)


```scss
@include module('button') {
    
    ...
    
    @include modifier('small') {
        font-size: 0.75em;
    }
    
    @include modifier('large') {
        font-size: 1.5em;
    }
    
}
```

```html
<div class="button">Button</div>
<div class="button-small">Button</div>
<div class="button-large">Button</div>
```

###### CSS Output

```css
.button, [class*="button-"] {
    ...
}
[class*="button-"][class*="-small"] {
    font-size: 0.75em;
}
[class*="button-"][class*="-large"] {
    font-size: 1.5em;
}
```

The `modifier()` mixin is infinitely nestable allowing you to require more than one modifier for styles to take effect:

```scss
@include module('header') {
    
    ...
    
    @include modifier('side') {
        position: absolute;
        @include modifier('left') {
            left: 0;
        }
        @include modifier('right') {
            right: 0;
        }
    }
    
}
```

```html
<div class="header-side-left">...</div>
```

###### CSS Output

```css
.header, [class*="header-"] {
    ...
}
[class*="header-"][class*="-side"] {
    position: absolute;
}
[class*="header-"][class*="-side"][class*="-left"] {
    left: 0;
}
[class*="header-"][class*="-side"][class*="-right"] {
    right: 0;
}
```

You can use any number of modifiers on a single element in the HTML, and in any order, for example:

```html
<div class="button-large-round-primary">...</div>
<div class="button-primary-large-round">...</div>
```

##### Alias Mixin For Multiple Modifiers

```scss
@include module('button') {
    
    ...
    
    @include modifiers(('buy-now', 'add-to-basket')) {
        text-transform: uppercase;
    }
    
    @include modifier('buy-now') {
        ...
    }
    
    @include modifier('add-to-basket') {
        ...
    }
    
}
```

###### CSS Output

```css
.button, [class*="button-"] {
    ...
}
[class*="button-"][class*="-buy-now"], 
[class*="button-"][class*="-add-to-basket"] {
    text-transform: uppercase;
}
[class*="button-"][class*="-buy-now"] {
    ...
}
[class*="button-"][class*="-add-to-basket"] {
    ...
}
```

##### Custom Glue

If you want to use a different string to chain modifiers to modules/components, you can pass the `$glue` parameter when including the modifier:

```scss
@include module('button') {
    @include modifier('large', $glue: '--') {
        ...    
    }    
}
```

###### CSS Output

```css
[class*="button--"][class*="--large"] {
    ...
}
```

To globally change the modifier glue, pass the `$modifier-glue` variable with before importing Synergy.

```scss
// Set custom modifier glue
$modifier-glue: '--';

// Import Synergy
@import "path/to/synergy"

// Modules
...
```