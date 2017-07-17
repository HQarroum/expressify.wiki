Thank you for your interest for `Expressify`, this section contains information on how the build system works and on how to run unit tests in the case you'd want to contribute to this project.

## Build instructions

Expressify uses [Grunt](https://github.com/gruntjs/grunt) as its build system and supports [Bower](https://www.bower.io) and [NPM](https://www.npmjs.com/) as dependency management systems.

Since `Grunt` relies on Node.js to execute build tasks, so you will need to ensure they are available on your build machine. To install Grunt and its associated plugins you will need to run the following command :

```bash
## Install Grunt
npm install -g grunt-cli
# This will install Grunt tasks and fetch the
# required NPM modules .
npm install
```

To run a build using the default task, simply run in your terminal :

```bash
grunt
```

### Documentation

The documentation for this project is available under the `documentation/` directory, and the it is built automatically when building the project using `Grunt`.

When making changes to this repository, you might find it handy to view your changes in the [browser](https://hqarroum.github.io/expressify/browser.html) application which is part of the documentation. As such, a rule exists in the `Gruntfile.js` to open the documentation in your default browser at the end of the build :

```bash
# Using NPM
npm start
# Using Grunt
grunt documentation
```

## Tests

Unit tests are available in the tests/ directory. You can trigger them by running one of the following commands :

```bash
# Using grunt
grunt test

# Using NPM
npm test
```