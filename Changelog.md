### Version 3.10.3

Released: 1st July 2018

###### Release Notes

* Updating to node-sass 4.9.0
* Fixing regression bugs as a result of node-sass update

### Version 3.10.0

Released: 20th June 2018

###### Release Notes

* Added callback functions to `component` and `modifier` DOM methods
* Allowing `<Component>`'s to accept event handlers as props
* Allow passing of custom HTML tag to `<Module>`
* Set module modifiers by passing as empty prop
* Adding `<Wrapper>` and `<Group>` components
* Specify list of CSS classes to add via empty prop
* Allow passing of CSS through Sass map istead of through `@content`
* Adding `sub-component` Sass mixin
* Adding `pseudo-state` Sass mixin
* Adding `Synergize` class (extends `React.Component`)
* Dynamically fetch `<Component>` onClick event from window.Synergy object
* Option to render content by passing as `content` prop
* Set `<Module>` as another module by passing module name as prop
* Dynamically set `tag` prop on module if `name` prop is valid HTML tag
* Get HTML attributes from props
* Components now render with a `data-component` attribute
* Allow passing of data-attributes to module
* Append content before/after module through `before` and `after` props
* Removing Bower
* General refactoring, syntax improvements and bug fixes

### Version 3.9.2

Released: 13th January 2018

###### Release Notes

* Fixing bug where only first modifier in module.jsx was parsed

### Version 3.9.1

Released: 11th January 2018

###### Release Notes

* Exporting transpiled module instead of ES6

### Version 3.9.0

Released: 10th January 2018

###### Release Notes

* Now compatible with Node-Sass/Libsass (hence no longer dependent on Ruby) 👯‍♂️
* Ability to render components with React 😎
* Replacing Grunt with Webpack 🙏
* Replacing scss-lint with stylelint
* General minor improvements

### Version 3.8.1

Released: 6th October 2017

###### Release Notes

* Fixing issue with `this()` function error warning

### Version 3.8.0

Released: 4th October 2017

###### Release Notes

* add sass warn message when this('option') doesn't exist
* fixing issues of module-tree functon stripping hyphens from module name
* improving how CSS styles are passed to modules
* processes values in "active" and "hover" entries in config
* refactoring Synergy.js
* adding selector() function
* allow passing of custom parser to parse configuration
* adding deepextend JS module
* making component and modifier glue configurable

### Version 3.7.0

Released: 30th July 2017

###### Release Notes

* Splitting JS into smaller functions

### Version 3.6.0

Released: 11th June 2017

###### Release Notes

* Synergy JS module rewritten in ES6
* Removing Sass-JSON as dependency, replacing with Sass-JSON-Vars
* Updating Sass-Boost dependency
* Dependences now node modules instead of git submodules
* Improving options mixin
* Adding `value-enabled()` utility function
* Adding `enabled()` utility function
* Allow modules to have default modifiers
* Allow extending of modifiers when including module
* Allow combining of modifiers when including module
* Allow module output to be disabled
* Removing `overwrite()` mixin
* Removing `overwrite-component()` mixin
* `module()` mixin is now nestable
* `component()` mixin is now nestable
* Adding JavaScript unit tests

### Version 3.5.0

Released: 11th November 2016

###### Release Notes

* [#6](https://github.com/esr360/Synergy/issues/6) adding ability to customize module:component:modifier glue
* [#10](https://github.com/esr360/Synergy/issues/10) adding ability to pass custom CSS when including module
* general grooming of source code

### Version 3.4.1

Released: 21st October 2016

###### Release Notes

* fixing issue with commit hash used in bower install

### Version 3.4.0

Released: 21st October 2016

###### Release Notes

* removing custom functions and adding [Sass-Boost](https://github.com/esr360/Sass-Boost) dependency
* added as npm package
* added unit tests

### Version 3.3.0

Released: 5th August 2016

###### Release Notes

* recoded using vanilla JS, removing jQuery as a dependency
* removing `isModifier()` JS function
* improving `_option()` JS function
* renaming global `_module` variable to `_modules`
* adding new `data` option to `module` mixin for data-attributes
* improving `component` mixin logic and functionality
* improving `modifier` mixin logic and functionality
* improving JSON output by removing superfluous keys
* adding SassDoc compatibility
* re-adding bower support

### Version 3.2.0

Released: 14th February ♥ 2016

###### Release Notes

* separating source code into individual files
* allow creation of modules without configuration
* removing `nested-modifier()` mixin - no longer needed as regular `modifier()` mixin now more intelligent
* adding ability to extend entire module + modifiers within another
* adding 'this' function to access current modules config
* renaming `default` to more semantic `enabled` for option mixin
* adding `at-root` option to `overwrite()` mixin
* renaming `stylesConfigJSON` selector to `modulesConfigJSON`
* bower support dropped

### Version 3.1.0

Released: 18th November 2015

###### Release Notes

* adding `$is` and `$not` options to `overwrite-component` mixin (previously `overwrite-sub`)
* renaming `component()` mixin to `module()`
* renaming `sub-component()` mixin to `component()`
* renaming `overwrite-sub()` mixin to `overwrite-component()`

### Version 3.0.0

Released: 22nd October 2015

###### Release Notes

* new **modular.js** extension - talk betwen CSS and JS
* removing the need to define component name when including `component()`
* more intelligent `overwrite()` mixin with more options
* more intelligent `modifier()` mixin with more options
* adding `$parent` option to `extend()` mixin
* removing media query option from `context()` mixin
* renaming 'setting' & 'option' mixins to 'option' and 'value' 
* general improvements to code and performance

### Version 2.7.0

Released: 10th August 2015

###### Release Notes

* adding ability to add basic media queries via `context()` mixin

### Version 2.6.0

Released: 9th August 2015

###### Release Notes

* adding `context()` mixin (with 1 predefined contextual helper)
* adding `$special` paremeter to `overwrite()` mixins (with 1 predefined parameter)
* removing the need to define `$config` variable in each module
* renaming `$config` parameter to `$custom`

### Version 2.5.0

Released: 9th August 2015

###### Release Notes

* adding ability to apply global sub-component styles

### Version 2.4.0

Released: 8th August 2015

###### Release Notes

* adding ability to overwrite components from any main component

### Version 2.3.0

Released: 8th August 2015

###### Release Notes

* adding ability for modifier mixins to accept multiple parameters

### Version 2.2.0

Released: 8th August 2015

###### Release Notes

* adding ability to accept multiple components per mixin

### Version 2.1.0

Released: 7th August 2015

###### Release Notes

* adding `overwrite-component()` mixin

### Version 2.0.0

Released: 7th August 2015

###### Release Notes

* removing `nested-component()` mixin
* adding `overwrite()` mixin
* adding `sub-component()` mixin
* re-coded `modifier()` mixin to work on nested objects