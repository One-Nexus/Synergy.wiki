* [Overview](#overview)
* [Adding an Interaction](#adding-an-interaction)
* [Init Function](#init-function)

## Overview 

An `interaction` is a function that is called when a defined user interaction occurs on a module or component.

Example interactions/methods:

* `toggle`
* `show`
* `hide`
* `open`
* `close`

Typically, an interaction will either add or remove a [modifier](https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modifiers) on the target module/component to toggle a different UI state (open, visible etc...).

[React Hooks](https://reactjs.org/docs/hooks-intro.html) render any need to abstract interactions into their own realm redundant. Whilst Synergy [_can_ be used this way](https://github.com/One-Nexus/Lucid/wiki/Interactions#adding-an-interaction), [it's not recommended](https://github.com/One-Nexus/Synergy/issues/23). The interaction layer can comfortably exist within the [interface realm](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#interface) thanks to the simplicity of the hooks API.

## Adding an Interaction

An interaction can be handled using native DOM methods, or by using [React Hooks](https://reactjs.org/docs/hooks-intro.html). It's recommended to use React Hooks to follow React's best practices.

### Example Using React Hooks

* Requires the [`useState` Hook](https://reactjs.org/docs/hooks-state.html)
* State (`isOpen`) is passed to `open` parameter
    * This parameter acts as a [`modifier`](https://github.com/One-Nexus/Lucid/Adding-Modifiers)
* The `setState` function (`toggle`) is called on the user-driven event (`onClick`), updating the state to the opposite of what it previously was (`!isOpen`), effectivelly "toggling" the accordion panel

```jsx
const Accordion = ({ panels }) => (
  <Module name='accordion' styles={styles}>
    {panels.map(({ heading, content }) => {
      const [isOpen, toggle] = useState(false);

      return (
        <Component name='panel' open={isOpen}>
          <Component name='heading' onClick={() => toggle(!isOpen)}>{heading}</Component>
          <Component name='content'>{content}</Component>
        </Component>
      );
    })}
  </Module>
);
```

### Example Using Native DOM Methods

> This is not recommended because it manipulates the DOM directly; if React ever re-renders your component, its virtual DOM will be out-of-sync with the real DOM which can manifest in undesired ways

> This example uses `setter` [sQuery](https://github.com/One-Nexus/sQuery) methods (i.e `toggleModifier`) that are not part of Synergy

```jsx
const toggle = event => {
  event.target.parent('panel').toggleModifier('open');
};

const Accordion = ({name = 'accordion', panels, modifiers}) => (
  <Module name={name} modifiers={modifiers}>
    {panels.map(({title, content}) => (
      <Component name='panel'>
        <Component name='title' onClick={toggle}>{title}</Component>
        <Component name='content'>{content}</Component>
      </Component>
    ))}
  </Module>
);
```

## Init Function

You can pass a function to be called upon the DOM element of your rendered module. The `init` function accepts a single parameter that will be the DOM element of the rendered module. This is useful, for example, for calling third party plugins on your modules after they have been rendered by React.

```jsx
function init(node) {
  // do something with rendered `node` DOM element
}

const Accordion = ({ panels }) => (
  <Module name='accordion' init={init}>
    ...
  </Module>
);

export default Accordion;
```