# Usage:
[Check the latest release version](https://github.com/samolego/WebCommander/releases/latest)

### Include the JavaScript file:

Change the `RELEASE_VERSION_HERE` with latest tag version.
e.g. `1.0.0`
```html
<html>
  <head>
    <script src="https://github.com/samolego/WebCommander/releases/download/RELEASE_VERSION_HERE/webcommander.js"></script>
  </head>
</html>
```

You can also download the release and include it from local source

### Create a container:
Add a DIV element where you want the console.
```html
<div id="console"></div>
```

### Create the console:
Use this JS code to create a new console within the previously created DIV element.
```js
var myConsole = new WebCommander('console');
```