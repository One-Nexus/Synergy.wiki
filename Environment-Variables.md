As per the [Synergy Contract](https://github.com/One-Nexus/Synergy-Front-End-Guides/wiki/Synergy-Values#7-synergy-contract), all projects which use Synergy will expose a global `Synergy` object (attached to [`window`](https://developer.mozilla.org/en-US/docs/Web/API/Window)). This object will act as configuration for the various tools that make up Synergy, that all look to this object for certain properties.

## Properties

<table>
    <thead>
        <tr>
            <td><b>Parameter</b></td>
            <td><b>Type</b></td>
            <td><b>Default</b></td>
            <td><b>Description<b/></td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>componentGlue</code></td>
            <td><code>String</code></td>
            <td><code>'_'</code></td>
            <td>The glue to connect components to modules and other components</td>
        </tr>
        <tr>
            <td><code>modifierGlue</code></td>
            <td><code>String</code></td>
            <td><code>'-'</code></td>
            <td>The glue to connect modifiers to modules and components</td>
        </tr>
        <tr>
            <td><code>multipleClasses</code></td>
            <td><code>Boolean</code></td>
            <td><code>false</code></td>
            <td>If enabled, Synergy will generate separate classes for each modifier instead of chaining them to a single class (like traditional BEM)</td>
        </tr>
        <tr>
            <td><code>CSSClassProps</code></td>
            <td><code>Array</code></td>
            <td><code>null</code></td>
            <td>An array of keywords that if passed as props to a module will cause the keyword to be added as a class instead of treating it as a modifier (<a href="https://github.com/One-Nexus/Lucid/wiki/Module#add-css-class-via-props">learn more</a>)</td>
        </tr>
    </tbody>
</table>

## Modifying Properties

Simply update the property to your desired value before rendering your app:

```js
Synergy.componentGlue = '__';
```

## Synergy.config()

In order to be able to deeply merge configuration objects, Synergy exposes a utility which aliases the [`deep-extend`](https://github.com/unclechu/node-deep-extend) module.

```js
Synergy.config(someObject, someOtherObject);
```

## Passing Environment Variables to Sass

If you use Sass for styling instead of JavaScript, see the [Using-Sass-With-Synergy](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy#environment-variables) page for more information on how to pass environment variables to the Sass realm.