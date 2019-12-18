# The Console

Press F12 (or Crtl-Shft-I or Crtl-Shft-J) whilst in your browser to open the console. There will be various tabs; select "Console". Any errors in your JavaScript code will appear here - as well as any messages you send there.

### Error messages

For error messages, the top one is probably the only one you need to look at; those lower down will be due to knock-on effects of the first one  - useful for determine where Quest was, but not where the error is. That said, if the top one mentions "jquery", ignore it and look a the one below.

The error message should say the line number and file, and is nearly always right about where the error is, even if the cause is not so obvious. In the top image, the error is in the file lang-en.js, line 252. In the lower image, ignore the JQuery stuff, and look below it. Again, the error is in lang-en.js, this time line 821.

![error1](https://user-images.githubusercontent.com/9852110/71088240-e3911000-2195-11ea-8b11-d26bc95a089a.png)
![error2](https://user-images.githubusercontent.com/9852110/71088241-e3911000-2195-11ea-935d-03b0b3b4f361.png)


### Custom messages

You can also put code in your files that will print messages to the console. This can be very helpful when trying to work out the logic flow through your game, and checking if it is actually using the code you think it is.

```
console.log("This is my string")
console.log(this)
```

If you send an object or array, the entire object or array will be there and you can check every value if you expand it (not that the values may update in the console when they change in game). It will also report the file and line number (useful when you want to remove it and cannot remember where you put it!).

![console1](https://user-images.githubusercontent.com/9852110/71088607-b4c76980-2196-11ea-9ede-a6170f31772f.png)

# Debugging commands

In your settings file, set DEBUG to `true`, and some extra commands will be available. Set it to `false` before you release the game to disable them.

### Walk-through

Type `WT <name>` to run a walk-through.

Walk-throughs are simply arrays of commands, all inside a dictionary called walkthroughs, and are usually best placed in code.js. This example creates a single walk-through called "one".

```
const walkthroughs = {
  one:[
    "n", "w", "n",
  ]
}
```

### Inspect

Type `INSPECT <object>` to see all the details about the given object (in the console window). Use `INSPECT2 <object>` with the object name (useful for rooms!).

### Cmd

Use `CMD <command>` to see details for a specific command.

Type `CMDS` for a full list of commands, together with the regular expression. If useable by NPCs, that will also be noted. Note that sometimes multiple commands are used to handle different word orders (eg PUT ON HAT and PUT HAT ON); by convention, the second form has the same name but with a 2 suffix, the third has a 3 suffix, etc. (but the first has no number). When listed, these will appear as alternative regular expression.

### Test

Type `TEST` to run unit tests (or press the `0` on the number pad with Num Lock off). Unit testing is discussed elsewhere.

### Parser debugging

The PARSER command toggles debugging information for the parser. When turned on, you will see what commands the parser found as potential matches and what objects, and how it scores them when decided which to use.