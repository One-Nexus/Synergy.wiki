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

A module's interactions are controlled by the [`interaction realm`](#TODO), typically as a separate `interactions.js` file.

> Synergy uses [sQuery](https://github.com/One-Nexus/Polymorph) for interacting with modules

## Creating an Interaction

> See the [Module Realms](#TODO) page for details on how to create an interaction

## Adding an Interaction to a Module

> See the [Lucid Wiki](https://github.com/One-Nexus/Lucid/wiki/Interactions#adding-an-interaction) for details on how to add an interaction to modules/components