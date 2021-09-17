# Introduction

During development simply run the src version by running a server with against the home `index.html` file. This will pull in source code from the `src` folder using the following call:

```
<script type="module" charset="utf-8">

    import * as ARTE from '../src/js/ARTE.JS'
```

# Building public bundles

## Prequisites

You'll need the latest versions of node and npm installed, as well as webpack, the webpack copy plugin and Babel.

```
$ npm install --save-dev webpack
$ npm install --save-dev webpack-cli
$ npm install copy-webpack-plugin --save-dev
$ npm install @babel/core @babel/preset-env babel-loader
```

You can of course use other build tools.

# Run build script

Referring to `package.json`, run one of the NPM scripts to create your target version in the public folder:

```
  "scripts": {
    "build-test": "webpack --env=mode=development --env=target=ES6 --config webpack.config.js",
    "build-es6": "webpack --env mode=production --env target=ES6 --config webpack.config.js",
    "build-es5": "webpack --env mode=production --env target=ES5 --config webpack.config.js",
    "build-all": "webpack --env mode=production --env target=ES6 --config webpack.config.js && webpack --env mode=production --env target=ES5 --config webpack.config.js"

  },
```

`build-test` creates a non-minified ES6 bundle in the `public/js` folder.

`build-es6` and `build-es5` create a minified ES6 bundle `ARTE-bundle-ES6.js` and a transpiled ES5 version `ARTE-bundle-ES5.js` respectively.

`build-all' creates both ES6 and ES5 versions.

e.g. run the command to create a minimised single ES5 compatible bundle:

```
$ npm run build-es5
```

As well as creating the target bundle, these commands also copy required static files to the public folder.

Now you can serve the `public/index.html` which has the following script declarations in place of those of the development `index.html` file:

```
<script src="./js/ARTE-bundle-ES5.js?v=2021-08-22a" charset="utf-8"></script>

<script type="text/javascript"> 
```

Note the use of the cache busting parameter.
