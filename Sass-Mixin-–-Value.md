
> [View Real Example](https://git.io/vHD1O) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-value)

If your option is a CSS property, to call the option in your module the `this()` *function* is used, like so:

```scss
margin-top: this('top');
```

which will generate:

```scss
margin-top: 50px;
```

If your desired value is nested, such as:

```scss
'breakpoints': (
    'break-1': 420px
    ...
)
```

It would be fetched it like this:

```scss
this('breakpoints', 'break-1');
```


#### Hybrid Options

In some cases, you may require a hybrid of the above 2 options. You may have a set of styles you wish to use conditionally, and you may wish for these styles to vary depending on the value passed. Let's look at the following example - imagine your website has a side header, and you want to easily change whether it appears on the left or right hand side:

```scss
@mixin header($custom: ()) {

    $header: config((
        'side' : false // left or right
    ), $custom);
    
    @include module('header') {
        
        @include option('side') {
            // core side header styles
            @include value('left') {
                // left side styles
            }
            @include value('right') {
                // right side styles
            }
        }
        
    } // module('header')
        
} // @mixin header
```

```scss
@include header();
```

###### CSS Output

```css
[class*='header-'][class*='-side'] {
    ...
}
[class*='header-'][class*='-side'][class*='-left'] {
    ...
}
[class*='header-'][class*='-side'][class*='-right'] {
    ...
}
```

And setting the value to `left`:

```scss
@include header((
    'side': left
));
```

###### CSS Output

```css
.header, [class*='header-'] {
    ...
}
.header, [class*='header-'],
[class*='header-'][class*='-side'][class*='-left'] {
    ...
}
[class*='header-'][class*='-side'][class*='-right'] {
    ...
}
```

The above example inserts an optional set of styles if `side` is set to anything other than **false**. Depending on the value of your option, we can choose to include additional styles by using the `value()` mixin. Again, by default these options are extended as modifiers so you can use them regardless of the setting's value:

```html
<div class="header-side-left">..</div>
```

```html
<div class="header-side-right">..</div>
```

If you've completely followed this documentation so far you may have already picked up on the fact you can also use:

```html
<div class="header-left-side">..</div>
```

```html
<div class="header-right-side">..</div>
```

And just to reiterate, with the `side` option set to either left or right in the above example, you don't need to pass any modifiers to the HTML, we just use:

```html
<div class="header">...</div>
```

##### Getting Creative

In some circumstances, we can achieve the same thing without having to use the `option()` mixin. Consider the above example; "left" and "right" are both also CSS properties, so we can pass the setting's value as a CSS property:

```scss
@mixin header($custom: ()) {

    $header: config((
        'side' : left;
    ), $custom);
    
    @include module('header') {
        
        @include option('side') {
            // Side-Header Styles
            ...
            #{this('side')}: 0; // left: 0;
        }
        
    } // module('header')
    
} // @mixin header
```

The above example is assuming we have a setup where the header's position is controlled via:

* `left: 0;` for a left header
* `right: 0;` for a right header

#### Including Your Module

Our module is now ready to be included; to include the module with the default settings you have created, all that's required is:

```scss
@include header;
```

To include your header with customised options, this is done like so:

```scss
@include header((
    'dark' : true,
    'side' : left,
    'top'  : 0
));
```