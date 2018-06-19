### Requirements

* Nods.js 6+

### Development Tools

* Babel
* Mocha

### Setup

To develop Synergy for either contributing or personal purposes, follow these recommendations:

###### Either Fork or Clone the Repo

```bash
git clone https://github.com/esr360/Synergy.git
```

###### Install Node Modules

```bash
# cd Synergy/
npm install
```

You should now be able to use the provided NPM scripts to run the various development tasks:

```bash
# Lint JS files
npm run lint:js

# Lint Scss files
npm run lint:scss

# Lint JS & Scss files
npm run lint

# Run JS unit tests
npm run test:js

# Run Scss unit tests
npm run test:scss

# Run JS & Scss unit tests
npm test

# Generate JS docs using JSDoc
npm run docs:js

# Generate Sass docs using SassDoc
npm run docs:sass

# Generate JSDoc and SassDoc pages
npm run docs

# Generate distribution file (Scss)
npm run sass

# Generate distribution files (JS)
npm run js

# Run all of the above
npm run compile