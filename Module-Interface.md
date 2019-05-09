In Synergy terms, the module interface is what ties all other [realms](https://github.com/One-Nexus/Synergy/wiki/Module-Realms) together (such as the [styles](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#styles) and [interaction](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#interactions) realms). The module interface also acts as the place where the module's markup is defined (or the code that results in the module's rendered markup).

*In Synergy the interface is what synergizes the module realms*

> [Learn more about module realms](https://github.com/One-Nexus/Synergy/wiki/Module-Realms)

The module's interface is imported by the project, and, along with it, all of the module's required assets, removing the need to import more than one file in one place when you want to include a new UI module.

#### Example Interface

> [See the full example](#TODO)

```
|-- modules
|   |-- accordion
|   |   |-- assets
|   |   |   |-- configuration.json
|   |   |   |-- interactions.js
|   |   |   |-- styles.scss
|   |   |-- accordion.jsx
```

###### modules/accordion/accordion.jsx

```jsx
import config from './assets/configuration.js';
import styles from './assets/styles.js';
import interactions from './assets/interactions.js';

const Accordion = (props) => (
    <Module config={config} styles={styles} {...props}>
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

From above it can be seen that the module's `interactions`, `styles` and `configuration` are imported into the interface file and applied to the interface.

---

Given how we have defined a module interface interface, an accordion's interface could be represented using plain HTML:

```html
<div class="accordion" style="...">
    <div class="accordion_panel" style="...">
        <div class="accordion_title" style="..." onclick="function toggle(...)">foo</div>
        <div class="accordion_content" style="...">fizz</div>
    </div>

    <div class="accordion_panel" style="...">
        <div class="accordion_title" style="..." onclick="function toggle(...)">bar</div>
        <div class="accordion_content" style="...">buzz</div>
    </div>
</div>
```

The above satisfies the criteria for being considered a module's interface as all its required assets (styles and interactions) are bound directly to the markup.