Synergy Modules are broken up into the following realms:

* [Configuration](#configuration)
* [Styles](#styles)
* [Interactions](#interactions)
* [Interface](#interface)

In Synergy, a module can be represented in each realm. A Synergy Module may resemble the following structure, taking each realm into account:

```
|-- modules
|   |-- accordion
|   |   |-- interface.jsx
|   |   |-- configuration.json
|   |   |-- interactions.js
|   |   |-- styles.scss
```

Each file within the `accordion` directory represents the module in different realms, with the `interface` realm tying them together.

## Configuration

A Synergy module can be represented by either JSON, Javascript and/or Sass within the *configuration* realm.

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration) about module configuration

* [JSON](#JSON)
* [JavaScript](#javascript)
* [Sass](#sass)

### JSON

* [Overview](#overview)
* [Components](#components)
* [Sub-Components](#sub-components)
* [Modifiers](#modifiers)

#### Overview

* The JSON object should contain a single top-level key called "config"
* The `config` object should contain a `name` key whose value is the public name of the module (the name that will appear on the client)

```js
{
    "config": {
        "name": "accordion",
        ...
    }
}
```

#### Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#components) about components

* Configuration for a component should exist under a key named after the component

```js
{
    "config": {
        "name": "accordion",
        "panel": {
            ...
        },
        ...
    }
}
```

If you want to be more clear that an object should belong to a component, you can convey the component within the configuration realm like so:

```js
{
    "config": {
        "name": "accordion",
        "component(panel)": {
            ...
        },
        ...
    }
}
```

#### Sub-Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#sub-components) about sub-components

* Configuration for a sub-component should exist under a key named after the sub-component wthin the parent component

```js
{
    "config": {
        "name": "accordion",
        "panel": {
            "title": {
                ...
            },
            ...
        },
        ...
    }
}
```

If you want to be more clear that an object should belong to a sub-component, you can convey the sub-component within the configuration realm like so:

```js
{
    "config": {
        "name": "accordion",
        "component(panel)": {
            "sub-component(title)": {
                ...
            },
            ...
        },
        ...
    }
}
```

#### Modifiers

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modifiers) about modifiers

* Configuration for a modifier should exist under a key resembling `modifier(foo)` where `foo` is the modifier name
* Modifiers can also be included within [components](#components) and [sub-components](#sub-components)
* Modifiers can be nested

```js
{
    "config": {
        "name": "accordion",
        "modifier(foo)": {
            ...
        },
        "panel": {
            "modifier(bar)": {
                "modifier(fizz)": {
                    ...
                },
                ...
            },
            ...
        },
        ...
    }
}
```

### JavaScript

* [Overview](#overview-1)
* [Components](#components-1)
* [Sub-Components](#sub-components-1)
* [Modifiers](#modifiers-1)

#### Overview

* Configuration should exist as a function that accepts an optional single parameter
    * The optional parameter should should be an `Object` that represents your UI's [`theme`](https://github.com/One-Nexus/Synergy/wiki/Themes)
* The function should return an object representing your module's configuration
* The returned object should contain a `name` key whose value is the name of the module

```js
const config = (theme) => ({
    'name': 'accordion',
    ...
});
```

#### Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#components) about components

* Configuration for a component should exist under a key named after the component

```js
const config = (theme) => ({
    'name': 'accordion',
    'panel': {
        ...
    },
    ...
});
```

If you want to be more clear that an object should belong to a component, you can convey the component within the configuration realm like so:

```js
const config = (theme) => ({
    'name': 'accordion',
    'component(panel)': {
        ...
    },
    ...
});
```

#### Sub-Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#sub-components) about sub-components

* Configuration for a sub-component should exist under a key named after the sub-component wthin the parent component

```js
const config = (theme) => ({
    'name': 'accordion',
    'panel': {
        'title': {
            ...
        },
        ...
    },
    ...
});
```

If you want to be more clear that an object should belong to a sub-component, you can convey the sub-component within the configuration realm like so:

```js
const config = (theme) => ({
    'name': 'accordion',
    'component(panel)': {
        'sub-component(title)': {
            ...
        },
        ...
    },
    ...
});
```

#### Modifiers

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modifiers) about modifiers

* Configuration for a modifier should exist under a key resembling `modifier(foo)` where `foo` is the modifier name
* Modifiers can also be included within [components](#components-1) and [sub-components](#sub-components-1)
* Modifiers can be nested

```js
const config = (theme) => ({
    'name': 'accordion',
    'modifier(foo)': {
        ...
    },
    'panel': {
        'modifier(bar)': {
            'modifier(fizz)': {
                ...
            },
            ...
        },
        ...
    },
    ...
});
```

### Sass

* [Overview](#overview-2)
* [Components](#components-2)
* [Sub-Components](#sub-components-2)
* [Modifiers](#modifiers-2)

#### Overview

If using Sass to style your Synergy modules, your module can also exist in the configuration realm as a Sass map.

> You can alternatively import your configuration into your module's Sass file in JSON format ([learn more](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy#creating-a-sass-module))

* The map should contain a `name` key whose value is the name of the module

```scss
$config: (
    'name': 'accordion',
    ...
);
```

Synergy allows you to import JSON files into your Sass files; this is the recommended way to represent your module in the configuration realm when using Sass ([learn more](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy)).

#### Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#components) about components

* Configuration for a component should exist under a key named after the component

```scss
$config: (
    'name': 'accordion',
    'panel': (
        ...
    ),
    ...
);
```

If you want to be more clear that an object should belong to a component, you can convey the component within the configuration realm like so:

```scss
$config: (
    'name': 'accordion',
    'component(panel)': (
        ...
    ),
    ...
);
```

#### Sub-Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#sub-components) about sub-components

* Configuration for a sub-component should exist under a key named after the component wthin the parent component

```scss
$config: (
    'name': 'accordion',
    'panel': (
        'title': (
            ...
        ),
        ...
    ),
    ...
);
```

If you want to be more clear that an object should belong to a component, you can convey the component within the configuration realm like so:

```scss
$config: (
    'name': 'accordion',
    'component(panel)': (
        'sub-component(title)': (
            ...
        ),
        ...
    ),
    ...
);
```

#### Modifiers

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modifiers) about modifiers

* Configuration for a modifier should exist under a key resembling `modifier(foo)` where `foo` is the modifier name
* Modifiers can also be included within [components](#components-2) and [sub-components](#sub-components-2)
* Modifiers can be nested

```scss
$config: (
    'name': 'accordion',
    'modifier(foo)': (
        ...
    ),
    'panel': (
        'modifier(bar)': (
            'modifier(fizz)': (
                ...
            ),
            ...
        ),
        ...
    ),
    ...
);
```

## Styles

Synergy provides APIs to represent your module in both Sass and JavaScript within the *style* realm.

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules) about module styles

* [Sass](#sass-1)
* [JavaScript](#javascript-1)

### Sass

* [Overview](#overview-3)
* [Components](#components-3)
* [Sub-Components](#sub-components-3)
* [Modifiers](#modifiers-3)

#### Overview

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

* Use the [`module`](https://github.com/One-Nexus/Cell/wiki/Module()) mixin
    * Pass the module's configuration as a Sass map for the only parameter
* The mixin should return your module's styles

```scss
@include module($config) {
    ...
}
```

#### Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#components) about components

* Use the [`component`](https://github.com/One-Nexus/Cell/wiki/Component()) mixin
    * Mixin should should be called within the parent module
* The mixin should return your component's styles

```scss
@include module($config) {
    @include component('panel') {
        ...
    }
    ...
}
```

#### Sub-Components

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#components) about components

* Use the [`sub-component`](https://github.com/One-Nexus/Cell/wiki/Component()#nested-components) mixin
    * Mixin should should be called within the parent component
* The mixin should return your sub-component's styles

```scss
@include module($config) {
    @include component('panel') {
        @include sub-component('title') {
            ...
        }
        ...
    }
    ...
}
```

#### Modifiers

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modifiers) about modifiers

* Use the [`Modifier`](https://github.com/One-Nexus/Cell/wiki/Modifier()) mixin
* The mixin should return your modifier's styles
* Modifiers can also be included within [components](#components-3)
* Modifiers can be nested

```scss
@include module($config) {
    @include modifier('foo') {
        ...
    }

    @include component('panel') {
        @include modifier('bar') {
            @include modifier('fizz') {
                ...
            }
            ...
        }
        ...
    }
    ...
}
```

### JavaScript

#### Overview

* [Overview](#overview-4)
* [Components](#components-4)
* [Sub-Components](#sub-components-4)
* [Modifiers](#modifiers-4)

> Synergy uses [Polymorph](https://github.com/One-Nexus/Polymorph) for styling modules with JavaScript

* Styles should exist as a function
    * The `element` argument will be the DOM node of the module
    * The `config` argument will be the module's configuration object
    * The `globals` argument will be an object defined either by the [`module interface`](#interface) or the `Window` Object ([learn more](https://github.com/One-Nexus/Synergy/wiki/Themes#globals-parameter))
* The function should return an object containing your module's styles

```js
const styles = (element, config, globals) => ({
    ...
});
```

#### Components

* Styles should exist as a function
    * The function should exist within the parent Module
    * The only argument will be the DOM node of the component
* The function should return an object containing your component's styles

```js
const styles = (element, config, globals) => ({
    panel: panel => ({
        ...
    }),
    ...
});
```

#### Sub-Components

* Styles should exist as a function
    * The function should exist within the parent component
    * The only argument will be the DOM node of the component
* The function should return an object containing your component's styles

```js
const styles = (element, config, globals) => ({
    panel: panel => ({
        title: title => ({
            ...
        }),
        ...
    }),
    ...
});
```

#### Modifiers

##### Modifier Keyword

* Styles for a modifier should exist under a key resembling `modifier(foo)` where `foo` is the modifier name
* Modifiers can be nested

```js
const styles = (element, config, globals) => ({
    'modifier(foo)': {
        ...
    },

    panel: panel => ({
        'modifier(bar)': {
            'modifier(fizz)': {
                ...
            },
            ...
        },
        ...
    }),
    ...
});
```

##### HasModifier API

Rather than grouping several style properties together to form the modifier styles, you can use the [`.hasModifier()` API](https://github.com/One-Nexus/sQuery/wiki/.hasModifier()) to apply different values to individual properties depending on the presence of specified modifiers.

```js
const styles = (element, config, globals) => ({
    'some-CSS-property': element.hasModifier('foo') ? someValue : someOtherValue,

    panel: panel => ({
        'some-CSS-property': panel.hasModifier(['bar', 'fizz']) ? someValue : someOtherValue,
        ...
    }),
    ...
});
```

## Interactions

* [Overview](#overview-5)
* [Components/Sub-Components](#componentssub-components)
* [Modifiers](#modifiers-5)

### Overview

Synergy uses JavaScript to represent a module in the *interaction* realm.

> [Learn more](https://github.com/One-Nexus/Synergy/wiki/Interactions) about module interactions

> Synergy uses [sQuery](https://github.com/One-Nexus/sQuery) for interacting with modules

* Interactions should exist as an Object
* Interactions should exist as methods of the object
    * Methods should accept a single parameter which represents the interaction [Event Object](https://developer.mozilla.org/en-US/docs/Web/API/Event)

```js
const interactions = {
    ...
}
```

### Components/Sub-Components

* Components will typically be the `target` of the [Event Object](https://developer.mozilla.org/en-US/docs/Web/API/Event) from an [interaction](https://github.com/One-Nexus/Synergy/wiki/Interactions)
* In other cases, components can be retrieved from an event target as long as the component and the event target are both components of the same module
* Components can also be retrieved directly from the parent module

#### Retrieve From Event Target

Given the following interface of a module:

```jsx
<Module name='accordion'>
    <Component name='panel'>
        <Component name='title' onClick={interactions.toggle} />
        <Component name='content' />
    </Component>

    <Component name='panel'>
        <Component name='title' onClick={interactions.toggle} />
        <Component name='content' />
    </Component>
</Module>
```

...then to get the `panel` component from the event target of a toggle function that we assume to be trigged by the `onClick` event handler of the `title` component (hence the event target will be the clicked `title` component), you can use the [`parent()`](https://github.com/One-Nexus/sQuery/wiki/.parent()) method directly on the event target and pass `panel` as the parameter to return the DOM node of the corresponding `panel` component:

> This also works for retreiving parent sub-components from a child sub-component

```js
const interactions = {
    toggle: event => {
        const title = event.target;
        const panel = title.parent('panel');

        ...
    },
    ...
}
```

#### Retrieve From Parent Module

Rather than calling individual interactions directly on event handlers within the module's interface, you can define an *initialisation* function containing all of your module's interactions that accepts a single parameter corresponding to the module's DOM node.

* The function should be assigned to the `init` property of the [module's interactions](https://github.com/One-Nexus/Synergy/wiki/Interactions#creating-an-interaction) Object
* The function should be passed to the `init` property of the parent module in the interface

```js
const interactions = {
    init: module => {
        ...
    },

    toggle: event => {
        ...
    },
    ...
}
```

Given the following interface of a module:

```jsx
<Module name='accordion' init={interactions.init}>
    <Component name='panel'>
        <Component name='title' />
        <Component name='content' />
    </Component>

    <Component name='panel'>
        <Component name='title' />
        <Component name='content' />
    </Component>
</Module>
```

...then to retrieve individual components from the parent module you can use the [`getComponent`](https://github.com/One-Nexus/sQuery/wiki/.getComponent()) and [`getComponents`](https://github.com/One-Nexus/sQuery/wiki/.getComponents()) methods:

```js
const interactions = {
    init: element => {
        const panels = element.getComponents('panel');

        panels.forEach(panel => {
            const title = panel.getComponent('title');

            // handle toggle interaction
            title.addEventListener('click', interactions.toggle);

            ...
        });
    },

    toggle: event => {
        ...
    }
}
```

#### DOM APIS

The following APIs exist on the prototype of DOM elements rendered by Synergy to help work with components/sub-components:

> See the [sQuery library](https://github.com/One-Nexus/sQuery) for more information

* [.component()](https://github.com/One-Nexus/sQuery/wiki/.component())
* [.components()](https://github.com/One-Nexus/sQuery/wiki/.component())
* [.find()](https://github.com/One-Nexus/sQuery/wiki/.find())
* [.getComponent()](https://github.com/One-Nexus/sQuery/wiki/.getComponent())
* [.getComponents()](https://github.com/One-Nexus/sQuery/wiki/.getComponents())
* [.getSubComponent()](https://github.com/One-Nexus/sQuery/wiki/.getSubComponent())
* [.getSubComponents()](https://github.com/One-Nexus/sQuery/wiki/.getSubComponents())
* [.isComponent()](https://github.com/One-Nexus/sQuery/wiki/.isComponent())
* [.parent()](https://github.com/One-Nexus/sQuery/wiki/.parent())
* [.setComponent()](https://github.com/One-Nexus/sQuery/wiki/.setComponent())
* [.subComponent()](https://github.com/One-Nexus/sQuery/wiki/.subComponent())
* [.subComponents()](https://github.com/One-Nexus/sQuery/wiki/.subComponent())
* [.unsetComponent()](https://github.com/One-Nexus/sQuery/wiki/.unsetComponent())

### Modifiers

The following APIs exist on the prototype of Module/Component DOM elements rendered by Synergy to help interact with modifiers:

> See the [sQuery library](https://github.com/One-Nexus/sQuery) for more information

* [.add()](https://github.com/One-Nexus/sQuery/wiki/.addModifier())
* [.addModifier()](https://github.com/One-Nexus/sQuery/wiki/.addModifier())
* [.getModifiers()](https://github.com/One-Nexus/sQuery/wiki/.getModifiers())
* [.has()](https://github.com/One-Nexus/sQuery/wiki/.hasModifier())
* [.hasModifier()](https://github.com/One-Nexus/sQuery/wiki/.hasModifier())
* [.is()](https://github.com/One-Nexus/sQuery/wiki/.is())
* [.modifier()](https://github.com/One-Nexus/sQuery/wiki/.modifier())
* [.remove()](https://github.com/One-Nexus/sQuery/wiki/.removeModifier())
* [.removeModifier()](https://github.com/One-Nexus/sQuery/wiki/.removeModifier())
* [.toggleModifier()](https://github.com/One-Nexus/sQuery/wiki/.toggleModifier())


```js
const interactions = {
    init: element => {
        if (element.hasModifier('foo')) {
            ...
        }

        element.getComponents('panel').forEach(panel => {
            if (panel.hasModifier(['bar', 'fizz'])) {
                ...
            }

            ...
        });
    },
    ...
}
```

## Interface

* [Overview](#overview-6)
* [Components](#components-5)
* [Sub-Components](#sub-components-5)
* [Modifiers](#modifiers-6)

### Overview

> The interface realm is responsible for bringing all other realms together ([learn more](https://github.com/One-Nexus/Synergy/wiki/Module-Interface))

Synergy uses React to represent a module in the *interface* realm.

> Synergy uses [Lucid](https://github.com/One-Nexus/Lucid) for rendering modules

* The interface should exist as a functional/stateless React component
* Return a [`<Module>`](https://github.com/One-Nexus/Lucid/wiki/Module) Higher-Order-Component

```jsx
const Accordion = (props) => (
    <Module name='accordion' {...props}>
        ...
    </Module>
);
```

### Components

* Use the [`<Component>`](https://github.com/One-Nexus/Lucid/wiki/Component) Higher-Order-Component
* The interface should exist within the parent Module

```jsx
const Accordion = (props) => (
    <Module name='accordion' {...props}>
        <Component name='panel'>
            ...
        </Component>
        ...
    </Module>
);
```

#### Rendering Multiple Components

Whilst the following is a [React standard](https://reactjs.org/docs/lists-and-keys.html#rendering-multiple-components) it's also worth re-iterating here; in practice the above `panel` component would need to be rendered multiple times based off some input data, so in practice the above would be written like so:

```jsx
const Accordion = ({ panels, ...props }) => (
    <Module name='accordion' {...props}>
        {panels.map((panel, index) => (
            <Component name='panel' key={index}>
                ...
            </Component>
        ))}
    </Module>
);
```

...where `panels` would be a data array containing the accordion panels information. For each item in the array, a new `panel` component will be rendered.

### Sub-Components

* Use the [`<SubComponent>`](https://github.com/One-Nexus/Lucid/wiki/SubComponent) Higher-Order-Component
* The interface should exist within the parent Component

```jsx
const Accordion = (props) => (
    <Module name='accordion' {...props}>
        <Component name='panel'>
            <SubComponent name='title'>...</SubComponent>
            ...
        </Component>
        ...
    </Module>
);
```

### Modifiers

#### Via Modifiers Prop

* Add the modifiers to an array and pass to the `modifiers` prop

```jsx
const Accordion = (props) => (
    <Module name='accordion' modifiers={['foo']} {...props}>
        <Component name='panel' modifiers={['bar', 'fzz']}>
            ...
        </Component>
        ...
    </Module>
);
```

#### Smart Modifiers

* Add the modifiers as props with values of `true`
* By not passing a value to the prop it will be `true` by default as per [React's standard](https://reactjs.org/docs/jsx-in-depth.html#props-default-to-true)

```jsx
const Accordion = (props) => (
    <Module name='accordion' foo {...props}>
        <Component name='panel' bar fizz>
            ...
        </Component>
        ...
    </Module>
);
```

## Synergising The Realms

Alone, each realm is of little use to anyone - it's only when they come together to create a Synergy Module that they start to shine. The *interface* realm is ultimately responsible for tying everything together and exporting the complete module.

There are two methods for bringing the realms together; a basic method and and advanced method.

* [Advanced/Magic Method](https://github.com/One-Nexus/Synergy/wiki/Creating-a-Module#magic-method)
* [Basic/Muggle Method](https://github.com/One-Nexus/Synergy/wiki/Creating-a-Module#muggle-method)