# Initialisation


The initialisation process is kicked off by the jQuery "document ready" event. This will happen once the files are all loaded, and so after a lot of stuff has already happened.

### Loaded in head

These files are loaded in the HTML HEAD, in this order.

- lib/util.js
- lib/saveload.js
- game/settings.js
- lib/test-lib.js<sup>1</sup>
- game/tests.js<sup>1</sup>
- lang/lang-en.js<sup>2</sup>
- game/exits.js<sup>3</sup>
- lib/text.js
- lib/io.js
- lib/command.js
- lib/defaults.js
- lib/templates.js
- lib/world.js
- lib/npc.js
- lib/parser.js
- lib/commands.js
- game/code.js<sup>4</sup>
- game/data.js<sup>4</sup>

1 - Only if DEBUG is set to true

2 - Language depends on LANG_FILENAME

3 - Only if CUSTOM_EXITS is set to true

4 - By default, determined by FILES; the author can add further files as required to this

### UI created

Inside the HTML BODY, the web page is created. This involves calling `io.createPanes()` in lib/io.js


### Document ready

Once the files are loaded (and their code has run), the function in lib/io.js will run.

world.init()
  finds the player
  sets up the background object
  runs world.initItem on every item
  sets world.isCreated true
  initialise commands
  set the title
game.update()
world.setBackground()
intro()
setup()
world.enterRoom() (if not in wait)
endTurnUI(true)

At this point it styops and awaits player input.


# Data Structures

This could also be called namespaces; it is kind of the same thing in JavaScript.

Note that only `w` will be saved (and so `game` indirectly); nothing else gets saved.

### w

The world is held in a dictionary called `w`. This means you can access any item by prefixing its name with "w." and can access an item by a variable with square brackets.

```
// You can access the object called "hatstand" two ways:
name = "hatstand";
w.hatstand;
w[name];
```

The advantage of using a dictionary is there is no chance of a name collision. The `w` stands for "world", and is deliberately short.

### game

Some transitory game values are stored in a dictionary called `game` for convenience. It should be reset whenever the player changes rooms with `game.update()`, and when the lighting changes and possibly other times too. If the player object changes... hmm, that will be a problem. Don't do that!
```
game.player
game.room
game.dark
```
The `game` object is in `w` so string, integer and Boolean attributes will get saved.

### commands

An array of all the commands in the game. Do not expect this to get saved.

### cmdRules

Built-in rules for commands.

### parser

Functions for the parser.

### io

Hidden functions and variables for I/O.

### tp

The text processor.

### world

For the world model.

### lang

Language specific settings.

### test

For unit testing