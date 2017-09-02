
> [View Real Example](https://git.io/vHDX5) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-component)

The `component` mixin accepts 2 parameters:

* `$components` {string|list} - the name of your component(s) [null] (optional)
* `$glue` {string} - the glue to chain components to modules ['_'] (required)

```scss
@include module('header') {
    
    ...

    @include component('wrapper') {
        ...    
    }    
    
}
```

```html
<div class="header_wrapper">...</div>
```

###### CSS Output

```css
.header, [class*="header-"] {
    ...
}
.header_wrapper, [class*="header_wrapper-"] {
    ...
}
```

Components work like regular modules, in the sense that you can add modifiers:

```scss
@include module('header') {

    ...
    
    @include component('wrapper') {
        ...
        @include modifier('fullscreen') {
            ...
        }
    }
        
}
```

```html
<div class="header_wrapper-fullscreen">...</div>
```

###### CSS Output

```css
.header, [class*='header-'] {
    ...
}
.header_wrapper, [class*='header_wrapper-'] {
    ...
}
[class*='header_wrapper-'][class*='-fullscreen'] {
    ...
}
```

##### Alias Mixin For Multiple Components

```scss
@include module('footer') {

    ...
    
    @include components(('nav', 'copyright')) {
        ...    
    }    
    
}
```

```html
<div class="footer">
    <div class="footer_nav">...</div>
    <div class="footer_copyright">...</div>
</div>
```

###### CSS Output

```css
.footer, [class*='footer-'] {
    ...
}
.footer_nav, [class*='footer_nav-'],
.footer_copyright, [class*='footer_copyright-'] {
    ...
}
```

##### Global Component Styles

By not passing a parameter to the `component()` mixin, you can apply styles to all components of the parent module:

```scss
@include module('widget') {

    @include component {
        @include modifier('inline') {
            ...
        }    
    }
    
    @include component('icon') {
        ...
    }
    
    @include component('header') {
        ...
    }
    
}
```

```html
<div class="widget">
    <div class="widget_icon-inline">...</div>
    <div class="widget_header-inline">...</div>
</div>
```

###### CSS Output

```css
[class*='widget_'][class*='-inline'] {
    content: 'foo';
}
.widget_icon, [class*='widget_icon-'] {
    content: 'foo';
}
.widget_header, [class*='widget_header-'] {
    content: 'foo';
}
```

##### Custom Glue

If you want to use a different string to chain components to modules, you can pass the `$glue` parameter when including the module:

```scss
@include module('header') {
    @include component('wrapper', $glue: '__') {
        ...    
    }    
}
```

###### CSS Output

```css
.header__wrapper, [class*='header__wrapper-'] {
    ...
}
```

To globally change the component glue, pass the `$component-glue` variable with before importing Synergy.

```scss
// Set custom component glue
$component-glue: '__';

// Import Synergy
@import "path/to/synergy"

// Modules
...

```
##### Nesting Components

It is possible to nest components within one another:

```scss
@include module('header') {
    @include component('user') {
        @include component('profile') {
            ...
        }
    }
}
```

###### CSS Output

```css
.header_user_profile, [class*='header_user_profile-'] {
    ...
}
```