

* `^debugger:\/\/\/`, for those annoying debugger ”VMxyz” scripts!
* `^https:\/\/`, basically block any CDN-hosted libraries (greedy, but I’d prefer to be implicit)
* `plugins`, I like to put all locally hosted and manually installed libraries/plugins in this directory (when not using a package manager to manage dependencies)
* `\.min\.js$`, for all minified sources
* `node_modules` and `bower_components`, for package manager dependencies
* `~`, home, for dependencies in a Webpack bundle
* `bundle.js`, it’s a bundle itself (we use sourcemaps, don’t we?)
* \(webpack\)-hot-middleware — “Hot Module Replacement”, (HMR) is a feature to inject updated modules into the active runtime.