> See the [equivilent JavaScript section](#TODO) for reference

Environment configuration is handled by default variables stored in `src/scss/_config.scss`.

##### $module-namespace

Prepend all selectors with a specified namespace

Before:

```css
.header_wrapper-large {...}
```

After setting `$module-namespace` to `FIZZ-`:

```css
.FIZZ-header_wrapper-large {...}
```

##### $modifier-glue

The glue to use when appending modifiers to a selector

##### $component-glue

The glue to use when appending components to a selector

##### $selector-type

The default selector type to use when creating a module

##### $extend-options

Enabled to create a modifier for each option

##### $sass-config-parser

Placeholder for custom configuration parsers