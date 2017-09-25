## npm, Bower
This package can be installed using npm or Bower by using either of the commands below. You'll then be able to use the assets from the provided directory.

```
# Via bower:
$ bower install --save bootstrap.native

# Via NPM:
$ npm install --save bootstrap.native
You can also create custom builds, check the README for more info.
```

## RequireJS, CommonJS
The Native JavaScript for Bootstrap library can be loaded easily via **RequireJS** or **CommonJS**, so if you are using a module loader, you can also use this library via `require()` as well. Here's how to do it:

```js
// reference the library as dependency
var bsn = require("bootstrap.native");

// Create a button instance:
var btn = new bsn.Button(element,option);
```

## Custom Builds

You can make a custom build of `bootstrap.native`, including only the modules you need, by using the `build.js` and `build-v4.js` scripts.

**Usage**:

```
$ node build.js --help
node build.js [--minify] [--ignore=<modules>...|--only=<modules>...]

Options:
  --minify, -m  Minify output                         [boolean] [default: false]
  --ignore, -i  Omit the given module(s) from the bundle                 [array]
  --only        Only include the given module(s) in the bundle           [array]
  --help        Show help                                              [boolean]

Running without --ignore or --only will compile all the modules.
Writes to stdout
```

A quick usage case could be:
```js
// include only Alert and Modal
node build.js --minify --only alert modal
```

*nix users can run `./build.js` as well as node `build.js`.


## Load from CDN
To load the library from CDN, drop one of these lines below before your ending </body> tag. Latest releases come here on jsdelivr and here on cdnjs. Other CDN links are also available.

**jsdelivr repository**

```markup
<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/bootstrap.native@2.0.15/dist/bootstrap-native-min.js"></script>
```

**cdnjs repository**

```markup
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/bootstrap.native/2.0.15/bootstrap-native.min.js"></script>
```

As most of the scripts manipulate the DOM when ready, there is no need to include a `document.ready` like statement or link the script(s) in the `<head>`. We don't do that with native JavaScript unless required by a special occasion.

## Working locally

If you have to host the library in your project folders, [download the package](https://github.com/thednp/bootstrap.native/archive/master.zip) at Github, unpack it, copy the minified/un-minified file from `dist/` folder into your application's assets folder, then simply drop this line (according to your application assets folders) before your ending `</body>` tag.

```markup
<script type="text/javascript" src="../assets/js/bootstrap-native.min.js"></script>
```

The `/lib` folder contains the source for JavaScript components and cannot be used right away, they depend on the utility functions from the `utils.js` file. You need to create a custom build, so check npm/bower section above.