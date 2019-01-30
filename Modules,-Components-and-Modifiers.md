Synergy is just a practical application of certain theories and philosophies. One of the main philosophies includes the way UI elements are viewed. In a world of HTML and CSS, this could equate to something as simple as a "naming convention" (e.g. BEM), but in a world of abstract UI modules, an idea with more depth is needed.

Put simply, the way Synergy views a UI is a series of `Modules` that are composed of `Components`, both of which can have `Modifiers`.

> See the [Synergy Values](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#3-naming-convention) page for more information

## Modules

A module is a UI element that represents any isolatable part of an app/page layout. Each module should have a unique name/identifier. They can have modifier variants ([modifiers](#TODO)) and contain [child components](#TODO).

### Example

## Components

> Components must belong to a parent `Module`

A component can be thought of as a 'sub-module' of the main parent module. A component is any element within a module.

### Example

### Sub-Components

> Where possible it is recommended to avoid using sub-components and stick to regular components

A Sub-Component is an element that has direct relationship to a parent Component or parent Sub-Component.

#### Example

Consider the following [module interface](#TODO):

```xml
<Module name='header'>
    <Component name='navigation'>
        <SubComponent name='item'>...</SubComponent>
        ...
    </Component>
</Module>
```

Which would render:

```html
<div class="header">
    <div class="header_navigation">
        <div class="header_navigation_item">...</div>
        ...
    </div>
</div>
```

If using `<Component>` instead of `<SubComponent>` this would instead render:

```html
<div class="header">
    <div class="header_navigation">
        <div class="header_item">...</div>
        ...
    </div>
</div>
```

...which is not as useful. Using `SubComponent` in the above example saves from having to do something like:

```xml
<Module name='header'>
    <Component name='navigation'>
        <Component name='navItem' />
        ...
    </Component>
</Module>
```

Since it's recommended to avoid using Sub-Components, the above example should be refactored to make `navigation` its own module:

```xml
<Module name='header'>
    <Module name='navigation'>
        <Component name='item' />
        ...
    </Module>
</Module>
```

## Modifiers

A modifier can be applied to both modules and components, and allows for variants of the module to be used. There is no limit to the number of modifiers that can be applied to an element.

### Example