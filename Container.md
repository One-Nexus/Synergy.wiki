> See the [Using `<Container>` section](https://github.com/One-Nexus/Synergy/wiki/Creating-a-Module#using-container) of the [Creating a Module page](https://github.com/One-Nexus/Synergy/wiki/Creating-a-Module) page for more information

The `<Container>` Component should be used to contain your App, and serves as a traditional [`<Provider>` Component](https://github.com/One-Nexus/Lucid/wiki/Provider) (for things like [themes](https://github.com/One-Nexus/Synergy/wiki/Themes)). It's also used to attach Synergy related Objects to the Window Object so they can be accessed implicitly (globally).

## Props

> All Props are optional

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
      <td><code>globals</code></td>
      <td><code>Object</code></td>
      <td>An Object that will be merged into <code>window</code></td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Synergy/wiki/Modules,-Components-and-Modifiers#modules"><code>modules</code></a></td>
      <td><code>Object</code></td>
      <td>Your App's Modules</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Synergy/wiki/Themes#creating-a-theme"><code>theme</code></a></td>
      <td><code>Object</code></td>
      <td>Your App's theme</td>
    </tr>
    <tr>
      <td><a href="https://github.com/One-Nexus/Lucid/wiki/Utils"><code>utils</code></a></td>
      <td><code>Object</code></td>
      <td>Your App's utils</td>
    </tr>
    <tr>
      <td><a href="#propsoptions"><code>options</code></a></td>
      <td><code>Object</code></td>
      <td>Options that can be passed to <code>props.render</code>, and which should also be used to determine which Objects should get attached to Window</td>
    </tr>
    <tr>
      <td><a href="#propscallback"><code>callback</code></a></td>
      <td><code>Function</code></td>
      <td>A callback Function to execute before rendering the Container</td>
    </tr>
    <tr>
      <td><code>element</code></td>
      <td><code><a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element</a></code></td>
      <td>[Defaults to <a href="#optionsattachLucidComponentsToWindow"><code>window.Provider</code></a>] A custom Element to use for the returned Element of the Container Function Component</td>
    </tr>
    <tr>
      <td><a href="#propsrender"><code>render</code></a></td>
      <td><code>(Function|<a href="https://reactjs.org/docs/glossary.html#elements">React&nbsp;Element</a>)</code></td>
      <td>[Defaults to <code>props.children</code>] What to render inside <code>props.element</code></td>
    </tr>
    <tr>
      <td><code>...props</code></td>
      <td><code>Object</code></td>
      <td>Will be passed/drilled down to the Element determined by <code>props.element</code></td>
    </tr>
  </tbody>
</table>

### `props.options`

> The below options all have a type of `Boolean`

#### `options.attachLucidComponentsToWindow`

> Attach the [Lucid Components](https://github.com/One-Nexus/Lucid/wiki#complete) to the Window Object

<table>
  <tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>true</code></td>
  </tr>
</table>

#### `options.attachModulesToWindow`

> Merge [`props.modules`](#props) in to the Window Object (so each Module becomes available globally)

<table>
  <tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>true</code></td>
  </tr>
</table>

#### `options.attachThemeToWindow`

> Attach [`props.theme`](#props) to `window.theme`

<table>
  <tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>false</code></td>
  </tr>
</table>

#### `options.attachUtilsToWindow`

> Attach [`props.utils`](#props) `window.utils`

<table>
  <tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>false</code></td>
  </tr>
</table>

#### `options.attachSynergyToWindow`

> Attach the Synergy Object to the  `window.Synergy` (the Synergy Object has *everything* attached to it)

<table>
  <tr>
  <tr>
    <td><b>Default</b></td>
    <td><code>true</code></td>
  </tr>
</table>

### `props.callback`

```js
Function({ modules, options, theme, utils })
```

### `props.render`

```js
Function({ modules, options, theme, utils })
```