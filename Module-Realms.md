Synergy Modules are broken up into the following realms:

* [Configuration](#configutation)
* [Styles](#configutation)
* [Interactions](#interactions)
* [Interface](#interface)

In Synergy, a module can be represented in each realm. A Synergy Module may resemble the following structure, taking each realm into account:

```
|-- modules
|   |-- accordion
|   |   |-- accordion.jsx
|   |   |-- configuration.json
|   |   |-- interactions.js
|   |   |-- styles.scss
```

Each file within the `accordion` directory represents the module in different realms, with the `interface` realm tying them together.

## Configuration

A Synergy module can be represented by either JSON, Javascript and/or Sass within the *configuration* realm.

> [Learn more](#TODO) about module configuration

### JSON

* The JSON object should contain a single top-level key called "config"
* The `config` object should contain a `name` key whose value is the name of the module

```js
{
    "config": {
        "name": "accordion",
        ...
    }
}
```

#### Components

> [Learn more](#TODO) about components

* Configuration for a component should exist under a key named after the component within the parent [`Module`](#TODO)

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

#### Modifiers

> [Learn more](#TODO) about modifiers

* Configuration for a modifier should exist under a key resembling `modifier(foo)` where `foo` is the modifier name
* Modifiers can also be included within [components](#TODO)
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

* Configuration should exist as a function that accepts an optional single parameter
    * The parameter should should be an `Object` that represents your UI's [`theme`](#TODO)
* The function should return an object representing your module's configuration
* The returned object should contain a `name` key whose value is the name of the module

```js
const config = (theme) => ({
    'name': 'accordion',
    ...
});
```

#### Components

> [Learn more](#TODO) about components

* Configuration for a component should exist under a key named after the component within the parent [`Module`](#TODO)

```js
const config = (theme) => ({
    'name': 'accordion',
    'panel': {
        ...
    },
    ...
});
```

#### Modifiers

> [Learn more](#TODO) about modifiers

* Configuration for a modifier should exist under a key resembling `modifier(foo)` where `foo` is the modifier name
* Modifiers can also be included within [components](#TODO)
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

If using Sass, your module can also exist in the configuration realm as a Sass map.

* The map should contain a `name` key whose value is the name of the module

```scss
$config: (
    'name': 'accordion',
    ...
);
```

Synergy allows you to import JSON files into your Sass files; this is the recommended way to represent your module in the configuration realm when using Sass ([learn more](#TODO)).

#### Components

> [Learn more](#TODO) about components

* Configuration for a component should exist under a key named after the component within the parent [`Module`](#TODO)

```scss
$config: (
    'name': 'accordion',
    'panel': (
        ...
    ),
    ...
);
```

#### Modifiers

> [Learn more](#TODO) about modifiers

* Configuration for a modifier should exist under a key resembling `modifier(foo)` where `foo` is the modifier name
* Modifiers can also be included within [components](#TODO)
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

> [Learn more](#TODO) about module styles

### Sass

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

* Use the [`Module`](https://github.com/One-Nexus/Cell/wiki/Module()) mixin
    * Pass the module's configuration as a Sass map for the only parameter
* The mixin should return your module's styles
* Wrap the `module` mixin inside a mixin named after the module
    * Add a parameter to the mixin for the module's configuration

```scss
@mixin accordion($config) {
    @include module($config) {
        ...
    }
}
```

#### Components

> [Learn more](#TODO) about components

* Use the [`Component`](https://github.com/One-Nexus/Cell/wiki/Component()) mixin
    * Mixin should should be called within the parent [`Module`](#TODO)
* The mixin should return your component's styles

```scss
@mixin accordion($config) {
    @include module($config) {
        @include component('panel') {
            ...
        }
        ...
    }
}
```

#### Modifiers

> [Learn more](#TODO) about modifiers

* Use the [`Modifier`](https://github.com/One-Nexus/Cell/wiki/Modifier()) mixin
* The mixin should return your modifier's styles
* Modifiers can also be included within [components](#TODO)
* Modifiers can be nested

```scss
@mixin accordion($config) {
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
}
```

### JavaScript

> Synergy uses [Polymorph](https://github.com/One-Nexus/Polymorph) for styling modules with JavaScript

* Styles should exist as a function
    * The `element` argument will be the DOM node of the module
    * The `config` argument will be the module's configuration object
    * The `globals` argument will be an object defined either by the [`module interface`](#TODO) or the `Window` ([learn more](#TODO))
* The function should return an object containing your module's styles

```js
const styles = (element, config, globals) => ({
    ...
});
```

#### Components

* Styles should exist as a function
    * The function should exist within the parent [`Module`](#TODO)
    * The only returned argument will be the DOM node of the component
* The function should return an object containing your component's styles

```js
const styles = (element, config, globals) => ({
    panel: panel => ({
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

Rather than grouping several style properties together to form the modifier styles, you can use the [`.hasModifier()` API](#TODO) to apply different values to individual properties depending on the presence of specified modifiers.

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

Synergy uses JavaScript to represent a module in the *interaction* realm.

> [Learn more](#TODO) about module interactions

> Synergy uses [sQuery](https://github.com/One-Nexus/Polymorph) for interacting with modules

* Interactions should exist as an Object
* Interactions should exist as methods of the object
    * Methods should accept a single parameter which represents the interaction [Event Object](https://developer.mozilla.org/en-US/docs/Web/API/Event)

```js
const interactions = {
    ...
}
```

### Components

* Components will typically be the `target` of the [Event Object](https://developer.mozilla.org/en-US/docs/Web/API/Event) from an [interaction](#TODO)
* In other cases, components can be retrieved from an event target as long as the component and the event target are both components of the same module
* Components can also be retrieved directly from the parent module

#### Retrieve From Event Target

Given the following interface of a module:

```xml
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

...then to get the `panel` component from the event target of a toggle function that we assume to be trigged by the `onClick` event handler of the `title` component (hence the event target will be the clicked `title` component), you can use the [`parent()`] method directly on the event target and pass `panel` as the parameter to return the DOM node of the corresponding `panel` component:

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

Rather than calling individual interactions directly on event handlers within the module's interface, you can define an *initialisation* function containing all of your module's interactions that accepts a single argument corresponding to the module's DOM node.

* The function should be assigned to the `init` property of the [module's interactions](#TODO) Object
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

```xml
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

...then to retrieve individual components from the parent module you can use the [`getComponent`](#TODO) and [`getComponents`](#TODO) methods:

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

### Modifiers

The following APIs exist on the prototype of Module/Component DOM elements rendered by Synergy to help interact with modifiers:

* [.addModifier()](#TODO)
* [.getModifiers()](#TODO)
* [.hasModifier()](#TODO)
* [.modifier()](#TODO)
* [.removeModifier()](#TODO)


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

> The interface realm is responsible for bringing all other realms together ([learn more](#TODO))

Synergy uses React to represent a module in the *interface* realm.

> [Learn more](#TODO) about module interfaces

> Synergy uses [Lucid](https://github.com/One-Nexus/Lucid) for rendering modules

* The interface should exist as a functional/stateless React component
* Return a [`<Module>`](#TODO) Higher-Order-Component

```jsx
const Accordion = (props) => (
    <Module name='accordion' {...props}>
        ...
    </Module>
);
```

### Components

* Use the [`<Component>`](#TODO) Higher-Order-Component
* The interface should exist within the parent [`Module`](#TODO)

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

* [Magic Method](#magic-method)
* [Muggle Method](#muggle-method)

### Magic Method

This is the recommended method as it allows for the creation of [themes](#TODO) and is generally more flexible and uses more white magic.

* Import the configuration, interactions and styles (if using JavaScript for styles)
* Create a [functional component](https://reactjs.org/docs/components-and-props.html#function-and-class-components) assigned to a constant named after the module (uppercase first letter is required as per [React's standard](https://reactjs.org/docs/jsx-in-depth.html#user-defined-components-must-be-capitalized))
* Return a [`<Module>`](#TODO) Higher-Order-Component containing the module's interface
* Assign each individual interaction to the functional component object (the [Spread Syntac](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) is useful for this)
* Assign the styles to a `styles` property attached to the functional component object
* Assign the config to a `config` property attached to the functional component object
* Assign a `defaultProps` object to the functional component object and pass a `name` key corresponding to the name of the functional component as well as any other [`default props`](https://reactjs.org/docs/typechecking-with-proptypes.html#default-prop-values) for your module
* Export the functional component

> See the [`<Module> Documentation`](#TODO) for more information

```jsx
import config from './configuration.js';
import interactions from './interactions.js';
import styles from './styles.js';

const Accordion = (props) => (
    <Module {...props}>
        ...
    </Module>
);

Object.assign(Accordion, {
    ...interactions, styles, config, defaultProps: {
        name: 'Accordion'
    }
});

export default Accordion;
```

* Attach the module to the `Window` object before attempting to use it

```js
import Accordion from './modules/accordion/accordion.jsx';

window.Accordion = Accordion;

const App = () => (
    <Accordion {...} />

    ...
)

export default App;
```

> You are now able to use `<Accordion />` anywhere in your app without importing it as it is available globally

In a more real scenario you will have multiple modules and may even have themes, in which case see the [`Synergy.theme()`](#TODO) method for a better DX.

### Muggle Method

This method uses less magic and is more declarative, but is also more limiting (the main limitation being no [themes](#TODO)).

* Import the configuration, interactions and styles (if using JavaScript for styles)
* Create a [functional component](https://reactjs.org/docs/components-and-props.html#function-and-class-components) assigned to a constant named after the module (uppercase first letter is required as per [React's standard](https://reactjs.org/docs/jsx-in-depth.html#user-defined-components-must-be-capitalized))
* Return a [`<Module>`](#TODO) Higher-Order-Component containing the module's interface
* Pass the `config` to the `config` prop
* Pass the [`init` interaction](#TODO) (if applicable) to the `init` prop
* Create an array containing `styles` and `config` and assign to the `styles` prop
* Export the functional component

> See the [`<Module> Documentation`](#TODO) for more information

```jsx
import config from './configuration.js';
import interactions from './interactions.js';
import styles from './styles.js';

const Accordion = (props) => (
    <Module config={config} init={interactions.init} styles={[styles, config]} {...props}>
        ...
    </Module>
);

export default Accordion;
```

###### Usage

```js
import Accordion from './modules/accordion/accordion.jsx';

const App = () => (
    <div>
        ...

        <Accordion {...} />

        ...
    </div>
)

export default App;
```