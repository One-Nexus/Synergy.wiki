##### Requirements

* Ruby or [Node.js](https://nodejs.org/en/)

#### Install Via NPM

> NPM modules are case sensitive; be sure to capitalise the `S` in `Synergy`

```
npm install Synergy --save
```

#### Install Via Bower

```
bower install Synergy --save
```

#### Install Via Git Clone

```
git clone https://github.com/esr360/Synergy.git
```

#### Install As Git Submodule

```
git submodule add https://github.com/esr360/Synergy.git vendor
```

#### Download

> [Download _synergy.scss](https://github.com/esr360/Synergy/blob/master/dist/_synergy.scss)

> [Download synergy.min.js](https://github.com/esr360/Synergy/blob/master/dist/synergy.min.js)

---

Once installed, Synergy needs to be imported into your project:

#### Sass

```css
@import 'PATH/TO/Synergy/dist/synergy';
```

#### JavaScript (skip if you are loading `synergy.min.js` manually)

```js
import { Synergy } from 'Synergy';
// Or if you want to render components with React:
import { Synergy, Module, Component } from 'Synergy';
```

Or:

```js
const Synergy = require('Synergy').Synergy;
//And if you want to render components with React:
const Module = require('Synergy').Module;
const Component = require('Synergy').Component;
```

---

If you intended to use JSON configuration for your Synergy modules, you will also need to configure your Sass compiler to use [node-sass-json-importer](https://www.npmjs.com/package/node-sass-json-importer) if you are using Node-Sass, or [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars) if you are using Ruby Sass:

##### Node-Sass

> npm install --save-dev node-sass-json-importer

###### CLI

```
node-sass /PATH/TO/app.scss --importer=node_modules/node-sass-json-importer/dist/node-sass-json-importer.js
```

###### Webpack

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

##### Ruby Sass

> gem install sass-json-vars

###### CLI

```
sass /PATH/TO/app.scss -r sass-json-vars
```

###### Grunt

> Synergy requires Ruby Sass, so if using Grunt you should use the [grunt-contrib-sass](https://github.com/gruntjs/grunt-contrib-sass) compiler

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

###### Gulp

> Synergy requires Ruby Sass, so if using Gulp you should use the [Gulp Ruby Sass](https://github.com/sindresorhus/gulp-ruby-sass) compiler

```js
gulp.task('sass', function () {
 return gulp.src('/PATH/TO/app.scss ')
   .pipe(sass({require: 'sass-json-vars'}).on('error', sass.logError))
   .pipe(gulp.dest('./css'));
});
```