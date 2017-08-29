Synergy is a framework for creating modular and configurable user-interfaces. It is built using Sass and JavaScript, with each respective technology being independently written, meaning should you wish to just use either the Sass or JavaScript aspects of Synergy, you can.

The primary goal of Synergy is to allow for the creation of sane and abstract web user-interfaces, isolated from all content and substance, which can be easily modified and manipulated with no risk of unexpected or unwanted changes. Synergy makes it easy to understand your entire project from a bird's-eye view, giving you the freedom you need whilst constraining everything else. 

As far as Synergy is concerned, there is no such thing as a backend. Synergy focuses on dry markup with clean and sane naming conventions which allow for equally clean and sane styles to be written using the Synergy Sass mixins, to create configurable modules. 

A module can be thought of as an abstract UI Element. A module should allow for all expected aspects to be configured without having to touch any source code. Synergy's JavaScript framework allows for simple and smooth interactions to easily be created for modules.

At it's core, Synergy follows the core philosophy of separating _code_ by markup, presentation and functionality (HTML, CSS and JS), whilst simultaneously following the philosophy of separating _files_ by _concern_ (as opposed to technology).

This means when using Synergy, your project architecture will look something like:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|   |   |-- accordion.js
```

Instead of:

```
|-- assets
|   |-- js
|   |   |-- accordion.js
|   |-- sass
|   |   |-- _accordion.scss
```

So whilst a 'Module' should be thought of as it's own thing, within each one lies some Sass for styles and JS for functionality (where applicable). Since Synergy's focus is very much the "look and feel", many modules will not require JavaScript. In such cases, configuration can be shared between the Sass and JS in the form of a JSON file:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|   |   |-- accordion.js
|   |   |-- accordion.json
```

If you are using some templating system (e.g. Handlebars/hbs), you might include the accordion template here as well:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|   |   |-- accordion.hbs
|   |   |-- accordion.js
|   |   |-- accordion.json
```

Synergy's naming convention is based upon having Modules, Components, and Modifiers. As such, no CSS class names will be used in a module's Sass or JS - any element of interest will in theory either be a parent module, or a component of a module, and can be accessed appropriately using Synergy.

An `accordion` module may have markup similar to the following:

```html

```