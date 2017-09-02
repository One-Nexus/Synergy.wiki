> Upon reading this page, you should already have a successful installation of Synergy in a new or existing project. If you haven't, head over to the [Installation](installation) page.

#### Useful Pages To Read Before Continuing

* [Repository Overview](https://github.com/esr360/Synergy)
* [What Is Synergy](What-Is-Synergy)

This page will guide you through how Synergy works, what it does, and how to get the most out of it.

Assuming your project (new or existing) is now importing/including the appropriate Synergy files, it's time to create a module. To understand how Synergy works, and why it can be useful, we'll start by creating a module using regular Sass, and then gradually apply Synergy features and functionality to it. How you use Synergy depends on several things including your desired workflow and comfort using various technologies and concepts.

For our example module we will create an `accordion`. It is best to keep all Synergy modules in a specific folder of your project, for our example it will just be `/modules`:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|-- app.scss
```

If you have installed Synergy on an existing project, you should have some main `.scss` file where all your Sass partials are imported. Go ahead and import `modules/accordion/_accordion.scss`. If you're creating a new project, create a folder structure similar to above.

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

        &:hover {
            background: #FF2B2B;
            color: #FFFFFF;
        }
    }

    &_content {
        background: #FFFFFF;
        color: #444444;
        border: 1px solid rgba(black, 0.15);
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
.accordion_title:hover {
  background: #FF2B2B;
  color: #FFFFFF;
}
.accordion_content {
  background: #FFFFFF;
  color: #444444;
  border: 1px solid rgba(0, 0, 0, 0.15);
  padding: 1.5em;
  margin: 0;
  margin-top: -1px;
  display: none;
}
.accordion_content-active {
  display: block;
}
```

So how can Synergy be used to make this example more sane and manageable? Let's think of a few scenarios:

**Problem 1:** _This naming convention results in ugly markup. When adding the `accordion_title-active` class to the element, we end up with `<div class="accordion_title accordion_title-active">` - and the more modifiers, the more repetition_

So we want the markup to be as DRY as possible, whilst also keeping just one class. This would involve relying purely on the `accordion_title-active` class to provide both the core `accordion_title` styles as well as the `active` styles. And again consider that there may be more than one modifier on an element. We may be wanting to convert `<div class="accordion_title accordion_title-popular accordion_title-active">` into just `<div class="accordion_title-popular-active">`. This gives the benefits of naming conventions like BEM, without any of the repetitiveness.

This can be achieved by using wildcard attribute selectors, so instead of applying styles to specific class names, styles are applied to elements whose class name contains certain strings. Considering our `accordion` example, we would need one selector to target both `accordion` and `accordion-myModifier` classes:

```css
[class*="accordion"] {
    ...
}
```

As good as this is, it is far too generic, especially if the module name is something generic like `header`. This would target every single element which contain any class which contains the word `accordion` / `header`. What we really want is to target elements whose class name is either exactly `accordion`, or contains `accordion-`, leaving us with:

```css
.accordion, [class*="accordion-"] {
    ...
}
```

Ok, this is a little bit ugly, but nothing we can't live with. Let's add our title component:

```scss
.accordion, [class*="accordion-"] {

    &_title {
        ...
    }

}
```

`Invalid parent selector for "&_title": "[class*="accordion-"]"`. Oh. Let's also convert it to a wildcard selector too, then.

```css
.accordion, [class*="accordion-"] {

    [class*="_title"] {
        ...
    }

}
```

There, now it works. Although, the compiled result is now:

```css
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

We could change it to:

```css
.accordion, [class*="accordion-"] {

    [class*="accordion_title"] {
        ...
    }

}
```

But this isn't DRY, and is unnecessarily specific.

The selector we're really after is:

```css
.accordion_title, [class*="accordion_title-"] {
  ...
}
```

You'd probably agree at this point we're fighting a losing battle, we're taking two steps backwards for each step forward, resulting in uglier code with each step. There isn't really any elegant solution to solve this problem at scale using native Sass. Hence why people live with WET markup using BEM. This is why Synergy uses predefined mixins to generate styles. It does all of the above logic and outputs the required selectors. Taking the `accordion` example from earlier, using the Synergy mixins it would now look like:

```scss
@include module('accordion') {

    @include component('panel') {
        ...
    }

    @include component('title') {
        ...

        @include modifier('active') {
            ...
        }

        &:hover {
            ...
        }
    }

    @include component('content') {
        ...

        @include modifier('active') {
            ...
        }
    }

}
```

With the resulting CSS being:

```css
.accordion_panel,
[class*='accordion_panel-'] {
    ...
}
.accordion_title,
[class*='accordion_title-'] {
    ...
}
.accordion_title:hover,
[class*='accordion_title-']:hover {
    ...
}
[class*='accordion_title-'][class*='-active'] {
    ...
}
.accordion_content,
[class*='accordion_content-'] {
    ...
}
[class*='accordion_content-'][class*='-active'] {
    ...
}
```

Which actually makes sense when you look at it, we just needed a DRY way to convey it with Sass.

**Problem 2:** _Your project's HTML follows the same naming convention as Synergy (module_component-modifier), but doesn't use Synergy. You decide that you want to strictly follow BEM, converting `module_component-modifier` into `module__component--modifier`. You have tens of UI components like the above `accordion` example which all need to be trawled through replacing `-` with `--` and `_` with `__`. This would probably never be worth the effort considering the regression testing involved. A large scale project which follows a specific naming convention will probably not be in a position to be able to change the convention._

As good as it is to follow a naming convention, it's no good if you ever decide to adopt a different convention once you reach a certain depth. This is why Synergy uses _mixins_ to handle all styles; by completely removing class names and relying on only predefined mixins to create styles, a sensible architecture and hierarchy is forced whilst retaining flexibility without introducing any repetition. Essentially, no _strict_ naming conventions are ever enforced in the source code (though a modular philosophy is however enforced).

**Problem 3:** _Your HTML has changed, and in your HTML instead of being called an `accordion`, it is now called `details`, based on the new [HTML5 tag](http://html5doctor.com/the-details-and-summary-elements/):_

```html
<div class="details">
    <div class="details_panel">
        <div class="details_title">Click to Toggle</div>
        <div class="details_content">
            ...
        </div>
    </div>
    ...
</div>
```

A tedious task lies ahead, trawling through the Sass and JS codebase to rename all instances. Unless, the module name was declared just once, as in the Sass solution from the previous problem using the Synergy mixins. After all, this really is the fundamental point of having DRY code - making it easier to update and manage. So absolute dryness should never be strayed away from. In an ideal world, the module name would never have to be duplicated in the source code.

So apart from enforcing sensible naming conventions, hopefully the above problems have convinced you why the Synergy mixins could be useful for creating a sane and manageable CSS at scale.

Our complete `_accordion.scss` now looks like:

```scss
@include module('accordion') {

    @include component('panel') {
        position: relative;
    }

    @include component('title') {
        display: block;
        margin: 0;
        line-height: 1;
        background: transparent;
        color: #FFFFFF;
        border: 1px solid rgba(black, 0.15);
        padding: 1em;
        transition: 0.4s;

        @include modifier('active') {
            display: block;
            background: #F93983;
            color: #FFFFFF;
            border-color: transparent;
        }

        &:hover {
            background: #FF2B2B;
            color: #FFFFFF;
        }
    }

    @include component('content') {
        background: #FFFFFF;
        color: #444444;
        border: 1px solid rgba(black, 0.15);
        padding: 1.5em;
        margin: 0;
        margin-top: -1px;

        // hide by default
        display: none;

        @include modifier('active') {
            display: block;
        }
    }

}
```

What else could be done to improve the maintainability and sanity of our `accordion` module? It's likely at some point or another, you will want to change some styles of the accordion. Let's imagine for a moment you live in a perfect world, and the only changes you need to make to your app are cosmetic updates, changes and improvements, i.e - no bug fixes. I'm talking about things like making the header sticky or not, and changing the color of the header background etc; stuff that could be thought of as 'configuration'.

When you have configuration, you remove hard coded properties from the source code, opening up a world of flexibility. In our `accordion` example, the styles which are trivial and could be considered "configurable" might be:

#### Title Component

```scss
    line-height: 1;
    background: transparent;
    color: #FFFFFF;
    border: 1px solid rgba(black, 0.15);
    padding: 1em;
    transition: 0.4s;
```

#### Title Component With Active Modifier

```scss
    background: #F93983;
    color: #FFFFFF;
    border-color: transparent;
```

#### Title Component With Hover Pseudo State

```scss
    background: #FF2B2B;
    color: #FFFFFF;
```

#### Content Component

```scss
    background: #FFFFFF;
    color: #444444;
    border: 1px solid rgba(black, 0.15);
    padding: 1.5em;
```

Make no mistake, many CSS properties can break functionality, especially the `display` and `position` properties. If we removed the above styles, we would still have a working accordion. All other styles are either very likely or 100% likely to never change, and thus can be considered 'core' styles for the module's structure and layout (and even functionality), as opposed to visual and cosmetic. 

I read an interesting article by [Hugo Giraudel](https://twitter.com/HugoGiraudel) entitled [Bringing configuration objects to Sass](https://hugogiraudel.com/2014/05/05/bringing-configuration-objects-to-sass/). To cut a long story short, Synergy uses techniques described by Hugo in this article to, well, bring configuration to Sass. 

To fast-forward to the end result of this, each module would have it's own mixin, which would be called like a JS function, passing parameters to it. So we might have something like...

```scss
@include accordion((
    'title': (
        'color': #82EF34,
        'padding': 1em 1.5em,
        'transition': 0.2s      
    )
));
```

...if we wanted to include the `accordion` module with slightly different styles for the `title` component.

So how does this work in the `accordion` module? Let's take a look:

```scss
@mixin accordion($custom: ()) {

    $accordion: config((
        'title': (
            'line-height': 1,
            'background': transparent,
            'color': #82EF34,
            'border': 1px solid rgba(black, 0.15),
            'padding': 1em,
            'transition': 0.4s,
            'active': (
                'background': #F93983,
                'color': #FFFFFF,
                'border-color': transparent
            ),
            'hover': (
                'background': #FF2B2B,
                'color': #FFFFFF
            )
        ),
        'content': (
            'background': #FFFFFF,
            'color': #444444,
            'border': 1px solid rgba(black, 0.15),
            'padding': 1.5em
        )
    ), $custom);

    @include module('accordion') {

        @include component('panel') {
            position: relative;
        }

        @include component('title') {
            display: block;
            margin: 0;
            line-height: this('title', 'line-height');
            background: this('title', 'background');
            color: this('title', 'color');
            border: this('title', 'border');
            padding: this('title', 'padding');
            transition: this('title', 'transition');

            @include modifier('active') {
                display: block;
                background: this('title', 'active', 'background');
                color: this('title', 'active', 'background');
                border-color: this('title', 'active', 'border-color');
            }

            &:hover {
                background: this('title', 'hover', 'background');
                color: this('title', 'hover', 'color');
            }
        }

        @include component('content') {
            background: this('content', 'background');
            color: this('content', 'color');
            border: this('title', 'border');
            padding: this('title', 'padding');
            margin: 0;
            margin-top: -1px;

            // hide by default
            display: none;

            @include modifier('active') {
                display: block;
            }
        }

        @content;

    }

}
```

Above we've introduced the `config` function and the `this` function. These are both Synergy functions and are both documented in the SassDocs page ([config()](http://esr360.github.io/Synergy/docs/sass/#undefined-function-config), [this()](http://esr360.github.io/Synergy/docs/sass/#undefined-function-this)). All `config` boils down to ultimately is a `map-merge-deep` function, and `this` ultimately boils down to a `map-get-deep` function, just with a few enhancements. All they're doing is merging configuration and fetching configuration respectively. So far so good, but we're not finished yet.

So we now have a configurable module whose CSS properties can be configured when including it, with no 'trivial' values bound to the core module code. This is pretty good for maintainability - we can configure any CSS property at will, so long as it exists in the module. But we can do better, as we are still binding trivial _properties_ to the module.

There are still plenty of 'trivial' CSS properties that we haven't included in our `accordion` module, such as 'font-family' and 'border-radius' etc. And conversely, many of the default configurable styles may not ultimately be required, resulting in values of `none` and `0` for these properties. So both adding trivial styles to the module as well as ensuring that unused default configuration styles are not output present areas that can still be improved.

The first issue of adding a new 'trivial' (i.e. 'configurable') style is that it involves adding the value to the default configuration in the Sass file, and then adding the property in the correct place in the Sass file, referencing the value using the `this` function. The bottom line being, this is a _code_ change for something that we are deeming to be a _configuration_ change.

So just to clarify, we are rolling with the idea that, ultimately, applying a `border-radius` CSS property to an element shouldn't require a code change. Why? Because with our new way of thinking, we aren't making a code change, we are updating a property of a module. A code change implies that something could break. We have the utmost faith that we won't break something when changing a value in a module's configuration.

So with that in mind, as well as our goal, it's probably a good time to mention that one of the secret powers of the `config` function is to process any valid CSS properties found in a module's configuration, as if its property and value are indeed intended to be CSS properties and values. The list of CSS properties that will be tested against can be found in the [`_css-properties.scss` file](https://github.com/esr360/Synergy/blob/master/src/scss/utilities/_css-properties.scss).

So before we think any harder about this, we now know that in fact _any_ CSS property and value can be passed to a module (and indeed components and modifiers) through configuration. Before understanding how, let's just roll with  it and remove all trivial styles from our `accordion` module/components/modifiers (but keeping them in the default configuration), leaving us with:

```scss
@mixin accordion($custom: ()) {

    $accordion: config((
        'title': (
            'line-height': 1,
            'background': transparent,
            'color': #82EF34,
            'border': 1px solid rgba(black, 0.15),
            'padding': 1em,
            'transition': 0.4s,
            'active': (
                'background': #F93983,
                'color': #FFFFFF,
                'border-color': transparent
            ),
            'hover': (
                'background': #FF2B2B,
                'color': #FFFFFF
            )
        ),
        'content': (
            'background': #FFFFFF,
            'color': #444444,
            'border': 1px solid rgba(black, 0.15),
            'padding': 1.5em
        )
    ), $custom);

    @include module('accordion') {

        @include component('panel') {
            position: relative;
        }

        @include component('title') {
            display: block;
            margin: 0;

            @include modifier('active') {
                display: block;
            }
        }

        @include component('content') {
            margin: 0;
            margin-top: -1px;

            // hide by default
            display: none;

            @include modifier('active') {
                display: block;
            }
        }

        @content;

    }

}
```

At this point, it should be fairly clear that we have now abstracted a new layer on-top of our `accordion` module. We have separated cosmetic styles from structural and layout related styles. This is a good thing, we can do things with this. It's worth re-iterating at this point that we are also not tightly-coupling any styles to specific class names. We are treating the module as something with components and modifiers, which can then have configurable properties.

So now to understand how to map properties in the default configuration to components and modifiers. This is covered in detail on the [Configuring a Module](Configuring-a-Module) page, but let's quickly reiterate by first looking at how to pass CSS to a component via configuration.

When including a component in a module (e.g. including the `title` component inside `_accordion.scss`), the component will search the configuration for a key whose name corresponds to the name of the component. So in our example, including the `title` component will search the configuration and locate the `title` key. If the value for this key is a map, all CSS styles found in this map will be output in the component.

If you are not including the component in the module, you can still inject styles in-to a component by prepending the key with an underscore (e.g. `_title`).

Adding CSS to modifiers via configuration works in a similar way, except they typically require the key to be prepended with hyphen, `-`, to signify that the key corresponds to a modifier, e.g:

 ```scss
@include accordion((
    '-highlight': (
        'background': pink
    )
));
```

Would output the following:

```scss
[class*='accordion-'][class*='-highlight'] {
    background: pink;
}
```

However, there are exceptions, as is demonstrated in our `accordion` example. `active` is a special whitelisted key which does not need to be prepended with `-` to create a modifier. Now that we can inject styles into the module's components and modifiers via configuration, what about injecting styles into things like _pseudo elements_ and _pseudo states_?

```scss
@mixin accordion($custom: ()) {

    $accordion: config((
        'title': (
            'hover': (
                'background': #FF2B2B,
                'color': #FFFFFF
            )
        ),
    ), $custom);

    @include module('accordion') {

        @include component('title') {
            &:hover {
                background: this('title', 'hover', 'background');
                color: this('title', 'hover', 'color');
            }
        }

    }

}
```

We now run into several of the same old problems we've previously encountered (i.e. hard-coding trivial properties despite their values being configurable). Synergy provides an elegant way to deal with situations like this using the [`get-styles()`](http://esr360.github.io/Synergy/docs/sass/#undefined-mixin-get-styles) mixin, allowing us to now do:

```scss
@mixin accordion($custom: ()) {

    $accordion: config((
        'title': (
            'hover': (
                'background': #FF2B2B,
                'color': #FFFFFF
            )
        ),
    ), $custom);

    @include module('accordion') {

        @include component('title') {
            &:hover {
                @include get-styles(this('title', 'hover'));
            }
        }

    }

}
```

And to go one step further, `hover` is a whitelisted key as well, meaning that the `get-styles` mixin does not need to be called within the `hover` pseudo state of a module or component:

```scss
@mixin accordion($custom: ()) {

    $accordion: config((
        'title': (
            'hover': (
                'background': #FF2B2B,
                'color': #FFFFFF
            )
        ),
    ), $custom);

    @include module('accordion') {

        @include component('title') {}

    }

}
```

The only thing that is currently left hard-coded is the `accordion` key name that we pass to the `module` mixin. Ideally this value would also be configurable, since we don't want to tightly couple any styles or properties to just one possible public module name, allowing us to freely change `accordion` to `details` without having to touch the source code...

One more whitelisted key is `name`. If the module function is not passed a key, it will look for this `name` value in the module configuration, allowing us to now do:

```scss
@mixin accordion($custom: ()) {

    $accordion: config((
        'name': 'accordion',
         ...
    ), $custom);

    @include module {
        ...
    }

}
```

Looking at the complete `_accordion.scss` file now, we have:

```scss
@mixin accordion($custom: ()) {

    $accordion: config((
        'name': 'accordion',
        'title': (
            'line-height': 1,
            'background': transparent,
            'color': #82EF34,
            'border': 1px solid rgba(black, 0.15),
            'padding': 1em,
            'transition': 0.4s,
            'active': (
                'background': #F93983,
                'color': #FFFFFF,
                'border-color': transparent
            ),
            'hover': (
                'background': #FF2B2B,
                'color': #FFFFFF
            )
        ),
        'content': (
            'background': #FFFFFF,
            'color': #444444,
            'border': 1px solid rgba(black, 0.15),
            'padding': 1.5em
        )
    ), $custom);

    @include module {

        @include component('panel') {
            position: relative;
        }

        @include component('title') {
            display: block;
            margin: 0;

            @include modifier('active') {
                display: block;
            }
        }

        @include component('content') {
            margin: 0;
            margin-top: -1px;

            // hide by default
            display: none;

            @include modifier('active') {
                display: block;
            }
        }

        @content;

    }

}
```

Read the [Configuring a Module](Configuring-a-Module) page to learn more.

So what position does that leave us in? We could now slightly restructure out architecture and create multiple themes using the same source code but with completely different results:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|-- themes
|   |-- Synergy
|   |   |-- synergy.scss
|   |-- Buzz
|   |   |-- buzz.scss
|-- _app.scss
```

Imagine having heaps of modules with no trivial styles bound to them, giving you the freedom to apply cosmetic updates with little to no risk of breaking anything or having any undesired effects. You could create entire new modifiers for modules using only configuration, for specific themes only etc.

#### synergy.scss (default styles)

```scss
@import '../../app';

@include accordion;

/* Equivalent to:
@include accordion((
    'title': (
        'line-height': 1,
        'background': transparent,
        'color': #82EF34,
        'border': 1px solid rgba(black, 0.15),
        'padding': 1em,
        'transition': 0.4s,
        'active': (
            'background': #F93983,
            'color': #FFFFFF,
            'border-color': transparent
        ),
        'hover': (
            'background': #FF2B2B,
            'color': #FFFFFF
        )
    ),
    'content': (
        'background': #FFFFFF,
        'color': #444444,
        'border': 1px solid rgba(black, 0.15),
        'padding': 1.5em
    )
));
*/
```

##### CSS Output

```css
.accordion_panel,
[class*='accordion_panel-'] {
    position: relative;
}
.accordion_title,
[class*='accordion_title-'] {
    display: block;
    margin: 0;
    line-height: 1;
    background: transparent;
    color: #82EF34;
    border: 1px solid rgba(0, 0, 0, 0.15);
    padding: 1em;
    transition: 0.4s;
}
[class*='accordion_title-'][class*='-active'] {
    display: block;
}
[class*='accordion_title-'][class*='-active'] {
    background: #F93983;
    color: #FFFFFF;
    border-color: transparent;
}
.accordion_title:hover,
[class*='accordion_title-']:hover {
    background: #FF2B2B;
    color: #FFFFFF;
}
.accordion_content,
[class*='accordion_content-'] {
    margin: 0;
    margin-top: -1px;
    display: none;
    background: #FFFFFF;
    color: #444444;
    border: 1px solid rgba(0, 0, 0, 0.15);
    padding: 1.5em;
}
[class*='accordion_content-'][class*='-active'] {
    display: block;
}
```

#### buzz.scss (custom styles)

```scss
@import '../../app';

@include accordion((
    '-round': (
        '_title': (
            'border-top-left-radius': 6px,
            'border-top-right-radius': 6px,
        ),
        '_content': (
            'border-bottom-left-radius': 6px,
            'border-bottom-right-radius': 6px,
        )
    ),
    'title': (
        'background': #02EACF,
        'color': #FFFFFF,
        'active': (
            'background': #00C9B1
        ),
        'hover': (
            'background': #00D6B9
        )
    ),
    'content': (
        'padding': 1em,
        '-deep': (
            'padding': 2em
        )
    )
));
```

##### CSS Output

```css
.accordion_panel,
[class*='accordion_panel-'] {
    position: relative;
}
.accordion_title,
[class*='accordion_title-'] {
    display: block;
    margin: 0;
    line-height: 1;
    background: #02EACF;
    color: #FFFFFF;
    border: 1px solid rgba(0, 0, 0, 0.15);
    padding: 1em;
    transition: 0.4s;
}
[class*='accordion_title-'][class*='-active'] {
    display: block;
}
[class*='accordion_title-'][class*='-active'] {
    background: #00C9B1;
    color: #FFFFFF;
    border-color: transparent;
}
.accordion_title:hover,
[class*='accordion_title-']:hover {
    background: #00D6B9;
    color: #FFFFFF;
}
.accordion_content,
[class*='accordion_content-'] {
    margin: 0;
    margin-top: -1px;
    display: none;
    background: #FFFFFF;
    color: #444444;
    border: 1px solid rgba(0, 0, 0, 0.15);
    padding: 1em;
}
[class*='accordion_content-'][class*='-active'] {
    display: block;
}
[class*='accordion_content-'][class*='-deep'] {
    padding: 2em;
}
[class*='accordion-'][class*='-round'] .accordion_title,
[class*='accordion-'][class*='-round'] [class*='accordion_title-'] {
    border-top-left-radius: 6px;
    border-top-right-radius: 6px;
}
[class*='accordion-'][class*='-round'] .accordion_content,
[class*='accordion-'][class*='-round'] [class*='accordion_content-'] {
    border-bottom-left-radius: 6px;
    border-bottom-right-radius: 6px;
}
```

Looking at the differences in output demonstrates the power of being able to utilise a module's configuration to essentially create the cosmetic aspects of your UI.

At this stage, if we're looking for ways to improve the module, we could think about isolating the default configuration from the source code - whilst at this stage this wouldn't add much value, down the line there is potential to expose/share the configuration with JavaScript, plus it cleans up the source code of the file.

With these things in mind, consider an architecture than now resembles the following:

```
|-- modules
|   |-- accordion
|   |   |-- _accordion.scss
|   |   |-- accordion.js
|   |   |-- accordion.json
|-- themes
|   |-- Synergy
|   |   |-- synergy.scss
|   |   |-- synergy.js
|-- _app.scss
|-- app.js
```

Extracting the configuration from `_accordion.scss` and converting it to JSON leaves us with:

```json
{
    "accordion": {
        "title": {
            "line-height": 1,
            "background": "transparent",
            "color": "#82EF34",
            "border": "1px solid rgba(black, 0.15)",
            "padding": "1em",
            "transition": "0.4s",
            "active": {
                "background": "#F93983",
                "color": "#FFFFFF",
                "border-color": "transparent"
            },
            "hover": {
                "background": "#FF2B2B",
                "color": "#FFFFFF"
            }
        },
        "content": {
            "background": "#FFFFFF",
            "color": "#444444",
            "border": "1px solid rgba(black, 0.15)",
            "padding": "1.5em"
        }
    }
}
```

As long as we're using [sass-json-importer](https://github.com/Updater/node-sass-json-importer), we can now import the JSON file into our Sass file:

```scss
@import '../../modules/accordion/accordion.json';

@mixin accordion($custom: ()) {

    $accordion: $accordion, $custom);

    @include module {

        @include component('panel') {
            position: relative;
        }

        @include component('title') {
            display: block;
            margin: 0;

            @include modifier('active') {
                display: block;
            }
        }

        @include component('content') {
            margin: 0;
            margin-top: -1px;

            // hide by default
            display: none;

            @include modifier('active') {
                display: block;
            }
        }

        @content;

    }

}
```

This is now merely 38 lines long, for the entire source code for an accordion Sass file (albeit a purely hypothetical one), offering the flexibility of infinite cosmetic variations upon inclusion. The configuration can also be imported into `accordion.js`, and hence can also used to store configuration relating to 
the JavaScript.

Abstracting this new layer from your project's styles allows you to keep all the CSS logic and functionality in the Sass files, using the Synergy mixins to define the layout and structure, leaving you to style the look and feel agnostically.

For a more complete, real example of this, checkout the [Sass source](https://github.com/esr360/One-Nexus/blob/master/assets/modules/objects/dropdown/_dropdown.scss) and the corresponding [https://github.com/esr360/One-Nexus/blob/master/assets/modules/objects/dropdown/dropdown.json](JSON configuration) for a Dropdown Menu module.

Synergy provides a JavaScript framework for selecting and manipulating modules, components and modifiers. Check out the [JavaScript Wiki Page](JavaScript) for more information.