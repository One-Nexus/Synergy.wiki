##### Requirements

* Ruby Sass 3.4+
* Nods.js 6+

##### Development Tools

* Grunt
* Babel
* Mocha

To develop Synergy for either contributing or personal purposes, follow these recommendations:

#### Either Fork or Clone the Repo

```bash
git clone https://github.com/esr360/Synergy.git
```

#### Install Node Modules

```bash
# cd Synergy/
npm install
```

#### Install Grunt

```bash
npm install -g grunt-cli
```

#### Install Sass JSON Vars

```bash
gem install sass-json-vars
```

---

You should now be able to use Grunt to run the various development tasks:

```bash
# Lint JS & Scss files
grunt lint

# Run JS & Scss unit tests
grunt test

# Generate distribution file (Scss)
grunt concat

# Generate SassDoc and JSDoc pages
grunt docs

# Run all of the above
grunt compile

# Run `compile` and set up a watch task for JS and Scss files
grunt
```