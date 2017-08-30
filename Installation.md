### Requirements

* [Ruby Sass 3.4+](http://sass-lang.com/install)
* [Node.js](https://nodejs.org/en/)<sup>[1]</sup>
* [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars)<sup>[2]</sup>

<sub><sup><sup>[1]</sup> Only required is using Synergy.js</small></sup></sub>

<sub><sup><sup>[2]</sup> Only required if using JSON configuration</sup></sub>

> Ensure your paths are correct as they may differ from below

### Via NPM

```
npm install Synergy --save
```

```css
@import '../node_modules/Synergy/dist/synergy';
```

### Via Bower

```
bower install Synergy --save
```

```css
@import '../bower_components/Synergy/dist/synergy';
```

### Via Git Clone

```
git clone https://github.com/esr360/Synergy.git
```

```css
@import '../Synergy/dist/synergy';
```

### As Git Submodule

```
git submodule add https://github.com/esr360/Synergy.git vendor
```

```css
@import '../vendor/Synergy/dist/synergy';
```

### Download

> [Download _synergy.scss](dist/_Synergy.scss)

```scss
@import 'PATH/TO/synergy';
```

> [Download synergy.min.js](dist/synergy.min.js)

```html
<script src="PATH/TO/synergy.min.js"></script>
```

---

### If sharing configuration between Sass/JS

Install the [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars) Ruby Gem:

```
gem install sass-json-vars
```

Require/import the Synergy module into your project's JS (the below assumes you have installed Synergy using either NPM or Yarn):

```js
import Synergy from 'Synergy';
```

Or:

```js
var Synergy = require('Synergy');
```

> N.B you will need a module bundler like [Webpack](https://babeljs.io/) in order to require/import modules

You will also need to configure your Sass compiler to use [Sass JSON Vars](https://github.com/vigetlabs/sass-json-vars) as the importer:

#### CLI

```
sass /PATH/TO/app.scss -r sass-json-vars
```

#### Grunt

> N.B Synergy requires Ruby Sass, so if using Grunt you should use the [grunt-contrib-sass](https://github.com/gruntjs/grunt-contrib-sass) compiler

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

#### Gulp

> N.B Synergy requires Ruby Sass, so if using Gulp you should use the [Gulp Ruby Sass](https://github.com/sindresorhus/gulp-ruby-sass) compiler

```js
gulp.task('sass', function () {
 return gulp.src('/PATH/TO/app.scss ')
   .pipe(sass({require: 'sass-json-vars'}).on('error', sass.logError))
   .pipe(gulp.dest('./css'));
});
```