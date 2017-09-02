When using Synergy, it helps if the files which use Synergy are architectured in a particular way, though it is certainly not required.

The recommend structure of your UI elements' files is:

```
|-- src
|   |-- modules
|   |   |-- header
|   |   |   |-- _header.scss
|   |   |   |-- header.js
|   |   |   |-- header.json
|   |-- app.scss
|   |-- app.js
```

Or if using _themes_:

```
|-- UI
|   |-- modules
|   |   |-- header
|   |   |   |-- _header.scss
|   |   |   |-- header.js
|   |   |   |-- header.json
|   |-- themes
|   |   |-- Synergy
|   |   |   |-- synergy.scss
|   |   |   |-- synergy.js
|   |   |   |-- synergy.json
|   |-- _app.scss
|   |-- app.js
```

Even if you don't intend on having multiple themes, it is still recommend to go with the themes approach, as it allows you to separate where you import and include your modules.