> Upon reading this page, you should already have a successful installation of Synergy in a new or existing project. If you haven't, head over to the [Installation](installation) page.

#### Useful Pages To Read Before Continuing

* [Repository Overview](https://github.com/esr360/Synergy)
* [What Is Synergy](What-Is-Synergy)
* [Sass Walkthrough](Sass-Walkthrough)

After installing and importing/including Synergy into your project, you may wish to tweak some of the Synergy [environment configurations](Environment-Configuration) to suit your project.

A useful tip is to add `component` and `modifier` functions to the `Element` prototype:

```js
Element.prototype.component = function(component, operator) {
    return Synergy(this).component(component, operator, this);
};

Element.prototype.modifier = function(modifier, operator) {
    return Synergy(this).modifier(modifier, operator, this);
};
```

This lets you do things like:

```js
Synergy('testModule', testModule => {
    testModule.component('fizz')[0].modifier('buzz', 'set');
});
```

Instead of having to do:

```js
Synergy('testModule', testModule => {
    Synergy(testModule.component('fizz')[0]).modifier('buzz', 'set');
});
```

The next thing to do is to ensure that the Synergy installation has been successful. To do that, we can write a quick test module and see if it compiles, and check the output. Add the following somewhere in your project's Sass (after importing Synergy):

```scss
@include module('testModule') {
    @include component('fizz') {
        @include modifier('buzz') {
            color: HoneyDew;
        }
    }
}
```

If Synergy has been successfully installed, upon compilation you should should be able to see the following CSS in your output:

```css
[class*='testModule_fizz-'][class*='-buzz'] {
    color: HoneyDew;
}
```

Next, in your HTML write the following:

```html
<div class="testModule">
    <div class="testModule_fizz-buzz">HoneyDew</div>
</div>
```

Now add the following in your JS:

```js
Synergy('testModule', testModule => {
    testModule.component('fizz')[0].modifier('buzz', 'unset');
});
```

On page load you should see the `buzz` modifier be removed, leaving you with:

```html
<div class="testModule">
    <div class="testModule_fizz">HoneyDew</div>
</div>
```

#### Pages To Checkout Next

* [Sass Mixins](Sass-Mixins)
* [JavaScript](JavaScript)
* [Creating a Module](Creating-a-Module)