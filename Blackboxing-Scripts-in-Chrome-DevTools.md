There are two ways you can add scripts to the blackbox blacklist:

1. **Using the Settings panel:** Right-clicking on any script in the Sources panel
Settings panel
1. **Use the Settings panel to configure blackboxed scripts:** Open the DevTools Settings and click on the “Blackboxing” tab.

![](https://user-images.githubusercontent.com/218624/31406945-053a1dc2-adb8-11e7-9f3f-a5e7a143007a.png)

* `^https:\/\/`, basically block any CDN-hosted libraries (greedy, but I’d prefer to be implicit)
* `plugins`, I like to put all locally hosted and manually installed libraries/plugins in this directory (when not using a package manager to manage dependencies)
* `\.min\.js$`, for all minified sources
* `node_modules` and `bower_components`, for package manager dependencies
* `~`, home, for dependencies in a Webpack bundle
* `bundle.js`, it’s a bundle itself (we use sourcemaps, don’t we?)
* \(webpack\)-hot-middleware — “Hot Module Replacement”, (HMR) is a feature to inject updated modules into the active runtime.