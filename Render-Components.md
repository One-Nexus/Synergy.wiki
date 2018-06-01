* [Overview](#TODO)
* [Installation/Setup](#TODO)
* [Creating a Module](#TODO)
* [API](#TODO)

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

> We've also added the ability to pass [`modifiers`](#TODO)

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

> [learn More](#TODO) about module interactions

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

###### Or Define Your Own

```jsx
const toggle = target => {
    ...    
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

### Using Classes

```jsx
Accordion.defaultProps = {
    name: 'accordion'
};

class Accordion extends React.Component {
    toggle(target) {
        ...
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

### Dynamic Methods & Configuration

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

## API

* [`Synergize`](#TODO)
* [`<Module>`](#TODO)
* [`<Component>`](#TODO)
* [`<Group>`](#TODO)
* [`<Wrapper>`](#TODO)

### `Synergize`

### `<Module>`

### `<Component>`

### `<Group>`

### `<Wrapper>`