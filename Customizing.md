# I wanna do it my way
No worries, we've got you covered.

#### Change username and hostname
```js
myConsole.username = "newUsername";
myConsole.hostname= "newHostname";

// Refreshing typer
myConsole.consoleTyper.innerText = myConsole.getUsername(myConsole);
```

#### Deleting all available commands
```js
myConsole.AVAILABLE_COMMANDS_MAP.clear();
```

#### Overriding default command
```js
myConsole.AVAILABLE_COMMANDS_MAP.set("help", "this.myHelpCommand");
```

#### Overriding `myConsole` functions (local functions)
```js
myConsole.help = (self, args) => {
      console.log(args);
      self.writeLine("New help command!", "yellow");
}
```

#### Overriding default functions (global functions)
```js
async function clear() {
      console.log(args);
      self.writeLine("New clear command!", "yellow");
}
```