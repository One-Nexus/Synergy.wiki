One of the most powerful aspects of Synergy is the ability to style modules. Synergy allows you to use either Sass or JavaScript for styling your modules.

A module's styles are controlled by the [`style realm`](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#styles), typically as a separate `styles.{js|scss}` file.

> Synergy uses [Polymorph](https://github.com/One-Nexus/Polymorph) for styling modules with JavaScript

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

## Styling a Module With Sass

> See the [Using Sass With Synergy](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy) page

## Styling a Module With JavaScript

> See the [Polymorph Wiki](https://github.com/One-Nexus/Lucid/wiki/Polymorph) for more information

* [Overview](#overview)
* [Adding Configuration](#adding-configuration)
* [Utilising sQuery + ES6 Syntax](#utilising-squery--es6-syntax)
* [Pseudo-States and Pseudo-Elements](#pseudo-states-and-pseudo-elements)
* [`globals` Argument](#globals-argument)
* [Isolating Configurable Properties](#isolating-configurable-properties)

### Overview

Synergy recommends adding all of your module styles to a function exported by a `styles.js` file, that would then be imported in the module's [interface](https://github.com/One-Nexus/Synergy/wiki/Module-Interface):

```
|-- modules
|   |-- Accordion
|   |   |-- accordion.jsx
|   |   |-- config.js
|   |   |-- interactions.js
|   |   |-- styles.js
```

###### modules/Accordion/styles.js

> See the [Modules Realms](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#styles) page for more information about the Styles realm

* Styles should exist as a function
    * The `element` argument will be the DOM node of the module
    * The `config` argument will be the module's configuration object
    * The `globals` argument will be an object defined either by the [`module interface`](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#interface) or the `Window` Object ([learn more](https://github.com/One-Nexus/Synergy/wiki/Themes#globals-parameter))
* The function should return an object containing your module's styles

```js
const styles = (element, config, globals) => ({
    // core module styles
    'width': element.hasModifer('large') ? '800px' : '400px',
    ...,

    panel: panel => ({
        ...
    }),

    title: title => ({
        ...
    }),

    content: content => ({
        ...
    })
});

export default styles;
```

###### modules/Accordion/accordion.jsx

* Styles should be passed to the `styles` prop of the module

```jsx
import styles from './styles';

const Accordion = ({ panels }) => (
    <Module name='accordion' styles={styles}>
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

### Adding Configuration

> See the `Module Configuration` page for more information

* Import the configuration file
* Pass the config object to the `config` prop of the module

```jsx
import config from './configuration';
import styles from './styles';

const Accordion = ({ panels }) => (
    <Module name='accordion' config={config} styles={styles}>
        ...
    </Module>
);

export default Accordion;
```

Now inside `styles.js` you can access the modules configuration:

```js
const styles = (element, config, globals) => ({
    // core module styles
    'color': config.someConfigProperty,
    'border-color': config.someConfigOption ? 'blue' : 'transparent',
    ...,
});
```

### Utilising sQuery + ES6 Syntax

Using the [sQuery getter methods](https://github.com/One-Nexus/sQuery/wiki#api) and JavaScript's ES6 syntax, you can utilise powerfully simple APIs to construct your module's styles:

```js
const styles = {
  ...,

  panel: panel => ({
    // apply styles to `heading` component when `panel`
    // component has `open` modifier
    ...(panel.is('open') && {
      heading: {
        'background': '#00FFB2',
        'color': '#FFFFFF'
      }
    })
  }),

  content: content => ({
    // set display of `content` component based on parent
    // `panel` component having `open` modifier
    'display': content.parent('panel').is('open') ? 'block' : 'none'
  })
};
```

The above is syntactically equivalent to:

```js
const styles = {
  ...,

  panel: {
    'modifier(open)': {
      heading: {
        'background': '#00FFB2',
        'color': '#FFFFFF'
      },
      content: {
        'display': 'block'
      }
    }
  },

  content: {
    'display': 'none'
  }
};
```

### Pseudo-States and Pseudo-Elements

Currently, [only `hover` and `focus` are supported via an API](https://github.com/One-Nexus/Polymorph/wiki/Polymorph()#style-keywords), as shown below:

```js
const styles = {
  ':hover': {
    // some styles
  },
  myComponent: {
    ':focus': {
      // some styles
    }
  }
}
```

If you need add styles for some other pseudo state (such as `active` or `visited`), you can do this using the [`Element.matches()` Web API](https://developer.mozilla.org/en-US/docs/Web/API/Element/matches) and the [Polymorph API](https://github.com/One-Nexus/Polymorph/wiki/Polymorph()#style-elements-when-condition-is-met) to target *any* pseudo state and apply styles:

```js
const styles = (element) => ({
  myComponent: myComponent => ([
    {
      condition: () => myComponent.matches(':active'),
      styles: {
        // some styles
      }
    }
  ])
});
```

...or:

```js
const styles = (element) => ({
  myComponent: myComponent => ({
    ':active': [() => myComponent.matches(':active'), {
      // some styles
    }]
  })
});
```

Currently, pseudo elements are not supported via an API, however, DOM elements rendered by Synergy attach [new properties](https://github.com/One-Nexus/Lucid/wiki/Interactions#new-element-prototype-propertiesmethods) which can be useful to emulate the effects of pseudo elements:

```js
const styles = (element) => ({
  'first-child': [() => element.isFirstChild, {
    // some styles
  }],
  myComponent: myComponent => ({
    'last-child': [() => myComponent.isLastChild, {
      // some styles
    }]
  })
});
```

If you absolutely need to somehow style something that mimicks another existing pseudo element, such as `before` or `after`, until synergy incorporates the feature you will need to get creative using the [Polymorph API](https://github.com/One-Nexus/Polymorph/wiki/Polymorph()#style-reference-element) (built into Synergy):

```js
const styles = (element) => {
  const afterElement = document.createElement('span');
  element.appendChild(afterElement);
  return (
    ':after': [afterElement, {
      // some styles
    }]
  )
};
```

### `globals` Argument

The `globals` argument is intended to act as a general theme/ui object, ideal for containing theme properties and helper functions that are shared between modules in a project.

#### Via Module Props

* Whatever Object you pass to the `ui` prop when using `<Module>` will be available in `styles.js` as the `globals` argument

###### Global Object

```js
window.globals = {
    colors: {
        primary: 'red',
        secondary: 'blue'
    },

    verticalRhythm: element => {
        let styles = {};

        if (element === element.parentNode.lastChild) {
            styles['margin-bottom'] = 0
        }

        if (element === element.parentNode.firstChild) {
            styles['margin-top'] = 0;
        }

        return styles;
    }
}
```

###### modules/Accordion/accordion.jsx

```jsx
const Accordion = ({ panels }) => (
    <Module name='accordion' styles={styles} ui={window.globals}>
        ...
    </Module>
);
```

###### modules/Accordion/styles.js

```js
const styles = (element, config, globals) => ({
    ...globals.verticalRhythm(element),

    'color': globals.colors.primary,
    ...,
});
```

#### Via Window Object

By assiging the `globals` object to `window.ui` it will be picked up automatically by Synergy.

```js
window.ui = {
    ...
}
```

###### modules/Accordion/styles.js

* The `globals` argument will now be `window.ui`

```js
const styles = (element, config, globals) => ({
    ...globals.verticalRhythm(element),

    'color': globals.colors.primary,
    ...,
});
```

### Isolating Configurable Properties

> See the [Apply Cosmetic CSS Via Configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration#apply-cosmetic-css-via-configuration) section of the [Module Configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Configuration) page