> A library of Sass mixins and a JavaScript module (+ 2 optional React Components)

Synergy is a framework for creating modular and configurable user-interfaces. It is built using Sass and JavaScript, with each respective technology being independently written, meaning should you wish to just use either the Sass or JavaScript aspects of Synergy, you can.

The primary goal of Synergy is to allow for the creation of sane and abstract web user-interfaces, isolated from all content and substance, which can be easily modified and manipulated with no risk of unexpected or unwanted changes. Synergy makes it easy to understand your entire project's UI from a bird's-eye view, giving you the freedom you need whilst constraining everything else. 

As far as Synergy is concerned, there is no such thing as a backend. Synergy focuses on dry markup with clean and sane naming conventions which allow for equally clean and sane styles to be written using the Synergy Sass mixins, to create configurable modules. 

A module can be thought of as an abstract UI Element. A module should allow for all expected aspects to be configured without having to touch any source code. Synergy's JavaScript framework allows for simple and smooth interactions to easily be created for modules.

At its core, Synergy follows the core philosophy of separating _code_ by markup, presentation and functionality (HTML, CSS and JS), whilst simultaneously following the philosophy of separating _files_ by _concern_ (as opposed to technology).

This means that if using Synergy to its full potential, your project architecture will look something like:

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

So whilst a 'Module' should be thought of as its own thing, within each one lies some Sass for styles and JS for functionality (where applicable). Since Synergy's focus is very much the "look and feel", many modules will not require JavaScript. In the cases where a module does require corresponding JavaScript, configuration can be shared between the Sass and JS in the form of a JSON file:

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

Synergy's naming convention is based upon having Modules, Components, and Modifiers. As such, no CSS class names will be used in a module's Sass or JS - any element of interest will in theory either be a parent module, or a component of a module, and can be accessed appropriately using one of the Synergy mixins.

An `accordion` module may have markup similar to the following:

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">Accordion Title</div>
        <div class="accordion_content">
            ...
        </div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">Accordion Title</div>
        <div class="accordion_content">
            ...
        </div>
    </div>
</div>
```

Without Synergy, the Sass for the above module may look something like:

```scss
.accordion {
    &_panel {
        ...
    }

    &_title {
        ...
    }

    &_content {
        ...
    }
}
```

Which looks simple enough. Why do we even need a framework? Consider the below slightly different markup for when a panel is active:

```html
<div class="accordion">
    <div class="accordion_panel-active">
        <div class="accordion_title">Accordion Title</div>
        <div class="accordion_content">
            ...
        </div>
    </div>
    ...
</div>
```

What if we need to style the `accordion_title` element differently when the `panel` element is active? We could do something like:

```scss
.accordion {
    &_panel {
        &-active {
            .accordion_title {...}
        }
        ...
    }

    &_title {
        ...
    }

    &_content {
        ...
    }
}
```

But now we are introducing repetition. And once you start doing things like...

```scss
.accordion {
    $module: &;

    &_panel {
        &-active {
            #{$module}_title {...}
        }
        ...
    }

    &_title {
        ...
    }

    &_content {
        ...
    }
}
```

...people begin to give you strange looks. This is the first problem Synergy attempts to solve. By completely removing class names and relying on only predefined mixins to create styles, a sensible architecture and hierarchy is forced whilst retaining flexibility and without introducing any repetition. Synergy would allow you to change your markup to the following without even having to touch `_accordion.scss` or `accordion.js`:

```html
<div class="openclosethingy">
    <div class="openclosethingy_panel-active">
        <div class="openclosethingy_title">Accordion Title</div>
        <div class="openclosethingy_content">
            ...
        </div>
    </div>
    ...
</div>
```

Other benefits to relying purely on mixins include the ability to customise the modifier and component glue, as well as prepending namespaces to modules. So again, the following markup could be used with just a little tweaking of some configuration without having to modify `_accordion.scss`:

```html
<div class="NAMESPACE-accordion">
    <div class="NAMESPACE-accordion__panel--active">
        <div class="NAMESPACE-accordion__title">Accordion Title</div>
        <div class="NAMESPACE-accordion__content">
            ...
        </div>
    </div>
    ...
</div>
```

With Synergy, `_accordion.scss` would look something like:

```scss
@import 'accordion.json';

@mixin accordion($custom: custom('accordion')) {

    $accordion: config($accordion, $custom);

    @include module {
        @include component('panel') {
            @include modifier('active') {
                ...
            }
            ...
        }

        @include component('title') {
            ...
        }

        @include component('content') {
            ...
        }
    }

}
```

We are no longer dealing with class names, just modules, components and modifiers. When it comes to writing the JavaScript interactions for the `accordion` module, without Synergy we may have an `accordion.js` file that looks something like:

```js
function accordion(element) {

    var panels = element.querySelectorAll('.accordion_panel');
    
    panels.forEach(function(panel) {
        var title = panel.querySelector('.accordion_title');
        var content = panel.querySelector('.accordion_content');

        title.addEventListener('click', function() {
            var operator = (panel.classList.contains('accordion_title-active')) ? 'remove' : 'add';

            panel.classList[operator]('.accordion_title-active');
        }, false);
    });

}
```

Whilst this is straightforward enough, again there is repetition and hard coded properties and values. If the `accordion` markup suddenly changed from `accordion` to `openclosethingy`, we would have to trawl through the JS and replace all instances of it. Using Synergy, `accordion.js` might look something like:

```js
function accordion(element) {

    var panels = element.component('panel');
    
    panels.forEach(function(panel) {
        var title = panel.component('title')[0];
        var content = panel.component('content')[0];

        title.addEventListener('click', function() {
            panel.modifier('active', 'toggle');
        }, false);
    });

}
```

By limiting ourselves to the concept of Modules, Components, and Modifiers, we can get the functionality we require, where we require it, when we require it; nothing more, nothing less. In an ideal world, the only thing JS would be doing when using Synergy is adding and removing modifiers to modules and components when certain interactions are made.

This page has been a brief introduction on what Synergy _is_, the examples used to demonstrate this barely scrape the surface of what Synergy can do. To find out more, checkout the other pages of this wiki.

#### Pages To Checkout Next

* [Why Use Synergy](Why-Use-Synergy)
* [Installation](Installation)
* [Sass Walkthrough](Walkthrough)