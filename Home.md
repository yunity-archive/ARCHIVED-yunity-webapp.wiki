Welcome to the yunity-webapp wiki!

Here are some useful links:
* Understanding Scopes in AngularJS: https://github.com/angular/angular.js/wiki/Understanding-Scopes
* Webpack-Tutorial: https://github.com/ShMcK/WebpackAngularDemos/tree/master/Part1

## Webpack live reloading

Hot reloading means when you change anything that webpack understands it can reload the browser for you. This should all JustWork™ now (including through the pm2/proxy stuff) but just to explain the pieces involved.

For a static build webpack build it will output a bundled js file and all you need is a static file server to serve the files.

webpack-dev-server serves up the static files as nomral but it serves the special bundle js path differently (so it can serve changes effeciently), it will not read the file from disk.

When doing live reloading it also adds code to the bundle that connects back to itself using socket.io (check network tab for http requests to /socket.io). When a change is detected it notifies the browser via socket.io which then reloads.

It will only work for things `require()`'d or `import`'d into the project.