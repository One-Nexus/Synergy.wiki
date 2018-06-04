* [Overview](#overview)
* [Installation/Setup](#reviewsetup)
* [Creating a Module](#creating-a-module)
* [API](#api)

## Overview

* Render your Synergy Modules using React

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { Module, Component } from 'Synergy';

const Accordion = ({ name = 'accordion', panels, modifiers }) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title">{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);

// Accordion content
const panels = [
    {title: 'foo', content: 'bar'},
    {title: 'fizz', content: 'buzz'},
];

// Render Accordion
ReactDOM.render(
    <Accordion panels={panels} modifiers={['foo', 'bar]} />, 
    document.getElementById('react')
);
```

##### Output:

```html
<div class="accordion-foo-bar">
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

## Installation/Setup

> Head over to the [installation](Installation) page for installation instructions

To use Synergy in your project, simply import/require the relevant parts from 'Synergy':

###### Basic

```js
import { Module, Component } from 'Synergy';
```

###### Complete

```js
import { 
    Synergize, 
    Module, 
    Component, 
    Group, 
    Wrapper 
} from 'Synergy';
```

## Creating a Module

With Synergy imported, it's now possible to create a module using the Synergy JSX components:

```jsx
<Module name='accordion'>
    <Component name="panel">
        <Component name="title">Foo</Component>
        <Component name="content">Bar</Component>
    </Component>
    <Component name="panel">
        <Component name="title">fizz</Component>
        <Component name="content">buzz</Component>
    </Component>
</Module>
```

### Make Reusable and Configurable

> We've also added the ability to pass [`modifiers`](What-Is-a-Modifier)

```jsx
const Accordion = ({name = 'accordion', panels, modifiers}) => (
    <Module name={name} modifiers={modifiers}>
        {panels.map(({title, content}, index) => (
            <Component name="panel" key={index}>
                <Component name="title">{title}</Component>
                <Component name="content">{content}</Component>
            </Component>
        ))}
    </Module>
);
```

###### Usage

```html
<div id="react"></div>
```

```jsx
// Accordion content
const panels = [
    {title: 'foo', content: 'bar'},
    {title: 'fizz', content: 'buzz'},
];

// Render Accordion
ReactDOM.render(<Accordion panels={panels} />, document.getElementById('react'));
```

### Adding Interactions

> [learn More](Module-Interactions) about module interactions

A module `interaction method` can be added in several ways:

* [Import Interaction Method](#import-interaction-method)
* [Define Interaction Method](#define-interaction-method)
* [Using Classes](#using-classes)
* [Using Classes with Dynamic Methods](#dynamic-methods--configuration)
* [No Method - Using React State & Refs](#using-react-state--refs)

#### Import Interaction Method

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

#### Define Interaction Method

> Tip: get desired parent component from target via `event.target.closest.component(componentName)` (which would be the same as `event.target.closest('[data-component="componentName"]')`)

```jsx
const toggle = event => {
    const panel = event.target.closest.component('panel');
    const operator = panel.modifier('active') ? 'unset' : 'set';

    panel.modifier('active', operator);   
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

```jsx
Accordion.defaultProps = {
    name: 'accordion'
};

class Accordion extends React.Component {
    toggle(event) {
        const panel = event.target.closest.component('panel');
        const operator = panel.modifier('active') ? 'unset' : 'set';

        panel.modifier('active', operator); 
    }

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

#### Dynamic Methods & Configuration

> [Learn how](JavaScript#exposing-the-methods) to expose methods to React components

```jsx
Accordion.defaultProps = {
    name: 'accordion'
};

class Accordion extends Synergize {
    render() {
        // Outputs anything found under `window.Synergy.modules.accordion.config`
        console.log(this.config);

        // Outputs anything found under `window.Synergy.modules.accordion.methods`
        console.log(this.methods);

        // References a method from `this.methods` ex: `this.toggle` 
        console.log(this[method]);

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

What we are left with is essentially an `interaction interface` of the module, which calls the predefined methods when a suitable interaction has occurred on a module or component. This allows you to keep your interaction logic separate from your rendering logic, and let's you pass whatever methods you want to the `interaction interface`.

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

## API

* [`<Module>`](#module)
* [`<Component>`](#component)
* [`<Group>`](#group)
* [`<Wrapper>`](#wrapper)
* [`Synergize`](#synergize)

### `<Module>`

The `<Module>` component is what ultimately renders the module HTML.

#### Props

<table class="table">
    <thead>
        <tr>
            <th>Prop</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>name</td>
            <td>String</td>
            <td>The name of the module</td>
        </tr>
        <tr>
            <td>tag</td>
            <td>String</td>
            <td>HTML tag to use when rendering the module</td>
        </tr>
        <tr>
            <td>modifiers</td>
            <td>Array</td>
            <td>Modifiers to add to the rendered module</td>
        </tr>
        <tr>
            <td>className</td>
            <td>String</td>
            <td>CSS classes to add to the rendered module</td>
        </tr>
        <tr>
            <td>before</td>
            <td><a href="https://reactjs.org/docs/glossary.html#elements"><code>React&nbsp;Element</code></td>
            <td>Content to render before the module</td>
        </tr>
        <tr>
            <td>after</td>
            <td><a href="https://reactjs.org/docs/glossary.html#elements"><code>React&nbsp;Element</code></td>
            <td>Content to render after the module</td>
        </tr>
        <tr>
            <td>id</td>
            <td>String</td>
            <td>The `id` HTML attribute to add to the rendered module</td>
        </tr>
        <tr>
            <td>href</td>
            <td>String</td>
            <td>The `href` HTML attribute</td>
        </tr>
        <tr>
            <td>data&#8209;{attribute}</td>
            <td>String</td>
            <td>Any data-attribute</td>
        </tr>
        <tr>
            <td>on{event}</td>
            <td>Function</td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a></td>
        </tr>
    </tbody>
</table>

### `<Component>`

A component forms up with other components (typically) to form a Module.

```jsx
<Module name='myModule'>
    <Component name='myComponent'>...</Component>
    <Component name='myOtherComponent'>...</Component>
</Module>
```

#### Props

<table class="table">
    <thead>
        <tr>
            <th>Prop</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>name</td>
            <td>String</td>
            <td>The name of the component</td>
        </tr>
        <tr>
            <td>tag</td>
            <td>String</td>
            <td>HTML tag to use when rendering the module</td>
        </tr>
        <tr>
            <td>modifiers</td>
            <td>Array</td>
            <td>Modifiers to add to the rendered module</td>
        </tr>
        <tr>
            <td>className</td>
            <td>String</td>
            <td>CSS classes to add to the rendered module</td>
        </tr>
        <tr>
            <td>on{event}</td>
            <td>Function</td>
            <td>Any valid <a href="https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers">GlobalEventHandler</a></td>
        </tr>
        <tr>
            <td>{HTML Attribute}</td>
            <td>String</td>
            <td>Any valid HTML attribute</td>
        </tr>
    </tbody>
</table>

### `<Group>`

> This is an extension of the `<Component>` component

```jsx
<Group>
    <Module name='button'>Button</Module>
    <Module name='button'>Button</Module>
    <Module name='button'>Button</Module>
</Group>
```

###### Output

> Tip: if the `name` property of a Module is a valid HTML tag, then it will render as that tag

```html
<div class="button_group">
    <button class="button">Button</button>
    <button class="button">Button</button>
    <button class="button">Button</button>
</div>
```

### `<Wrapper>`

> This is an extension of the `<Component>` component

```jsx
<Wrapper>
    <Module name='header'>...</Module>
</Wrapper>
```

###### Output

```html
<div class="header_wrapper">
    <header class="header">...</header>
</div>
```

### `Synergize`

The `Synergize` class is used for retrieving exposed module methods and configuration.

```jsx
Accordion.defaultProps = {
    name: 'accordion'
};

class Accordion extends Synergize {
    constructor(props) {
        super(props);

        // Outputs anything found under `window.Synergy.modules.accordion.config`
        console.log(this.config);

        // Outputs anything found under `window.Synergy.modules.accordion.methods`
        console.log(this.methods);

        // References a method from `this.methods` ex: `this.toggle` 
        console.log(this[method]);
    }

    render() {
        return (
            ...
        )
    }
}
```