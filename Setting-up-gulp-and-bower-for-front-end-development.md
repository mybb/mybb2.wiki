Front end development (`CSS` and `JavaScript`) is done using `bower` as a dependency manager, and with `gulp` to manage compilation, minifying and more.

# First Steps

The first step is to install `node.js` only our machine. This varies by operating system, check here for instructions: http://nodejs.org/download

# Setting up Bower

Once `node.js` is installed, you need to install `bower`:

```
npm install -g bower
```

# Setting up Gulp

Once `node.js` is installed, you need to install `gulp`:

```
npm install -g gulp
```

# Installing dependencies

Navigate to the MyBB 2.0 public directory:

```
cd <PATH TO WHERE YOU CHECKED OUT THE REPOSITORY>/public
npm install
```

This will install several `node.js` modules that are required.

# Install 3rd party libraries

Third party libraries (such as `jQuery`, `normalise.css`, etc.) are managed by bower. This handles the installing and updating of these libraries via the command line.

## Installing pre-specified libraries

Several libraries are already specified for inclusion. You can see these by editing the `./public/bower.json` file, which looks like this (at the time of writing):

```
{
  "name": "mybb",
  "version": "2.0.0",
  "homepage": "http://mybb.com",
  "authors": [
    "MyBB Group"
  ],
  "description": "MyBB is the free and open source, intuitive, extensible, and incredibly powerful forum software you've been looking for.",
  "main": "index.php",
  "moduleType": [
    "globals"
  ],
  "keywords": [
    "MyBB",
    "Forum"
  ],
  "license": "BSD-3",
  "private": true,
  "ignore": [
    "**/.*",
    "node_modules",
    "bower_components",
    "test",
    "tests"
  ],
  "dependencies": {
    "fontawesome": "~4.3.0",
    "normalize.css": "~3.0.2",
    "jquery": "2",
    "jquery-dropdown": "*"
  },
  "resolutions": {
    "jquery": "2"
  }
}
```

Note the dependencies section. This defines the dependencies we are using.

These can then be installed via the command line as follows:

```
bower install
```

## Adding dependencies

You can add dependencies by editing the bower.son file, but it's preferred if you use the command line, as follows:

```
bower install --save <PACKAGE NAME>
```

For example, if I wanted to install the [`inuit-headings-trumps`](https://github.com/inuitcss/trumps.headings) package, I'd run the following:

```
bower install --save inuit-headings-trumps
```

This will both install the package and save it to the dependencies list.

# Compiling and minifying source

Once you've written some JavaScript or SASS, it'll need combined and minified for production. This can be done using `gulp.js`. From the `./public/` directory, you can do a full compile as follows:

```
gulp
```

You can also clean previously compiled files:

```
gulp clean
```

Or you can watch files for changes and compile automatically:

```
gulp watch
```

Or, you can just compile SASS:

```
gulp styles
```

Or, just optimise images:

```
gulp images
```

Or, just copy fonts:

```
gulp fonts
```

Or, just do vendor JavaScript:

```
gulp vendor_scripts
```

Or, just do first party scripts:

```
gulp scripts
```

Every task defined in the `./public/gulpfile.js` can be ran by name from the command line, and should be fairly self-descriptive. The gulp file shouldn't need to be changed unless you know what you're doing and are really sure it needs editing.