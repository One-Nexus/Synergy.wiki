A `module interaction` is a method that is called when a defined `user interaction` occurs on a module or component.

Example interactions/methods:

* `toggle`
* `show`
* `hide`
* `open`
* `close

Typically, a module interaction will either add or remove a [`modifier`](#TODO) on the target module/component.

###### Example Using Synergy + React/JSX 

```jsx
<Button onClick={this[method]}>Click to tigger interaction</Button>
```