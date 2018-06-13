* [Overview](#overview)
* [Installation/Setup](#installationsetup)
* [Creating a Module](#creating-a-module)
* [API](#api)

## Overview

* Works on the DOM ([using React?](#exposing-the-methods))
* Used for finding and manipulating modules/components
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

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">
            <div class="accordion_toggle"></div> foo
        </div>
        <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">
            <div class="accordion_toggle"></div> fizz
        </div>
        <div class="accordion_content">buzz</div>
    </div>
</div>
```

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

```js
accordion({
    toggle: function() {
        ...
    }
})
```

Whilst we can't define methods in JSON, we can pass a reference to any function that exists. Imagine we have a setup where our method logic exists independently from the logic which calls it; our accordion `toggle` method might exist under the global `accordion.toggle` property.

```json
{
    "accordion": {
        "enableResolution": "768px",
        "toggle": "accordion.toggle"
    }
}
```

```js
function accordion(custom) {
    Synergy('accordion', (accordion, options) => {
        if (window.matchMedia(`(min-width: ${options.enableResolution})`).matches) {
            accordion.component('panel', panel => {
                panel.component('title', title => {
                    title.addEventListener('click', window[options.toggle].bind(panel), false);
                });
            });
        }
    }, defaults, custom);
}
```

What we are left with is the [`interaction interface`](Module-Interactions#the-interaction-interface) of the module, which calls the predefined methods when a suitable interaction has occurred on a module or component. This in turn allows for the clean separation of the module's methods, meaning different methods can be supplied to the same `interaction interface`.

#### Example

```html
<div class="moduleName">
    <div class="moduleName_component1">Component 1</div>
    <div class="moduleName_component2">Component 2</div>
    <div class="moduleName_component3">Component 3</div>
</div>
```

```js
import defaults from './moduleName.json';

function moduleName(custom) {
    Synergy('moduleName', (moduleName, options) => {
        moduleName.component('component1', target => {
            target.addEventListener('click', options.method1.bind(target), false);
        });

        moduleName.component('component2', target => {
            target.addEventListener('click', options.method2.bind(target), false);
        });

        moduleName.component('component3', target => {
            target.addEventListener('click', options.method3.bind(target), false);
        });
    }, defaults, custom);
}
```

```js
moduleName({
    method1: () => {
        ...
    },
    method2: () => {
        ...
    },
    method3: () => {
        ...
    }
});
```

###### Alternatively

> Assuming `moduleName.method1`, `moduleName.method2` and `moduleName.method1` are references to functions that are in scope

```js
moduleName({
    method1: moduleName.method1,
    method2: moduleName.method2,
    method3: moduleName.method3
});
```

###### Via Default Configuration (moduleName.json)

```json
{
    "moduleName": {
        "method1": "moduleName.method1",
        "method2": "moduleName.method2",
        "method3": "moduleName.method3"
    }
}
```

Of course, this is only hypothetical. You may still want to keep your methods localised within the module's JavaScript file and *not* have it as configuration (it is not recommended to store a module's methods as configuration), but still want to keep the rest of the configuration contained within a separate JSON file, especially if the values could also be useful in the module's corresponding Sass file (which is the main purpose of keeping a module's configuration contained within a JSON file).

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

> In the below code, `this.toggle` is a reference to `window.Synergy.modules.accordion.methods.toggle` thanks to `Synergize`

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

The `Synergy()` function accepts an input which will match one or more elements in the DOM, and a callback parameter will act upon each matched element.

### Parameters

The `Synergy()` function accepts 4 parameters:

* `els` {String|NodeList|HTMLElement} - The element(s) on which to call `callback`
* `callback` {function} - The function to call on each element matched by `els`
* `config` {Object} - Default confiuration to use for the function
* `custom` {Object} - Custom configuration to use when calling the function

```js
Synergy(els, callback, config, custom);
```

#### Parameter - `els`

The `els` parameter can either be a single HTML Element, a NodeList, or a string. If a NodeList is passed, the callback function will iterate on each element in the NodeList. To match all elements of a specific module, pass the module name as a string. A DOM query selector can also be passed as a string.

##### Examples

```html
<div class="foo" id="bar">...</div>
```

The below examples would all target the above HTML element:

```js
Synergy(document.getElementByID('bar'), function() {...});
Synergy(document.querySelectorAll('.foo'), function() {...});
Synergy('.foo', function() {...});
Synergy('foo', function() {...});
```

#### Parameter - `callback`

The callback parameter is a callback function with 3 paramaters available: `function(el, options, exports)`

##### Paramater - `el`

This will be a single HTML Element - if you passed a NodeList to the main function the callback will iterate through each element, accessed by this parameter.

##### Paramater - `options`

This returns a merged object of the objects retreived by the original `config` and `custom` parameters.

##### Paramater - `exports`

This returns the available [exports](#methods) of the Synergy module (currently ['modifier'](#method---modifiermodifier-operator) and ['component'](#method---componentcomponent-operator)).

##### Examples

```html
<div class="foo-buzz" id="bar">...</div>
```

```js
const defaults = {
    foo: 'fizz',
    bar: 2
};

Synergy('foo', function(el, options, exports) {

    console.log(options.foo); // returns 'qux'
    console.log(options.bar); // returns 2
    console.log(el.id); // returns 'bar'
    console.log(el.modifier('buzz')); // returns true

}, defaults, {foo: 'qux'});
```

#### Parameter - `config`

This is a JavaScript object containing any default configuration to use for the callback, which will get merged with the `custom` object.

#### Parameter - `custom`

This is a JavaScript object containing any default configuration to use for the callback, which will get merged with the `config` object.

### Methods

#### Method - `modifier(modifier, operator)`

##### Parameter - `modifier`

String - the modifier of interest

##### Parameter - `operator`

If this parameter is passed as either `set` or `unset`, the modifier will either be set or unset on the target element.

##### Examples

```html
<div class="foo-fizz-buzz">...</div>
```

```js
Synergy('foo').modifier('fizz'); // returns true
Synergy('foo').modifier('buzz'); // returns true
Synergy('foo').modifier('qux'); // returns false
Synergy('foo').modifier(); // returns ['fizz', 'buzz']
Synergy('foo').modifier('baz', 'set'); // sets new modifier of 'baz'
Synergy('foo').modifier('fizz', 'unset'); // unsets 'fizz' modifier
```

#### Method - `component(component, operator)`

##### Parameter - `modifier`

String - the component of interest

##### Parameter - `set`

If this parameter is passed as either `set` or `unset`, the component will either be set or unset on the target element.

##### Examples

```html
<div id="foo">
    <div class="foo_fizz" id="fooFizz"></div>
    <div class="foo_buzz" id="fooBuzz">...</div>
</div>
```

```js
const el_1 = document.getElementByID('foo');
const el_2 = document.getElementByID('fooFizz');

Synergy(el_1).component('fizz'); // returns HTML Element
Synergy(el_1).component('buzz'); // returns HTML Element
Synergy(el_1).component('qux'); // returns false
Synergy(el_2).component(); // returns ['fizz']
Synergy(el_1).component('baz', 'set'); // sets new component of 'baz'
Synergy(el_1).component('fizz', 'unset'); // unsets 'fizz' component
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