* [Overview](#overview)
* [The Interaction Interface](#the-interaction-interface)
* [Adding an Interaction (HTML + JS)](#adding-an-interaction-html--js)
* [Adding an Interaction (React/JSX)](#adding-an-interaction-reactjsx)

## Overview 

A `module interaction` is a method that is called when a defined `user interaction` occurs on a module or component.

Example interactions/methods:

* `toggle`
* `show`
* `hide`
* `open`
* `close`

Typically, a module interaction will either add or remove a [`modifier`](#TODO) on the target module/component.

###### Basic Example

Given the following markup:

```html
<div class="module1">
    <div class="module1_component">Call Method onClick</div>
</div>
```

And the following interaction/method:

```js
function method(event) {
    event.target.modifier('foo', 'set');
}
```

Calling the above method `onClick` of `module1_component` would yield the following HTML:

```html
<div class="module1">
    <div class="module1_component-foo">Call Method onClick</div>
</div>
```

## The Interaction Interface

The `interaction interface` (or _module interface_) is the interface which handles your modules' interactions. If your module has an interaction that occurs when the module is clicked, then the `module interface` would be whatever is handling the `click` event.

### Plain JavaScript Module Interface

```js
Synergy(moduleName, el => el.addEventListener(eventName, interaction, false));
```

###### Real Example

```js
// assumes the `toggle` interaction is in scope
Synergy('accordion', accordion => {
    accordion.component('title', title => {
        title.addEventListener('click', toggle, false);
    });
});
```

### JSX Module Interface

```jsx
<Module name='moduleName' eventName={interaction} />
```

###### Real Example

```jsx
// assumes the `toggle` interaction is in scope
<Module name='accordion'>
    <Component name="panel">
        <Component name="title" onClick={toggle}>foo</Component>
        <Component name="content">bar</Component>
    </Component>
    <Component name="panel">
        <Component name="title" onClick={toggle}>fizz</Component>
        <Component name="content">buzz</Component>
    </Component>
</Module>
```

## Adding an Interaction (HTML + JS)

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

> Define a method by creating a function, and then use the `Synergy()` function to target DOM elements and call the method when appropriate ([learn more](JavaScript#creating-a-module))

```js
// Toggle method
function toggle() {
    this.modifier('active', 'toggle');   
}

Synergy('accordion', accordion => {
    accordion.component('panel', panel => {
        panel.component('title', title => {
            title.addEventListener('click', toggle.bind(panel), false);
        });
    });
});
```

## Adding an Interaction (React/JSX)

A module `interaction method` can be added in several ways:

* [Import Existing Interaction Method](#import-existing-interaction-method)
* [Define New Interaction Method](#define-new-interaction-method)
* [Using Classes](#using-classes)
* [Using Classes with Dynamic Methods](#dynamic-methods--configuration)
* [No Method - Using React State & Refs](#using-react-state--refs)

#### Import Existing Interaction Method

```jsx
...
import { toggle } from './accordion.js';

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title" onClick={toggle}>{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);
```

What we are left with is the [`interaction interface`](Module-Interactions#the-interaction-interface) of the module, which calls the predefined methods when a suitable interaction has occurred on a module or component. This allows you to keep your interaction logic separate from your rendering logic, and let's you pass whatever methods you want to the `interaction interface`.

#### Define New Interaction Method

> Tip: get desired parent component from target via `event.target.closest('[data-component="componentName"]')`

```jsx
const toggle = event => {
    const panel = event.target.closest('[data-component="panel"]');

    panel.modifier('active', 'toggle');   
};

const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title" onClick={toggle}>{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);
```

#### Using Classes

###### Importing [Synergy Interaction Interface](#plain-javascript-module-interface)

> [Learn more](JavaScript#import-into-react-component) about this approach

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

###### Moving The Interaction Interface Into The React Component

> Without a [state and lifecycle](https://reactjs.org/docs/state-and-lifecycle.html), consider that this approach may be unnecessary 

```jsx
class Accordion extends React.Component {
    toggle(event) {
        const panel = event.target.closest('[data-component="panel"]');

        panel.modifier('active', 'toggle');
    }

    render() {
        return (
            <Module name='accordion' {...this.props}>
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

#### Dynamic Methods & Configuration

> [Learn how](JavaScript#exposing-the-methods) to expose methods to React components

```jsx
class Accordion extends Synergize {
    render() {
        // Outputs anything found under `window.Synergy.modules.accordion.config`
        console.log(this.config);

        // Outputs anything found under `window.Synergy.modules.accordion.methods`
        console.log(this.methods);

        // References a method from `this.methods` ex: `this.toggle` 
        console.log(this[method]);

        return (
            <Module name={this.config.name} {...this.props}>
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

#### Using React State & Refs

> The below example is just a proof-of-concept showing how to achieve the same functionality as a method by using native React tools, leaving Synergy to only handle the raw rendering the of HTML output.

```jsx
Accordion.defaultProps = {
    name: 'accordion'
};

class Accordion extends React.Component {
    constructor(props) {
        super(props);

        // Setup panels array
        this.panels = [];

        // Set default state
        this.state = { activePanel: null };
    }

    toggle(index) {
        this.setState({ 
            activePanel: (this.panels[index] === this.state.activePanel) ? null : this.panels[index]
        });
    }

    isActive(index) {
        return (this.panels[index] === this.state.activePanel) ? true : false;
    }

    render() {
        return (
            <Module {...this.props}>
                {this.props.panels.map(({ title, content }, index) => (
                    <Component name='panel' 
                        key={index} 
                        ref={ref => this.panels[index] = ref}
                        modifiers={this.isActive(index) ? 'active' : false}
                    >
                        <Component name='title' onClick={this.toggle.bind(this, index)}>
                            {title}
                        </Component>
                        <Component name='content'>{content}</Component>
                    </Component>
                ))}
            </Module>
        )
    }
}
```
