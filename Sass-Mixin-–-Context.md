> [View Real Example](https://git.io/vHD1v) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-extend)

* [Overview](#overview)
* [Parameters](#parameters)

## Overview

The `context()` mixin allows you to apply styles to your module when certain conditions are met.

```scss
@include context($context) {
    ...
}
```

## Parameters

* [`$context`](#context)

### `$context`


* `$context` - the name of the predefined condition you wish to be met (required)

The following conditions can be passed to the mixin:

* `parent-hovered` - apply styles to a component when the parent module is hovered
* *more coming soon*

##### Parent-Hovered

```scss
@include module('widget') {

    @include component('icon') {
        color: blue;
        @include context('parent-hovered') {
            color: white;
        }    
    }

}
```

###### CSS Output

```css
.widget_icon, [class*='widget_icon-'] {
    color: blue;
}
.widget:hover .widget_icon,
.widget:hover [class*='widget_icon-'],
[class*='widget-']:hover .widget_icon,
[class*='widget-']:hover [class*='widget_icon-'] {
    color: white;
}
```
