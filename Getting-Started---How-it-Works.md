> Before reading this page, ensure you have read the overview on the [repository homepage](https://github.com/esr360/Synergy).

> Upon reading this page, you should already have a successful installation of Synergy in a new or existing project. If you haven't, head over to the [Installation](installation) page.

This page will guide you through your first time using Synergy, to help you learn and understand as much as possible about how Synergy can be used.

Assuming your project (new or existing) is now importing/including the appropriate Synergy files, it's time to create a module. To understand how Synergy works, and why it can be useful, we'll start by creating a module using regular Sass and JavaScript, and then gradually apply Synergy features and functionality to it. How you use Synergy depends on several things including your desired workflow and comfort using various technologies and concepts.

Synergy is used for creating configurable UI modules for web apps in a sane and manageable way, so for our example module we will create an `accordion`. It is best to keep all Synergy modules in a specific folder of your project, for our example it will just be `/modules`:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|   |   |-- accordion.js
|-- app.scss
|-- app.js
```

If you have installed Synergy on an existing project, you should have some main `.scss` file where all your Sass partials are imported. Go ahead and import `modules/accordion/_accordion.scss`. If you're creating a new project, create a folder structure similar to above.

Likewise with `accordion.js`, this file should be imported or included into your project's JavaScript.

The markup for our example accordion will following Synergy's default naming convention of using [Modules](What-Is-a-Module), [Components](What-Is-a-Component) and [Modifiers](What-Is-a-Modifier). For all intents and purposes, it is exactly the same as BEM, except it uses a single modifier and underscore instead of double ones.

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">Click to Toggle</div>
        <div class="accordion_content">...</div>
    </div>
    <div class="accordion_panel">
        <div class="accordion_title">Click to Toggle</div>
        <div class="accordion_content">...</div>
    </div>
</div>
```

All modules should follow this structure (you can [configure](Environment-Configuration) the _glue_ chaining components and modifiers to modules in your styles and scripts); where possible, every HTML element within your module should either be a component of the parent module, or another separate module. From the above code we can see that the module name is `accordion`, with components of `panel`, `title` and `content`.

If you are familiar with Sass and BEM, to create the corresponding styles for our module using Sass, we might have something like the following:

```scss
.accordion {

    &_panel {
        position: relative;
    }

    &_title {
        display: block;
        margin: 0;
        line-height: 1;
        background: transparent;
        color: #FFFFFF;
        border: 1px solid rgba(black, 0.15);
        padding: 1em;
        transition: 0.4s;

        &-active {
            display: block;
            background: #F93983;
            color: #FFFFFF;
            border-color: transparent;
        }
    }

    &_content {
        background: #FFFFFF;
        color: #444444;
        border: 1px solid rgba(black, 0.15);
        border-radius: 0;
        padding: 1.5em;
        margin: 0;
        margin-top: -1px;

        // hide by default
        display: none;

        &-active {
            display: block;
        }
    }

}
```

So far, just regular Sass, no Synergy. The above would compile to:

```css
.accordion_panel {
  position: relative;
}
.accordion_title {
  display: block;
  margin: 0;
  line-height: 1;
  background: transparent;
  color: #FFFFFF;
  border: 1px solid rgba(0, 0, 0, 0.15);
  padding: 1em;
  -webkit-transition: 0.4s;
  transition: 0.4s;
}
.accordion_title-active {
  display: block;
  background: #F93983;
  color: #FFFFFF;
  border-color: transparent;
}
.accordion_content {
  background: #FFFFFF;
  color: #444444;
  border: 1px solid rgba(0, 0, 0, 0.15);
  border-radius: 0;
  padding: 1.5em;
  margin: 0;
  margin-top: -1px;
  display: none;
}
.accordion_content-active {
  display: block;
}
```

All our JavaScript would need to do now is apply/remove the `accordion_content-active` and `accordion_title-active` appropriately. So how can Synergy be used to make this example more sane and manageable? Let's think of a few scenarios:

_This naming convention results in ugly markup. When adding the `accordion_title-active` class to the element, we end up with `<div class="accordion_title accordion_title-active">` - and the more modifiers, the more repetition

So we want the markup to be as DRY as possible, this would involve relying purely on the `accordion_title-active` class to provide both the core `accordion_title` styles as well as the `active` styles. And again consider that there may be more than one modifier on an element. We may be wanting to convert `<div class="accordion_title accordion_title-popular accordion_title-active">` into just `<div class="accordion_title-popular-active">`. This gives the benefits of naming conventions like BEM, without any of the repetitiveness.

This can be achieved by using wildcard attribute selectors, so instead of applying styles to specific class names, styles are applied to elements whose class name contains certain strings. Considering our `accordion` example, we would need one selector to target both `accordion` and `accordion-myModifier` classes:

```
[class*="accordion"] {
    ...
}
```

As good as this is, it is far too generic, especially if using a generic module name like `header`. This would target every single element which contain any class which contains the word `accordion`. What we really want is to target elements whose class name is either exactly `accordion`, or contains `accordion-`, leaving us with:

```
.accordion, [class*="accordion-"] {
    ...
}
```

Ok, this is a little bit ugly, but nothing we can't live with. Let's add our title component:

```
.accordion, [class*="accordion-"] {

    &_title {
        ...
    }

}
```

`Invalid parent selector for "&_title": "[class*="accordion-"]"`. Oh. Let's convert it to a wildcard selector too.

```
.accordion, [class*="accordion-"] {

    [class*="_title" {
        ...
    }

}
```

There, now it works. Although, the compiled result is now:

```
.accordion [class*="_title"], [class*="accordion-"] [class*="_title"] {
  ...
}
```

The main issue with this approach is that it would target the `card_title` element in the below example:

```html
<div class="accordion">
    <div class="accordion_panel">
        <div class="accordion_title">Click to Toggle</div>
        <div class="accordion_content">
            <div class="card">
                <div class="card_title">...</div>
                ...
            </div>
        </div>
    </div>
    ...
</div>
```

The selector we're really after is:

```
.accordion_title, [class*="accordion_title-"] {
  ...
}
```

You'd probably agree at this point we're fighting a losing battle, we're taking two steps backwards for each step forward, resulting in uglier code with each step. On to the next problem.

_Your project's HTML follows the same structure as Synergy (module_component-modifier), but doesn't use Synergy. You decide that you want to strictly follow BEM, converting `module_component-modifier` into `module__component--modifier`. You have tens of UI components like the above `accordion` example which all need to be trawled through replacing `-` with `--` and `_` with `__`. This would probably never be worth the effort considering the regression testing involved. A large scale project which follows a specific naming convention will not be changing conventions until the next complete re-write._

As good as it is to follow a naming convention, it's no good if you ever decide to adopt a different convention once you reach a certain depth. This is why Synergy uses _mixins_ to handle all styles; by completely removing class names and relying on only predefined mixins to create styles, a sensible architecture and hierarchy is forced whilst retaining flexibility without introducing any repetition.