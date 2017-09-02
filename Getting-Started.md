> Upon reading this page, you should already have a successful installation of Synergy in a new or existing project. If you haven't, head over to the [Installation](installation) page.

#### Useful Pages To Read Before Continuing

* [Repository Overview](https://github.com/esr360/Synergy)
* [What Is Synergy](What-Is-Synergy)
* [Sass Walkthrough](Sass-Walkthrough)

After installed and importing/including Synergy into your project, you may wish to tweak some of the Synergy [environment configurations](Environment-Configuration) to suit your project.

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

#### Pages To Checkout Next

* [Sass Mixins](Sass-Mixins)
* [JavaScript](Installation)
* [Creating a Theme](Creating-a-Theme)