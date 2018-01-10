Environment configuration is global configuration used by all modules. 

### Sass

Environment configuration is handled by default variables stored in `src/scss/_config.scss`.

<table>
    <thead>
        <tr>
            <th>Property</th>
            <th>Default Value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>module-namespace</code></td>
            <td>null</td>
            <td>Prepend all selectors with a specified namespace</td>
        </tr>
        <tr>
            <td><code>modifier-glue</code></td>
            <td>'-'</td>
            <td>The glue to use when appending modifiers to a selector</td>
        </tr>
        <tr>
            <td><code>component-glue</code></td>
            <td>'_'</td>
            <td>The glue to use when appending components to a selector</td>
        </tr>
        <tr>
            <td><code>selector-type</code></td>
            <td>'flex'</td>
            <td>The <a href="https://github.com/esr360/Synergy/wiki/Sass-Mixin-%E2%80%93-Module#flex">default selector type</a> ('flex'|'chain'|'static')</td>
        </tr>
        <tr>
            <td><code>extend-options</code></td>
            <td>true</td>
            <td>Enable to create an modifier when using the <a href"Sass-Mixin---Option">Option mixin</a></td>
        </tr>
        <tr>
            <td><code>sass-config-parser</code></td>
            <td>null</td>
            <td>Name of optional custom Sass function to parse module configuration</td>
        </tr>
    </tbody>
</table>

To change any of these values in your project, call the variable with your desired value:

```scss
@import 'PATH/TO/Synergy/dist/synergy';

$modifier-glue: '--';
$component-glue: '__';
$extend-options: false;

// import Synergy modules
...
```

### JavaScript

Environment configuration is handled by `src/js/config.json`.

<table>
    <thead>
        <tr>
            <th>Property</th>
            <th>Default Value</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><code>module-namespace</code></td>
            <td>null</td>
            <td>Prepend all selectors with a specified namespace</td>
        </tr>
        <tr>
            <td><code>modifier-glue</code></td>
            <td>'-'</td>
            <td>The glue to use when appending modifiers to a selector</td>
        </tr>
        <tr>
            <td><code>component-glue</code></td>
            <td>'_'</td>
            <td>The glue to use when appending components to a selector</td>
        </tr>
    </tbody>
</table>