## Requirements

* Node.js
* React ^16.12.0

## Installation/Setup

```
npm install --save @onenexus/synergy
```

###### Basic

```jsx
import React from 'react';
import { Module, Component } from '@onenexus/synergy';

...
```

###### Complete

```jsx
import React from 'react';
import {
  Container, 
  Module, 
  Wrapper, 
  Group, 
  Component, 
  SubComponent, 
  Provider, 
  useTheme, 
  useConfig, 
  useUtils
} from '@onenexus/synergy';

...
```

###### Simplified Complete

```jsx
import React from 'react';
import * as Synergy from '@onenexus/synergy';

...
```

## Sass Setup

If using Sass, you will need to configure your compiler to use [`Synergy-Sass-Importer`](https://github.com/One-Nexus/Synergy-Sass-Importer).

> See the [Using Sass With Synergy](https://github.com/One-Nexus/Synergy/wiki/Using-Sass-With-Synergy) page for more information