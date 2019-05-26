## Requirements

* Node.js
* React/ReactDOM

## Installation/Setup

```
npm install --save @onenexus/synergy
```

One-Nexus is a framework consisting of several libraries, but is not a library in and of itself, so installation is a simple as importing the framework.

> `React` and `ReactDOM` need to be defined on the global scope before importing Synergy

```
import React from 'react';
import ReactDOM from 'react-dom';

Object.assign(window, { React, ReactDOM });

import '@onenexus/synergy';
```

## Sass Setup

If using Sass, you will need to configure your compiler to use [`Synergy-Sass-Importer`](https://github.com/One-Nexus/Synergy-Sass-Importer).

> See the [Using Sass With Synergy](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy) page for more information