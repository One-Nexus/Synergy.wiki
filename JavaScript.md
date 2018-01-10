The `Synergy()` function accepts an input which will match one or more elements in the DOM, and a callback parameter will act upon each matched HTML element.

### Parameters

The `Synergy()` function accepts 4 parameters:

* `els` {String|NodeList|HTMLElement} - The element(s) on which to call `callback`
* `callback` {function} - The function to call on each element matched by `els`
* `config` {Object} - Default confiuration to use for the function
* `custom` {Object} - Custom configuration to use when calling the function

```js
Synergy(els, callback, config, custom);
```

#### Parameter - `els`

The `els` parameter can either be a single HTML Element, a NodeList, or a string. If a NodeList is passed, the callback function will iterate on each element in the NodeList. To match all elements of a specific module, pass the module name as a string. A DOM query selector can also be passed as a string.

##### Examples

```html
<div class="foo" id="bar">...</div>
```

The below examples would all target the above HTML element:

```js
Synergy(document.getElementByID('bar'), function() {...});
Synergy(document.querySelectorAll('.foo'), function() {...});
Synergy('.foo', function() {...});
Synergy('foo', function() {...});
```

#### Parameter - `callback`

The callback parameter is a callback function with 3 paramaters available: `function(el, options, exports)`

##### Paramater - `el`

This will be a single HTML Element - if you passed a NodeList to the main function the callback will iterate through each element, accessed by this parameter.

##### Paramater - `options`

This returns a merged object of the objects retreived by the original `config` and `custom` parameters.

##### Paramater - `exports`

This returns the available [exports](#methods) of the Synergy module (currently ['modifier'](#method---modifiermodifier-operator) and ['component'](#method---componentcomponent-operator)).

##### Examples

```html
<div class="foo-buzz" id="bar">...</div>
```

```js
const defaults = {
    foo: 'fizz',
    bar: 2
};

Synergy('foo', function(el, options, exports) {

    console.log(options.foo); // returns 'qux'
    console.log(options.bar); // returns 2
    console.log(el.id); // returns 'bar'
    console.log(el.modifier('buzz')); // returns true

}, defaults, {foo: 'qux'});
```

#### Parameter - `config`

This is a JavaScript object containing any default configuration to use for the callback, which will get merged with the `custom` object.

#### Parameter - `custom`

This is a JavaScript object containing any default configuration to use for the callback, which will get merged with the `config` object.

### Methods

#### Method - `modifier(modifier, operator)`

##### Parameter - `modifier`

String - the modifier of interest

##### Parameter - `operator`

If this parameter is passed as either `set` or `unset`, the modifier will either be set or unset on the target element.

##### Examples

```html
<div class="foo-fizz-buzz">...</div>
```

```js
Synergy('foo').modifier('fizz'); // returns true
Synergy('foo').modifier('buzz'); // returns true
Synergy('foo').modifier('qux'); // returns false
Synergy('foo').modifier(); // returns ['fizz', 'buzz']
Synergy('foo').modifier('baz', 'set'); // sets new modifier of 'baz'
Synergy('foo').modifier('fizz', 'unset'); // unsets 'fizz' modifier
```

#### Method - `component(component, operator)`

##### Parameter - `modifier`

String - the component of interest

##### Parameter - `set`

If this parameter is passed as either `set` or `unset`, the component will either be set or unset on the target element.

##### Examples

```html
<div id="foo">
    <div class="foo_fizz" id="fooFizz"></div>
    <div class="foo_buzz" id="fooBuzz">...</div>
</div>
```

```js
const el_1 = document.getElementByID('foo');
const el_2 = document.getElementByID('fooFizz');

Synergy(el_1).component('fizz'); // returns HTML Element
Synergy(el_1).component('buzz'); // returns HTML Element
Synergy(el_1).component('qux'); // returns false
Synergy(el_2).component(); // returns ['fizz']
Synergy(el_1).component('baz', 'set'); // sets new component of 'baz'
Synergy(el_1).component('fizz', 'unset'); // unsets 'fizz' component
```

A useful tip is to add the `component` and `modifier` methods to the global `Element` prototype:

```js
Element.prototype.component = function(component, operator) {
    return Synergy(this).component(component, operator, this);
};

Element.prototype.modifier = function(modifier, operator) {
    return Synergy(this).modifier(modifier, operator, this);
};
```