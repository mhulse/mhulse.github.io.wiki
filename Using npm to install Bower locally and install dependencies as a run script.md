Use [npm](https://www.npmjs.org/) to install [Bower](http://bower.io/) locally; then use bower (as an npm `script`) to install dependencies (like [normalize.css](http://necolas.github.io/normalize.css/)):

Tested using:

```bash
$ npm -v
2.1.2
```

You can test this workflow by `cd`ing to your desktop, `mkdir foo && cd foo`.

Next, create an npm [`package.json`](https://www.npmjs.org/doc/files/package.json.html) file:

```bash
$ npm init
```

… and follow the on-screen instructions.

Here’s an example `package.json` file with the bare minimum keys needed to make this work (technically, `name` and `version` are required):

```json
{
  "name": "npm",
  "version": "0.0.0",
  "devDependencies": {},
  "scripts": {}
}
```

Rather than install Bower globally using `npm install bower -g`, we’re going to install it locally and then run everything as an npm script.

Install Bower and omit the `-g` flag:

```bash
# Install locally by not using -g (global) flag:
$ npm install bower --save-dev
```

Follow the on-screen instructions. The `--save-dev` flag will save the package information to your `package.json` `devDependencies` key.

Once installed, you can modify/simplify your `package.json` to look like so:

```json
{
  "name": "npm",
  "version": "0.0.0",
  "devDependencies": {
    "bower": "~1"
  },
  "scripts": {
    "bower": "bower"
  }
}
```

Note that I added `bower` as a script. This means that we can use npm to run Bower as an npm script.

Next, we need to setup a [`bower.json`](http://bower.io/docs/creating-packages/#bowerjson) which will house our Bower dependencies:

```bash
# Run bower as an npm script:
npm run bower init
```

Follow the on-screen instructions.

When all is said and done, this is what your `bower.json` file should look like:

```bash
{
  "name": "bower",
  "devDependencies": {}
}
```

Next, install a dependency:

```bash
npm run bower install normalize-css#~3 -- --save-dev
```

Using Bower‘s `--save-dev` flag, this will save the package information to your `bower.json` `devDependencies` key:

```bash
{
  "name": "bower",
  "devDependencies": {
    "normalize-css": "~3.0.2"
  }
}
```

Note that when running scripts via npm, if you need to pass flags to said scripts, you need to seperate those flags using `--`, for example:

```bash
# The Bower version:
$ npm run bower -- -v

> npm@0.0.0 bower /Volumes/storage/Users/mhulse/Desktop/foo
> bower -v

1.3.12
```

That’s it!

Update local npm dependencies:

```bash
# This updates Bower:
$ npm update
```

Install local Bower dependencies (via npm):

```bash
# Use this if using bower.json for first time:
$ npm run bower install
```

### Belated TL;DR:

If you were to take the complete json files listed above, put them in `foo/`, then you could run:

```bash
$ cd foo
$ npm install
$ npm run bower install
```
Done!