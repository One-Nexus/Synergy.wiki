<img height="56px" src="http://www.onenexus.io/synergy/github-javascript-logo.png" />

* [Overview](#overview)
* [Installation/Setup](#installationsetup)
* [Creating a Module](#creating-a-module)
* [API](#api)

## Overview

* Works on the DOM ([using React?](#exposing-the-methodsinteractions))
* Used for finding and manipulating [modules](What-Is-a-Module)/[components](What-Is-a-Component)
* Works on DOM elements that follow the naming convention `module_component-modifier` (by default - [can be customized](#global-synergy-object))

```js
// Find all accordion panels without Synergy:
var panels = document.querySelectorAll('.accordion_panel');

// Find all accordion panels with Synergy:
var panels = Synergy('accordion').component('panel');
```

## Installation/Setup

> Head over to the [installation](Installation) page for installation instructions

To use Synergy in your project, simply import/require the `Synergy` function into your project:

```js
import { Synergy } from 'Synergy';
```

### Global Synergy Object

If it exists, Synergy will make use of properties which exist in the global `Synergy.config` object; so you can define this yourself before calling Synergy.

<table>
    <thead>
        <tr>
            <th>Variable</th>
            <th>Default Value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>modifier-glue</code></td>
            <td>'-'</td>
            <td>The glue used to append modifiers to a selector</td>
        </tr>
        <tr>
            <td><code>component-glue</code></td>
            <td>'_'</td>
            <td>The glue to use to append components to a selector</td>
        </tr>
    </tbody>
</table>

```js
Synergy.config = {
    'modifier-glue': '-',
    'component-glue': '_'
}

// Matches the selector `.accordion_panel`
var panels = Synergy('accordion').component('panel');

Synergy.config['component-glue'] = '__';

// Now matches the selector `.accordion__panel`
var panels = Synergy('accordion').component('panel');
```

## Creating a Module

With Synergy imported, it's now possible to create a module:

###### The Markup

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">foo</div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">fizz</div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

###### The [Interaction Interface](Module-Interactions#the-interaction-interface):

```js
Synergy('accordion', accordion => {
    accordion.component('panel', panel => {
        panel.component('title', title => {
            title.addEventListener('click', toggle.bind(panel), false);
        });
    });
});

function toggle() {
    ...
}
```

In order to demonstrate configuration, we will cause the functionality to take effect only when the browser width is a certain value:

```js
Synergy('accordion', accordion => {
    if (window.matchMedia('(min-width: 768px)').matches) {
        accordion.component('panel', panel => {
            panel.component('title', title => {
                title.addEventListener('click', toggle.bind(panel), false);
            });
        });
    }
});

function toggle() {
    ...
}
```

### Make reusable and configurable

```js
function accordion(options) {
    Synergy('accordion', accordion => {
        if (window.matchMedia(`(min-width: ${options.enableResolution})`).matches) {
            accordion.component('panel', panel => {
                panel.component('title', title => {
                    title.addEventListener('click', toggle.bind(panel), false);
                });
            });
        }
    });
}

function toggle() {
    ...
}
```

###### Usage

```js
accordion({
    enableResolution: '768px'
});
```

### Adding Default Options

```js
const defaults = {
    enableResolution: '768px'
};

function accordion(custom) {
    Synergy('accordion', (accordion, options) => {
        if (window.matchMedia(`(min-width: ${options.enableResolution})`).matches) {
            accordion.component('panel', panel => {
                panel.component('title', title => {
                    title.addEventListener('click', toggle.bind(panel), false);
                });
            });
        }
    }, defaults, custom);
}

function toggle() {
    ...
}
```

###### Usage

```js
accordion();
```

###### With custom options

```js
accordion({
    enableResolution: '960px'
})
```

### Moving configuration to JSON

> This allows the module's corresponding Sass file to also have access to it

###### accordion/accordion.json

```json
{
    "accordion": {
        "enableResolution": "768px"
    }
}
```

###### accordion/accordion.js

```js
import defaults from './accordion.json';

function accordion(custom) {
    Synergy('accordion', (accordion, options) => {
        if (window.matchMedia(`(min-width: ${options.enableResolution})`).matches) {
            accordion.component('panel', panel => {
                panel.component('title', title => {
                    title.addEventListener('click', toggle.bind(panel), false);
                });
            });
        }
    }, defaults, custom);
}

function toggle() {
    ...
}
```

### Import Into React Component

If using react, you can import the [`interaction interface`](Module-Interactions#the-interaction-interface) with some slight tweaking into your React component and call it in [`componentDidMount`](https://reactjs.org/docs/react-component.html#componentdidmount):

###### accordion.js

```js
import defaults from './accordion.json';

function accordion(element, custom) {
    Synergy(element, (accordion, options) => {
        if (window.matchMedia(`(min-width: ${options.enableResolution})`).matches) {
            accordion.component('panel', panel => {
                panel.component('title', title => {
                    title.addEventListener('click', toggle.bind(panel), false);
                });
            });
        }
    }, defaults, custom);
}

function toggle() {
    ...
}
```

###### accordion.jsx

```jsx
import accordion from 'accordion.js';

class Accordion extends React.Component {
    componentDidMount() {
        accordion(ReactDOM.findDOMNode(this));
    }

    render() {
        return (
            <Module name='accordion' {...this.props}>
                {this.props.panels.map(({ title, content }, index) => (
                    <Component name='panel' key={index}>
                        <Component name='title'>{title}</Component>
                        <Component name='content'>{content}</Component>
                    </Component>
                ))}
            </Module>
        )
    }
}
```

### Isolating The Methods/Interactions

> [Learn more](Module-Interactions) about module interactions

```js
function accordion(custom) {
    Synergy('accordion', (accordion, options) => {
        if (window.matchMedia(`(min-width: ${options.enableResolution})`).matches) {
            accordion.component('panel', panel => {
                panel.component('title', title => {
                    title.addEventListener('click', options.toggle.bind(panel), false);
                });
            });
        }
    }, defaults, custom);
}
```
This now allows for the clean separation of the module's methods, meaning different methods can be supplied to the same `interaction interface`.

```js
accordion({
    toggle: function() {
        ...
    }
})
```

### Exposing The Methods/Interactions

> [Learn more](Module-Interactions) about module interactions

If using Synergy with React ([learn more](Using-With-React)), you can expose your module methods to the global `Synergy` object, where they can be dynamically read by the corresponding React component (or indeed anywhere). This means we can remove the `Synergy()` function (the [`interaction interface`](Module-Interactions#the-interaction-interface)) from the `accordion` function, and instead use it to define the methods/interactions:

###### accordion.js

```js
function accordion() {
    let methods = {};

    methods.toggle = event => {
        ...
    }

    // `window.Synergy.modules` must already be
    // defined as an object before setting this
    window.Synergy.modules.accordion = { methods };
}
```

```js
// Call the `accordion` function before rendering the accordion
// in order to attach the interactions to the Window
accordion();

ReactDOM.Render(...);
```

###### accordion.jsx

> In the below code, `this.toggle` is a reference to `window.Synergy.modules.accordion.methods.toggle` thanks to [`Synergize`](Using-With-React#synergize)

```jsx
class Accordion extends Synergize {
    render() {
        return (
            <Module {...this.props}>
                {this.props.panels.map(({ title, content }, index) => (
                    <Component name='panel' key={index}>
                        <Component name='title' onClick={this.toggle}>{title}</Component>
                        <Component name='content'>{content}</Component>
                    </Component>
                ))}
            </Module>
        )
    }
}
```

We have now isolated the [`interaction interface`](Module-Interactions#the-interaction-interface) into a React component, leaving the JavaScript file with just the module methods (which will be called when the appropriate interaction occurs as defined by the interface).

Of course, this is only if you want to have dynamic methods defined by a separate `accordion.js` file that are passed through the `Window`; there is nothing stopping you from deleting `accordion.js` and moving the methods to `accordion.jsx` (which, if you are using React, would probably make sense), allowing you to use a [functional stateless component (FSC)](https://javascriptplayground.com/functional-stateless-components-react/) instead of using a class with the `Synergize` wrapper:

```jsx
const interactions = {
    toggle: event => {
        ...
    }
}

const Accordion = ({ panels, ...props }) => (
    <Module name='accordion' {...props}>
        {panels.map(({ title, content }, index) => (
            <Component name='panel' key={index}>
                <Component name='title' onClick={interactions.toggle}>{title}</Component>
                <Component name='content'>{content}</Component>
            </Component>
        ))}
    </Module>
);
```

### Exposing The Config

You can also expose the module's config to the global `Synergy` object where it can be read by the corresponding React component (or indeed anywhere).

```js
import defaults from './accordion.json';

function accordion(custom) {
    const config = {...defaults, ...custom}

    let methods = {};

    methods.toggle = event => {
        ...
    }

    window.Synergy.modules.accordion = { methods, config };
}
```

```js
// Call the `accordion` function before rendering the accordion
accordion({
    enableResolution: '600px'
});

ReactDOM.Render(...);
```

###### accordion.jsx

```jsx
class Accordion extends Synergize {
    render() {
        // retrieves the value from the `window.Synergy.modules.accordion.config` object
        console.log(this.config);

        // returns '600px'
        console.log(this.config.enableResolution);

        return (
            ...
        )
    }
}
```

## API

> API for the `Synergy()` function - [looking for the React API?](Using-With-React#api)

* [Function Parameters](#parameters)
* [Methods](#methods)

### Parameters

The `Synergy()` function accepts the following parameters:

* [`els`](#parameter---els) {String|NodeList|HTMLElement} - The element(s) on which to call `callback`
* [`callback`](#parameter---callback) {function} - The function to call on each element matched by `els`
* [`config`](#parameter---config) {Object} - Default confiuration to use for the function
* [`custom`](#parameter---custom) {Object} - Custom configuration to use when calling the function
* [`parser`](#parameter---parser) {Object} - Custom function to process merged configuration

```js
Synergy(els, callback, config, custom, parser);
```

#### Parameter - `els`

The `els` parameter can either be a single HTML Element, a NodeList, or a string. If a NodeList is passed, the callback function will iterate on each element in the NodeList. To match all elements of a specific module, pass the module name as a string. A DOM query selector can also be passed as a string.

##### Examples

```html
<div class="foo" id="bar">...</div>
```

The below examples would all target the above HTML element:

```js
Synergy(document.getElementByID('bar'), el => {...});
Synergy(document.querySelectorAll('.foo'), el => {...});
Synergy('.foo', el => {...});
Synergy('foo', el => {...});
```

#### Parameter - `callback`

The callback parameter is a callback function with the following parameters available:

###### Paramater - `el`

This will be a single HTML Element - if you passed a NodeList to the main function the callback will iterate through each element, accessed by this parameter.

###### Paramater - `options`

This returns a merged object of the objects retrieved by the original `config` and `custom` parameters.

##### Examples

```html
<div class="foo-buzz" id="bar">...</div>
```

```js
const defaults = {
    foo: 'fizz',
    bar: 2
};

Synergy('foo', function(el, options) {
    console.log(options.foo); // returns 'qux'
    console.log(options.bar); // returns 2
    console.log(el.id); // returns 'bar'
    console.log(el.modifier('buzz')); // returns true
}, defaults, {foo: 'qux'});
```

#### Parameter - `config`

This is a JavaScript object containing any default configuration to use for the callback, which will get merged with the `custom` object.

#### Parameter - `custom`

This is a JavaScript object containing any custom configuration to use for the callback, which will get merged with the `config` object.

#### Parameter - `parser`

The values of `config` and `custom` become merged to form `options` in the `callback` function. The values can be parsed through a custom function before returning them to you as `options`. 

##### Example

> The first parameter is the merged config

```js
// Convert all string values to lower case
function parser(config) {
    for (let option in config) {
        if (typeof config[option] === 'string') {
            config[option] = config[options].toLowerCase();
        }
    }

    return config;
}

Synergy('foo', function(el, options) {
    // all values in `options` will now be lowercase
    ...
}, defaults, custom, parser);
```

### Methods

* [Modifier](#method---modifiermodifier-operatorcallback)
* [Component](#method---componentcomponent-operatorcallback)

#### Method - `modifier(modifier, [operator|callback])`

###### Parameter - `modifier`

String - the modifier of interest

* If the target element contains any children with the passed modifier, they will be returned; otherwise, and if the `[operator|callback]` parameter is not passed, a boolean will be returned stating whether or not the target element has the passed modifier

###### Parameter - `[operator|callback]`

* If this parameter is passed as either `add` or `remove`, the modifier will either be added to or removed from the target element
* If this parameter is passed as either `set` or `unset`, the modifier will either be set or unset on the target element
* If this parameter is passed as `isSet`, a boolean will be returned stating whether or not the target element has the passed modifier
* If this parameter is passed as a function reference (a callback), then the callback will be called on any child elements matched by the modifier query

##### Examples

```html
<div id="alpha" class="foo-bar">
    <div id="beta" class="foo-fizz-buzz">...</div>
</div>
```

```js
Synergy('#beta').modifier('fizz'); // returns true
Synergy('#beta').modifier('buzz'); // returns true
Synergy('#beta').modifier('qux'); // returns false
Synergy('#beta').modifier(); // returns ['fizz', 'buzz']
Synergy('#beta').modifier('baz', 'add'); // adds new modifier of `baz`
Synergy('#beta').modifier('fizz', 'remove'); // removes `fizz` modifier

Synergy('#alpha').modifier('fizz'); // returns `#beta` DOM element
Synergy('#alpha').modifier('fizz', 'isSet'); // returns false
Synergy('#alpha').modifier('bar'); // returns true

// adds `qux` modifier to `#beta` element (all children with 'fizz' modifier)
Synergy('#alpha').modifier('fizz', el => el.modifier('qux', 'add'));
```

#### Method - `component(component, [operator|callback])`

###### Parameter - `component`

String - the component of interest

* If the `[operator|callback]` parameter is not passed and the target element contains any children that match the passed component, they will be returned, otherwise a boolean will be returned stating whether or not the target element is set as the passed component

###### Parameter - `[operator|callback]`

* If this parameter is passed as either `add` or `remove`, the target element will either be set or unset as the passed component
* If this parameter is passed as either `set` or `unset`, the target element will either be set or unset as the passed component
* If this parameter is passed as `isSet`, a boolean will be returned stating whether or not the target element is set as the passed component
* If this parameter is passed as a function reference (a callback), then the callback will be called on any child elements matched by the `component` query

##### Examples

```html
<div id="alpha" class="foo">
    <div id="beta" class="foo_fizz"></div>
    <div id="gamma" class="foo_buzz">...</div>
</div>
```

```js
Synergy('#alpha').component('fizz'); // returns `beta` HTML Element
Synergy('#alpha').component('buzz'); // returns `gamma` HTML Element
Synergy('#alpha').component('qux'); // returns false
Synergy('#beta').component(); // returns ['fizz']
Synergy('#beta').component('fizz'); // returns true
Synergy('#alpha').component('baz', 'set'); // sets new component of `baz`
Synergy('#alpha').component('fizz', 'unset'); // unsets `fizz` component (element is now root module)

// adds `large` modifier to `#gamma` element (all child `buzz` components)
Synergy('#alpha').component('buzz', el => el.modifier('large', 'add'));
```

A useful tip is to add the `component` and `modifier` methods to the `Element` prototype:

```js
Element.prototype.component = function(component, operator) {
    return Synergy(this).component(component, operator, this);
};

Element.prototype.modifier = function(modifier, operator) {
    return Synergy(this).modifier(modifier, operator, this);
};
```

Now instead of:

```js
Synergy(document.getElementById('foo')).modifier(...);
```

You can simply do:

```js
document.getElementById('foo').modifier(...);
```