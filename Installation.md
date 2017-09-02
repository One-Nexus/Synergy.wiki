#### Requirements

* [Ruby Sass 3.4+](http://sass-lang.com/install)
* [Node.js](https://nodejs.org/en/)<sup>[1]</sup>
* [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars)<sup>[1]</sup> - `gem install sass-json-vars`

<sup><sup>[1]</sup> Only required if using JSON configuration</sup>

#### Via NPM

```
npm install Synergy --save
```

#### Via Bower

```
bower install Synergy --save
```

#### Via Git Clone

```
git clone https://github.com/esr360/Synergy.git
```

#### As Git Submodule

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

#### JavaScript

```js
import Synergy from 'Synergy';
```

Or:

```js
var Synergy = require('Synergy');
```

> You will need a module bundler like [Webpack](https://babeljs.io/) in order to require/import modules

---

If you intended to use JSON configuration for your Synergy modules, you will also need to configure your Sass compiler to use [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars) as the importer:

##### CLI

```
sass /PATH/TO/app.scss -r sass-json-vars
```

##### Grunt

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

##### Gulp

> Synergy requires Ruby Sass, so if using Gulp you should use the [Gulp Ruby Sass](https://github.com/sindresorhus/gulp-ruby-sass) compiler

```js
gulp.task('sass', function () {
 return gulp.src('/PATH/TO/app.scss ')
   .pipe(sass({require: 'sass-json-vars'}).on('error', sass.logError))
   .pipe(gulp.dest('./css'));
});
```