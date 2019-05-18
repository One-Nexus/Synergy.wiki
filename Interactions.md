One of the most powerful aspects of Synergy is the ability to interact with modules. Whilst Synergy uses React for rendering modules, it allows you to still use plain JavaScript to handle UI interactions. In other words, you don't need to utilise a React component's [State & Lifecycle](https://reactjs.org/docs/state-and-lifecycle.html) for UI interactions.

> See the [State Driven DOM Changes vs UI Driven DOM Changes](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/State-Driven-DOM-Changes-vs-UI-Driven-DOM-Changes) article for more information

An `interaction` is a method that is called when a defined user interaction occurs on a module or component.

Example interactions/methods:

* `toggle`
* `show`
* `hide`
* `open`
* `close`

Typically, an interaction will either add or remove a modifier on the target module/component to toggle a different UI state (open, visible etc...).

A module's interactions are controlled by the [`interaction realm`](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#interactions), typically as a separate `interactions.js` file.

> Synergy uses [sQuery](https://github.com/One-Nexus/sQuery) for interacting with modules

## Creating an Interaction

> See the [Lucid Wiki](https://github.com/One-Nexus/Lucid/wiki/Interactions#adding-an-interaction) for more information

An interaction is really just a function that updates the DOM based on some user interaction (event), such as a click event. Synergy recommends adding all of your module interactions to an object exported by an `interactions.js` file, that would then be imported in the module's [interface](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#interface):

```
|-- modules
|   |-- accordion
|   |   |-- accordion.jsx
|   |   |-- configuration.js
|   |   |-- interactions.js
|   |   |-- styles.js
```

###### modules/accordion/interactions.js

```js
export default {
    open: event => {
        ...
    },
    close: event => {
        ...
    },
    toggle: event => {
        ...
    }
}
```

###### modules/accordion/accordion.jsx

* interactions can be added to events such as `onClick` ([learn more](https://reactjs.org/docs/handling-events.html))

```jsx
import interactions from './interactions';

const Accordion = ({ panels }) => (
    <Module name='accordion'>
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

### sQuery

Synergy uses [sQuery](https://github.com/One-Nexus/sQuery) for manipulating modules, and adds the following methods to the Element and NodeList prototypes:

* [.add()](https://github.com/One-Nexus/sQuery/wiki/.addModifier())
* [.addModifier()](https://github.com/One-Nexus/sQuery/wiki/.addModifier())
* [.component()](https://github.com/One-Nexus/sQuery/wiki/.component())
* [.components()](https://github.com/One-Nexus/sQuery/wiki/.component())
* [.find()](https://github.com/One-Nexus/sQuery/wiki/.find())
* [.getComponent()](https://github.com/One-Nexus/sQuery/wiki/.getComponent())
* [.getComponents()](https://github.com/One-Nexus/sQuery/wiki/.getComponents())
* [.getModifiers()](https://github.com/One-Nexus/sQuery/wiki/.getModifiers())
* [.getModules()](https://github.com/One-Nexus/sQuery/wiki/.getModules())
* [.getSubComponent()](https://github.com/One-Nexus/sQuery/wiki/.getSubComponent())
* [.getSubComponents()](https://github.com/One-Nexus/sQuery/wiki/.getSubComponents())
* [.has()](https://github.com/One-Nexus/sQuery/wiki/.hasModifier())
* [.hasModifier()](https://github.com/One-Nexus/sQuery/wiki/.hasModifier())
* [.is()](https://github.com/One-Nexus/sQuery/wiki/.is())
* [.isComponent()](https://github.com/One-Nexus/sQuery/wiki/.isComponent())
* [.isModule()](https://github.com/One-Nexus/sQuery/wiki/.isModule())
* [.modifier()](https://github.com/One-Nexus/sQuery/wiki/.modifier())
* [.module()](https://github.com/One-Nexus/sQuery/wiki/.module())
* [.modules()](https://github.com/One-Nexus/sQuery/wiki/.module())
* [.parent()](https://github.com/One-Nexus/sQuery/wiki/.parent())
* [.remove()](https://github.com/One-Nexus/sQuery/wiki/.removeModifier())
* [.removeModifier()](https://github.com/One-Nexus/sQuery/wiki/.removeModifier())
* [.setComponent()](https://github.com/One-Nexus/sQuery/wiki/.setComponent())
* [.subComponent()](https://github.com/One-Nexus/sQuery/wiki/.subComponent())
* [.subComponents()](https://github.com/One-Nexus/sQuery/wiki/.subComponent())
* [.toggleModifier()](https://github.com/One-Nexus/sQuery/wiki/.toggleModifier())
* [.unsetComponent()](https://github.com/One-Nexus/sQuery/wiki/.unsetComponent())

###### Example

The below is an example of a `toggle` method for a hypothetical `accordion` module that would be called from a click event:

```js
export default {
    open: event => {
        ...
    },
    close: event => {
        ...
    },
    toggle: event => {
        // use `parent` method to get parent panel component from the clicked event target
        const panel = event.target.parent('panel');

        // use `modifier` method to toggle active modifier
        panel.modifier('active', 'toggle');
    }
}
```

### Init Method

The `init` method, if it exists, can be called dynamically on your module when it renders by passing it to the `init` prop of your module. The `init` method accepts a single argument that will be the DOM element of the rendered module.

```jsx
import interactions from './interactions';

const Accordion = ({ panels }) => (
    <Module name='accordion' init={interactions.init}>
        ...
    </Module>
);

export default Accordion;
```