
> [View Real Example](https://git.io/vHD1k) | [View SassDocs](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-option)

If your option is a bool, you can use the `option()` mixin. The styles added within this mixin will automatically be applied to the module if the option is set to **true**. 

```scss
@mixin header($custom: ()) {

    $header: config((
        'dark' : false,
        'top'  : 50px
    ), $custom);
    
    // styles will be applied if 'dark' is set to 'true'
    @include option('dark') {
        ...   
    }
        
}
```

You can alternatively pass the bool value to your option like so:

```scss
@mixin header($custom: ()) {

    $header: config((
        'dark':(
            'enabled': false
        ),
        'side':(
            'enabled': left,
            'background': black
        ),
        'top': 50px
    ), $custom);
    
    ...
        
}
```

This allows you to pass other options to the setting.

Since by default adding a setting will also create a modifier for the setting, you can apply the styles by adding the modifier to your HTML tag, regardless of the setting's value:

```html
<div class="header-dark">
    ...
</div>
```

If you are watching your CSS output, you may wish to remove these modifiers (and related selectors) from the generated styles and only use them conditionally. To do so, you can pass the `extend-options` option to your module's config, and set it to **false**:

```scss
@mixin header($custom: ()) {

    $header: config((
        'extend-options': false,
        'dark' : false,
        'top'  : 50px
    ), $custom);
    
    ...
        
}
```

To set this option globally for all modules, use the `$extend-options` variable before importing Synergy:

```scss
// Disable creation of modifiers for module settings
$extend-options : false;

// Import Synergy
@import "path/to/synergy"

// Your Modules
...
```