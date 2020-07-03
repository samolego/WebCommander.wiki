# Local commands

Local commands are tied to specific terminal.


```js
var myConsole = new WebCommander("myConsoleDiv");

// Configuring our own function, accessible only by myConsole
// self represents this
myConsole.testFunction = (self, args) => {
  console.log(args);
  self.writeLine("My awesome function. Args passed: " + args.join(" "), "yellow");
}

// And linking the function to a console command
// Make sure to include this and not end function name with ()
myConsole.AVAILABLE_COMMANDS_MAP.set("my_local_cmd", "this.testFunction");
```


# Global commands

Global commands can be accessed from any `WebCommander` object.

```js
// Global function (available from all consoles)
async function globalFunction(self) {
  self.writeLine("This function will be same in all consoles", "orange");
}

// Commands shoud be lowercase
// Make sure to not append () at the end of function name
myConsole.AVAILABLE_COMMANDS_MAP.set("my_global_cmd", "globalFunction");
```


# Superuser mode
To check whether user is in superuser mode, use `self.sudoMode` (boolean)
```js
async function isUsingSudo(self) {
  var text, color;
  if(self.sudoMode) {
    text = "Yep, you have superuser access.";
    color = "green";
  }
  else {
    text = "You don't have superuser access";
    color = "red";
  }
  
  self.writeLine(text, color);
}
```


# I don't get it!
Well ... Let me give you an example

First we create two consoles (aka WebCommanders)
```js
var c1 = new WebCommander("c1");
var c2 = new WebCommander("c2");
```

We want to create a new function for all consoles.
Instead of declaring it for every `WebCommander` object, we create a global function.
```js
async function global() {
  self.writeLine("I can be accessed from any WebCommander object", "orange");
}

c1.AVAILABLE_COMMANDS_MAP.set("global_1", "global"); // Works like a charm
c2.AVAILABLE_COMMANDS_MAP.set("global_2", "global"); // Work like a charm

// This would fail however
c1.AVAILABLE_COMMANDS_MAP.set("global_1", "this.global"); // undefined
c2.AVAILABLE_COMMANDS_MAP.set("global_2", "this.global"); // undefined
```

But if we want `c1` to be a special terminal (with more commands), we use local functions.
```js
c1.secretFunction = (self, args) => {
  self.writeLine("Shh, that's a secret. Args passed: " + args.join(" "), "orange");
}

c1.AVAILABLE_COMMANDS_MAP.set("my_local_cmd", "this.secretFunction"); // Works like a charm
c2.AVAILABLE_COMMANDS_MAP.set("my_local_cmd", "this.secretFunction"); // secretFunction is not defined
```