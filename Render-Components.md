New in version 3.9: Render Synergy modules using React!


```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { Module, Component } from 'Synergy';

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

// Accordion content
const panels = [
    {title: 'foo', content: 'bar'},
    {title: 'fizz', content: 'buzz'},
];

// Render Accordion
ReactDOM.render(
    <Accordion panels={panels} modifiers={['foo', 'bar']} />, document.getElementById('react')
);
```