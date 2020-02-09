Synergy is just a practical application of certain theories and philosophies. One of the main philosophies includes the way UI elements are viewed. In a world of HTML and CSS, this could equate to something as simple as a "naming convention" (e.g. [BEM](http://getbem.com/introduction/)), but in a world of abstract UI Modules, an idea with more depth is needed.

Put simply, the way Synergy views a UI is a series of `Modules` that are composed of `Components`, both of which can have `Modifiers`.

> See the [Synergy Values](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#3-naming-convention) page for more information

A Synergy Module may resemble the following structure:

```
|-- modules
|   |-- Accordion
|   |   |-- index.jsx
|   |   |-- config.js
|   |   |-- styles.js
```

## Modules

A Module is a UI element that represents any isolatable part of an app/page. Modules can have modifier variants ([modifiers](#modifiers)) and contain [child Components](#components).

Some common Modules for a web app might include:

<table>
  <tbody>
      <tr>
        <td>Accordion</td>
        <td>Alert-Bar</td>
        <td>Billboard</td>
      </tr>
      <tr>
        <td>Blockquote</td>
        <td>Breadcrumb</td>
        <td>Button</td>
      </tr>
      <tr>
        <td>Card</td>
        <td>Carousel</td>
        <td>Container</td>
      </tr>
      <tr>
        <td>Dropdown</td>
        <td>Footer</td>
        <td>Form</td>
      </tr>
      <tr>
        <td>Header</td>
        <td>Image</td>
        <td>List</td>
      </tr>
      <tr>
        <td>Logo</td>
        <td>Modal</td>
        <td>Navigation</td>
      </tr>
      <tr>
        <td>Overlay</td>
        <td>Preloader</td>
        <td>Progress-Bar</td>
      </tr>
      <tr>
        <td>Table</td>
        <td>Tabs</td>
        <td>Tooltip</td>
      </tr>
      <tr>
        <td>Scroll-Top</td>
        <td>Search</td>
        <td>Side-Nav</td>
      </tr>
  </tbody>
</table>

If your list of Modules becomes too much, it may be worth considering looking at ways to [categorise them](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#2-project-architecture).

> [View a complete example of a Module](https://github.com/One-Nexus/Synergy/wiki/Creating-a-Module)

## Components

> Components must belong to a parent `Module`

A Component can be thought of as a 'Sub-Module' of a main parent Module. A Component is any element within a Module that has a direct relationship to the Module.

> Not to be confused with [React Components](https://reactjs.org/docs/components-and-props.html)

### Examples

```xml
<Module name='accordion'>
  <Component name='panel'>
    <Component name='title' />
    <Component name='content' />
  </Component>

  <Component name='panel'>
    <Component name='title' />
    <Component name='content' />
  </Component>
</Module>
```

```xml
<Module name='modal'>
  <Component name='title' />
  <Component name='content' />
  <Component name='close' />
</Module>
```

### Sub-Components

> Where possible it is recommended to avoid using Sub-Components and stick to regular Components

A Sub-Component is an element that has a direct relationship to a parent Component or parent Sub-Component.

#### Example

```xml
<Module name='header'>
  <Component name='navigation'>
    <SubComponent name='item'>...</SubComponent>
    ...
  </Component>
</Module>
```

Which could equate to the following HTML:

```html
<div class="header">
  <div class="header_navigation">
    <div class="header_navigation_item">...</div>
    ...
  </div>
</div>
```

This is a good use-case for Sub-Components as using `<Component>` instead would render:

```html
<div class="header">
  <div class="header_navigation">
    <div class="header_item">...</div>
    ...
  </div>
</div>
```

...which is semantically less meaningful. Using `SubComponent` in the above example saves from having to do something like:

```xml
<Module name='header'>
  <Component name='navigation'>
    <Component name='navItem' />
    ...
  </Component>
</Module>
```

Since it's recommended to avoid using Sub-Components, the above example should ideally be refactored to make `navigation` its own Module:

```xml
<Module name='header'>
  <Module name='navigation'>
    <Component name='item' />
    ...
  </Module>
</Module>
```

#### When to Use

It can be tempting to use Sub-Components, and whilst they do have their legitimate use-cases, always ask yourself if a regular Component would be better. Using too many Sub-Components within a Module can be a sign that your Modules aren't generic enough (which can lead to issues with scalability and maintainability). Consider the following HTML rendered by a hypothetical Accordion Synergy Module:

```xml
<div class="accordion">
  <div class="accordion_panel">
    <div class="accordion_panel_title">foo</div>
    <div class="accordion_content">bar</div>
  </div>
  <div class="accordion_panel">
    <div class="accordion_panel_title">fizz</div>
    <div class="accordion_panel_content">buzz</div>
  </div>
</div>
```

Here `accordion_panel_title` and `accordion_panel_content` are Sub-Components, but do they really need to be? The following HTML makes arguably just as much sense:

```xml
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

...having replaced the Sub-Components with regular Components. Unfortunately there is no hard way to determine which is more appropriate, as you may feasibly have the following HTML for an accordion:

```xml
<div class="accordion">
  <div class="accordion_title">title</div>

  <div class="accordion_panels">
    <div class="accordion_panel">
      <div class="accordion_panel_title">foo</div>
      <div class="accordion_content">bar</div>
    </div>
    <div class="accordion_panel">
      <div class="accordion_panel_title">fizz</div>
      <div class="accordion_panel_content">buzz</div>
    </div>
  </div>
</div>
```

...in which case you have no better choice than to use Sub-Components as there are two layers of `title` elements (one for the accordion as a whole, and one for each panel). Consider that this may be a sign that the Module isn't generic enough (will all accordions really require their own title? Could the title instead be abstracted to a higher-order Component?). One thing can be said for sure and that is that the above is certainly better than:

```xml
<div class="accordion">
  <div class="accordion_title">title</div>
  <div class="accordion_panels">
    <div class="accordion_panels_panel">
      <div class="accordion_panels_panel_title">foo</div>
      <div class="accordion_panels_content">bar</div>
    </div>
    <div class="accordion_panels_panel">
      <div class="accordion_panels_panel_title">fizz</div>
      <div class="accordion_panels_panel_content">buzz</div>
    </div>
  </div>
</div>
```

It's absolutely unnecessary to make each `panel` a Sub-Component of `panels`, and this goes for any singular/plural combination (`item` and `items`, `feature` and `features`, `article` and `articles` etc...).

## Modifiers

A modifier can be applied to both Modules and Components, and allow for variants of the Module to be used. Modifiers are useful for changing things like appearance, behaviour and state. There is no limit to the number of modifiers that can be applied to a Module or Component.

### Example

```jsx
<Button>Button</Button>
<Button large>Button</Button>
<Button primary>Button</Button>
<Button large primary>Button</Button>
```