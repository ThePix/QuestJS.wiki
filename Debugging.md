# The Console

Press F12 (or Crtl-Shft-I or Crtl-Shft-J) whilst in your browser to open the console. There will be various tabs; select "Console". Any errors in your JavaScript code will appear here - as well as any messages you send there.

### Error messages

For error messages, the top one is probably the only one you need to look at; those lower down are probably due to knock-on effects of the first one. Thatsaid, if the top one mentions "jquery", ignore it and look a the one below.

The error message should say the line number and file, and is nearly always right about where the error is, even if the cause is not so obvious.

### Custom messages

You can also put code in your files that will print messages to the console. This can be very helpful when trying to work out the logic flow through your game, and checking if it is actually using the code you think it is.

```
console.log("This is my string")
console.log(this)
```

If you send an object or array, the entire object or array will be there and you can check every value if you expand it (not that the values may update in the console when they change in game). It will also report the line number.

# Debugging commands

In your settings file, set DEBUG to `true`, and some extra commands will be available (set it to `false` before you release the game).

# Walk-through

Type `WT <name>` to run a walk-though.

```
const walkthroughs = {
  one:[
    "n", "w", "n",
  ]
}
```

# Inspect

Type `INSPECT <objectname>` to see all the details about the given object (in the console window). Use INSPECT2 with the object name (useful for rooms!), or CMD for commands.

# Test

Type `TEST` to run until tests (or press the `0` on the number pad with Num Lock off). Unit testing is discussed elsewhere.

# Parser debugging

The PARSER command toggles debugging information for the parser. When turned on, you will see what commands the parser found as potential matches and what objects, and how it scores them when decided which to use.