Synergy by default uses JavaScript to handle a module's styles ([learn more](https://github.com/One-Nexus/Synergy/wiki/Styling-Modules)). You can alternatively use Sass for styling your modules.

> Synergy uses [Cell](https://github.com/One-Nexus/Cell) for styling modules with Sass

* [Importing Sass File Into The Interface](#importing-sass-file-into-the-interface)
* [Single App Sass file](#single-app-sass-file)
* [Environment Variables](#environment-variables)

> Checkout [Synergy-Boilerplate-Sass](https://github.com/One-Nexus/Synergy-Boilerplate-Sass) for a minimal working demo

## Importing Sass File Into The Interface

The best way to inject your module's Sass styles into your app is by importing the module's Sass file into your [module's interface](https://github.com/One-Nexus/Synergy/wiki/Module-Interface), ensuring you have an appropriate loader (e.g. [Webpack's Sass Loader](https://github.com/webpack-contrib/sass-loader)).

##### Example

###### Accordion.jsx

```jsx
import layout from './layout.scss';

...
```

###### config.js

> Learn more about using [JavaScript/JSON for configuration](https://github.com/One-Nexus/Synergy/wiki/Module-Realms#configuration)

```js
export default (theme) => ({
    'name': 'accordion',
    ...
});
```

###### layout.scss

> You must import the `Cell` library into module's Sass file

> Ensure your Sass compiler is setup to use the [Synergy-Sass-Importer](https://github.com/One-Nexus/Synergy-Sass-Importer)

```scss
@import '~@onenexus/cell/dist/cell';
@import 'config.js';

@include module {
    ...
}
```

>__Tip:__ Checkout the[`sass-resource-loader`](https://github.com/shakacode/sass-resources-loader) package if you want to avoid having to import Cell into every module's Sass file

## Single App Sass file

Alternatively, you can go a bit more old-school and have a single `.css` file for your app, which will require a corresponding `app.scss` file or equivalent thereof.

Taking an `Accordion` module as an example, the project may resemble the following (note the `app.scss` file):

```
|-- modules
|   |-- Accordion
|   |   |-- Accordion.jsx
|   |   |-- config.js
|   |   |-- interactions.js
|   |   |-- styles.scss
|-- app.scss
```

Import all required modules' corresponding Sass files:

###### app.scss

```scss
@import '/modules/Accordion/styles';
...
```

###### Import `app.scss` Into Your App

> Ensure you have the correct Sass/Scss loaders setup

```js
import './app.scss';
...
```

## Environment Variables

You can pass [environment variables](https://github.com/One-Nexus/Synergy/wiki/Environment-Variables) to the Sass realm, or in other words set globals variables in Sass during compile time through node.

### Using Webpack

* import `transformJStoSass` from [`sass-json-importer`](https://github.com/One-Nexus/sass-json-importer) (installed with Synergy)
* pass data as argument to `transformJStoSass` function and assign to [`data` property of `sass-loader`](https://github.com/webpack-contrib/sass-loader#environment-variables)

###### webpack.config.babel.js

```js
import { transformJStoSass } from '@onenexus/sass-json-importer';

export default function(env) {
    return {
        ...
        module: { 
            loaders: [ 
                {
                    test: /\.scss$/,
                    use: [
                        ...
                        {
                            loader: 'sass-loader', 
                            options: {
                                data: transformJStoSass({
                                    someProperty: 'someValue'
                                }),
                                ...
                            }
                        }
                    ]
                }
            ] 
        },
        ...
    }
```

...`someProperty` will now be available in Sass:

```scss
@debug $someProperty; // outputs 'someValue'
```

### Using Synergy-Sass-Importer

> See the [`APP`](https://github.com/One-Nexus/Synergy-Sass-Importer/wiki/Passing-Themes-to-Sass-Through-Node#APP) option of Synergy-Sass-Importer