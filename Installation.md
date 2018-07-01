### Requirements

* Sass 3.4+ (Node-Sass 4.9+)
* Node.js

### Install Via NPM

> NPM modules are case sensitive; be sure to capitalise the `S` in `Synergy`

```
npm install Synergy --save
```

### Download

> [Download _synergy.scss](https://github.com/esr360/Synergy/blob/master/dist/_synergy.scss)

> [Download synergy.web.min.js](https://github.com/esr360/Synergy/blob/master/dist/synergy.web.min.js)

### Sass Setup

> Import [this file](https://github.com/esr360/Synergy/blob/master/dist/_synergy.scss)

```scss
@import '../PATH/TO/synergy';
```

### JavaScript Setup

```js
import { Synergy } from 'Synergy';
```

### React Setup

###### Basic

```js
import { Module, Component } from 'Synergy';
```

###### Complete

```js
import { 
    Synergize, 
    Module, 
    Component, 
    Group, 
    Wrapper 
} from 'Synergy';
```

---

If you intend to use JSON configuration for your Synergy modules, you will also need to configure your Sass compiler to use [node-sass-json-importer](https://www.npmjs.com/package/node-sass-json-importer) if you are using Node-Sass, or [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars) if you are using Ruby Sass:

### Node-Sass

> npm install --save-dev node-sass-json-importer

##### CLI

```
node-sass /PATH/TO/app.scss --importer=node_modules/node-sass-json-importer/dist/node-sass-json-importer.js
```

##### Webpack

```
{
    test: /\.scss$/,
    use: [
        {loader: 'sass-loader', options: {
            importer: require('node-sass-json-importer'),
        }}
    ]
}
```

### Ruby Sass

> gem install sass-json-vars

##### CLI

```
sass /PATH/TO/app.scss -r sass-json-vars
```

##### Grunt

```js
sass: {
    dist: {
        options: {
            require: 'sass-json-vars'
        },
        files: {...}
    }
}
```

##### Gulp

```js
gulp.task('sass', function () {
   return gulp.src('/PATH/TO/app.scss ')
       .pipe(sass({require: 'sass-json-vars'}).on('error', sass.logError))
       .pipe(gulp.dest('./css'));
});
```