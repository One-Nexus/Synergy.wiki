
> [View Real Example](https://git.io/vHDXh) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-extend)

This mixin allows you to extend multiple modifiers into a new, seperate modifer, essentially combining several modifiers into one.

The extend mixin takes the following parameters:

* `$modifiers` {string|list} $modifiers [null] - The modifiers which you wish to combine
* `$parent` string} $parent [null] - The target parent module if not the current one
* `$core` {bool} $core [false] - Extend the core '.module' styles?

```scss
@include module('button') {

    ...

    @include modifier('round')   {border-radius: 6px}
    @include modifier('large')   {font-size: 2em}
    @include modifier('success') {color: green}

    @include modifier('primary') {
        @include extend(('round', 'large', 'success'))
    }    

}
```

```html
<div class="button-primary">...</div>
```

###### CSS Output

```css
.button, [class*="button-"] {
    ...
}
[class*="button-"][class*="-round"], 
[class*="button-"][class*="-primary"] {
    border-radius: 6px;
}
[class*="button-"][class*="-large"], 
[class*="button-"][class*="-primary"] {
    font-size: 2em;
}
[class*="button-"][class*="-success"], 
[class*="button-"][class*="-primary"] {
    color: green;
}
```

##### Use within another module

```scss
@include module('list') {

    ...

    @include modifier('reset') {
        list-style: none;
        margin-left: 0;
    }   
}

@include module('tabs') {

    ...

    @include component('nav') {
        @include extend($parent: 'list', $modifiers: 'reset');
    }
}
```

###### CSS Output

```css
.list, [class*='list-'] {
    ...
}

[class*='list-'][class*='-reset'],
.tabs_nav, [class*='tabs_nav-'] {
    list-style: none;
    margin-left: 0;
}

.tabs, [class*='tabs-'] {
    ...
}
```

This only extends the list's modifier, in order to extend the core styles as well, the `$core` paramater should be passed as `true`:

```scss
@include module('tabs') {
    @include component('nav') {
        @include extend($parent: 'list', $modifiers: 'reset', $core: true);
    }
}
```

###### CSS Output

```css
.list, .tabs_nav,
[class*='tabs_nav-'], [class*='list-'] {
    ...
}

[class*='list-'][class*='-reset'],
.tabs_nav, [class*='tabs_nav-'] {
    list-style: none;
    margin-left: 0;
}

.tabs, [class*='tabs-'] {
    ...
}
```

For usages like the above, an alias mixin of `_module()` is available. This is to provide a more semantic way of achieving the above task, allowing you to pass the `$parents` parameter, which is normally the second parameter, as the first, and also has a default `$core` value of `true`:

```scss
@include module('tabs') {
    @include component('nav') {
        @include _module('list', 'reset');
    }
}
```

> [View Real Example](https://git.io/vHDMU)