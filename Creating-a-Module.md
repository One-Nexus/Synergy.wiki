Taking the [60 second example](https://github.com/One-Nexus/Synergy/wiki#60-second-accordion-from-scratch) from the Wiki homepage as a starting point, we can see how Synergy can be further utilised.

> Want to use Sass to style your module instead of JavaScript? See the [Using Sass with Synergy](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy) page

```jsx
import React from 'react';
import '@onenexus/synergy';

const styles = () => ({
    title: {
        'background': 'DodgerBlue',
        'padding': '1em',
        'color': '#444444',
        ':hover': {
            'background': 'DeepSkyBlue',
            'color': 'white'
        },
        'active': {
            'background': 'LightSeaGreen',
            'color': 'white'
        }
    },

    content: content => ({
        'padding': '1em',
        'color': '#444444',
        'display': content.parent('panel').modifier('active') ? 'block' : 'none',
    })
});

const interactions = {
    toggle: event => event.target.parent('panel').modifier('active', 'toggle');
}

const Accordion = ({ panels }) => (
    <Module name='accordion' styles={styles}>
        {panels.map(({ title, content }, index) => (
            <Component name='panel' key={index}>
                <Component name='title' onClick={interactions.toggle}>
                    {title}
                </Component>

                <Component name='content'>{content}</Component>
            </Component>
        ))}
    </Module>
);

export default Accordion;
```

## Separate The Realms

> [Learn more about Module realms](https://github.com/One-Nexus/Synergy/wiki/Module-Realms)

The first thing to do is to separate the code into individual realms.

```
|-- modules
|   |-- accordion
|   |   |-- accordion.jsx
|   |   |-- configuration.js
|   |   |-- interactions.js
|   |   |-- styles.js
```

Each file within the `accordion` directory represents the module in different realms, with the `interface` realm tying them together. 

An alternative approach might be structuring the accordion files like so:

```
modules/
|    |-- accordion/
|    |    |-- assets/
|    |    |    |-- interactions.js
|    |    |    |-- configuration.js
|    |    |    |-- styles.js
|    |    |-- accordion.jsx
```

###### modules/accordion/assets/configuration.js

> [Learn more about module configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration)

* Configuration should exist as a function
* The function should return an object representing your module's configuration
* The returned object should contain a `name` key whose value is the name of the module

```js
export default () => ({
    'name': 'accordion'
})
```

###### modules/accordion/assets/interactions.js

> [Learn more about module interactions](https://github.com/One-Nexus/Synergy/wiki/Interactions)

```js
export default {
    toggle
}

export function toggle(event) {
    event.target.parent('panel').modifier('active', 'toggle');
}
```

###### modules/accordion/assets/styles.js

> [Learn more about module styles](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules)

* Styles should exist as a function
    * The `element` argument will be the DOM node of the module
    * The `config` argument will be the module's configuration object
* The function should return an object containing your module's styles

```js
export default (element, config) => {
    return {
        title: {
            'background': 'DodgerBlue',
            'padding': '1em',
            'color': '#444444',
            ':hover': {
                'background': 'DeepSkyBlue',
                'color': 'white'
            },
            'active': {
                'background': 'LightSeaGreen',
                'color': 'white'
            }
        },

        content: content => ({
            'padding': '1em',
            'color': '#444444',
            'display': content.parent('panel').modifier('active') ? 'block' : 'none',
        })
    }
}
```

## Isolate Configurable Styles

> See the [CSS at Scale: Cosmetic vs Layout Properties](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/CSS-at-Scale:-Cosmetic-vs-Layout-Properties) article for more information

One of the main features of Synergy is the ability to dynamically retrieve CSS values from configuration and apply them to your module. This feature should be utilised to apply [cosmetic CSS properties](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/CSS-at-Scale:-Cosmetic-vs-Layout-Properties#the-separation) to your modules/components.

Isolating the configurable styles from `styles.js` and moving them to `configuration.js` leaves us with:

###### modules/accordion/assets/configuration.js

```js
export default (theme) => ({
    'name': 'accordion',

    title: {
        'background': 'DodgerBlue',
        'padding': '1em',
        'color': '#444444',
        ':hover': {
            'background': 'DeepSkyBlue',
            'color': 'white'
        },
        'active': {
            'background': 'LightSeaGreen',
            'color': 'white'
        }   
    },

    content: {
        'padding': '1em',
        'color': '#444444'
    }
})
```

###### modules/accordion/assets/styles.js

* Instead of returning an object we now instead return an array, and pass `config` as the first value
    * This essentially tells Synergy to retreive styles from configuration

```js
export default (element, config) => {
    return [config, {
        content: content => ({
            'display': content.parent('panel').modifier('active') ? 'block' : 'none',
        })
    }]
}
```

Viewing certain CSS properties (depending on context) as configuration allows them to be isolated from the source code, keeping the source styles for layout/logic CSS properties only.

## Synergize The Realms

Alone, each realm is of little use to anyone - it's only when they come together to create a Synergy Module that they start to shine. The *interface* realm (`accordion.jsx`) is ultimately responsible for tying everything together and exporting the complete module.

> [Learn more about module interfaces](https://github.com/One-Nexus/Synergy/wiki/Module-Interface)

* [Magic Method](#magic-method)
* [Muggle Method](#muggle-method)

### Magic Method

This is the recommended method as it allows for the creation of [themes](https://github.com/One-Nexus/Synergy/wiki/Themes) and is generally more flexible and has more white magic.

* Import the configuration, interactions and styles (if using JavaScript for styles) into the interface (`accordion.jsx`)
* Create a [functional component](https://reactjs.org/docs/components-and-props.html#function-and-class-components) assigned to a constant named after the module (uppercase first letter is required as per [React's standard](https://reactjs.org/docs/jsx-in-depth.html#user-defined-components-must-be-capitalized))
* Return a [`<Module>`](https://github.com/One-Nexus/Lucid/wiki/Module) Higher-Order-Component containing the module's [interface](https://github.com/One-Nexus/Synergy/wiki/Module-Interface)
* Assign each individual interaction to the functional component object (the [Spread Syntac](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) is useful for this)
* Assign the styles to a `styles` property attached to the functional component object
* Assign the config to a `config` property attached to the functional component object
* Assign a `defaultProps` object to the functional component object and pass a `name` key corresponding to the name of the functional component as well as any other [`default props`](https://reactjs.org/docs/typechecking-with-proptypes.html#default-prop-values) for your module

> See the [`<Module> Documentation`](https://github.com/One-Nexus/Lucid/wiki/Module) for more information

###### modules/accordion/accordion.jsx

```jsx
import config from './assets/configuration.js';
import interactions from './assets/interactions.js';
import styles from './assets/styles.js';

const Accordion = ({ panels, ...props }) => (
    <Module {...props}>
        {panels.map(({ title, content }, index) => (
            <Component name='panel' key={index}>
                <Component name='title' onClick={interactions.toggle}>
                    {title}
                </Component>

                <Component name='content'>{content}</Component>
            </Component>
        ))}
    </Module>
);

Object.assign(Accordion, {
    ...interactions, styles, config, defaultProps: {
        name: 'Accordion'
    }
});

export default Accordion;
```

* Assign the module to the `window` object before attempting to use it

```js
import Accordion from './modules/accordion/accordion.jsx';

Object.assign(window, {
    Accordion
});

const App = () => (
    <div>
        ...

        <Accordion {...} />

        ...
    </div>
)

export default App;
```

> You are now able to use `<Accordion />` anywhere else in your app without importing it as it is available globally

In a more real scenario you will have multiple modules and may even have themes, in which case see the [`Synergy.theme()`](https://github.com/One-Nexus/Synergy/wiki/Themes#synergytheme) method for a better DX.

### Muggle Method

This method uses less magic and is more declarative, but is also more limiting (the main limitation being no [themes](https://github.com/One-Nexus/Synergy/wiki/Themes)).

* Import the configuration, interactions and styles (if using JavaScript for styles) into the interface (`accordion.jsx`)
* Create a [functional component](https://reactjs.org/docs/components-and-props.html#function-and-class-components) assigned to a constant named after the module (uppercase first letter is required as per [React's standard](https://reactjs.org/docs/jsx-in-depth.html#user-defined-components-must-be-capitalized))
* Return a [`<Module>`](https://github.com/One-Nexus/Lucid/wiki/Module) Higher-Order-Component containing the module's [interface](https://github.com/One-Nexus/Synergy/wiki/Module-Interface)
* Pass `config` to the `config` prop
* Pass the [`init` interaction](https://github.com/One-Nexus/Synergy/wiki/Interactions#init-method) (if applicable) to the `init` prop
* Create an array containing `styles` and `config` and assign to the `styles` prop
* Export the functional component

> See the [`<Module> Documentation`](https://github.com/One-Nexus/Lucid/wiki/Module) for more information

###### modules/accordion/accordion.jsx

```jsx
import config from './configuration.js';
import interactions from './interactions.js';
import styles from './styles.js';

const Accordion = (props) => (
    <Module config={config} init={interactions.init} styles={styles} {...props}>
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