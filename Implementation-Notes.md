# Initialisation


The initialisation process is kicked off by the jQuery "document ready" event. This will happen once the files are all loaded, and so after a lot of stuff has already happened.

### Loaded in head

These files are loaded in the HTML HEAD, in this order, firstly directly in index,html.

- lib/_util.js
- lib/_settings.js
- game/settings.js

Then with `settings.writeScript`

- styles (by default, asses/css/default.css, optionally your theme file, optionally your custom style.css)
- if `settings.test` is set to true
  - lib/test-lib.js
  - game/tests.js
- lang/lang-en.js*
- files specified by settings.libraries, by default
  - lib/_saveload.js
  - lib/_text.js
  - lib/_io.js
  - lib/_command.js
  - lib/_defaults.js
  - lib/_templates.js
  - lib/_world.js
  - lib/_npc.js
  - lib/_parser.js
  - lib/_commands.js
- files specified by settings.customLibraries, by default none
- files specified by settings.files, by default
  - game/code.js<sup>4</sup>
  - game/data.js<sup>4</sup>

 \* Language depends on `settings.lang`

Javacript files are run as they are loaded, so at this point we have already run all the code in those file, which will have generated all the locations and items in the world.

At this point, initialisation begins, kicked off by this line in _io.js, which basically says, run the function when the document is ready.

```
$(document).ready(function() {
```

The first step of initialisation is to create the interface.

### UI created

Inside the HTML BODY, the web page is created. This involves calling `settings.writeScript()`.


### Preparing the game world

`game.initialise()` is called, which in turn calls `world.init()`.

```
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
```

There is some final housekeeping, including updating the UI, then `game.begin()` is called, which calls `settings.setup` and prints out `settings.intro` - both user defined settings - and then runs `world.enterRoom`.

# Data Structures

This could also be called namespaces; it is kind of the same thing in JavaScript.

Note that only `w` will be saved (and so `game` indirectly); nothing else gets saved.

### w

The world is held in a dictionary called `w`. This means you can access any item by prefixing its name with "w." and can access an item by a variable with square brackets.

```
// You can access the object called "hatstand" two ways:
name = "hatstand";
w.hatstand;
name = hatstand
w[name];
```

The advantage of using a dictionary is there is no chance of a name collision. The `w` stands for "world", and is deliberately short.

### game

Some transitory game values are stored in a dictionary called `game` for convenience. It should be reset whenever the player changes rooms with `game.update()`, and when the lighting changes and possibly other times too. If the player object changes... hmm, that will be a problem. Don't do that yet!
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

# Templates not Classes

Quest 5 is object-orientated, and it uses class inheritance to handle the general properties of an object. Thus, an apple is an instance of an edible item, which inherits from takeable items, which inherics from generic items, which inherits from generic objects (actually, it may not, but it could and arguably should). JavaScript is an object-orientated language (albeit a bit quickly) that fully supports inheritances, so why use templates instead?

Firstly, JavaScript does not support [multiple inheritance](https://en.wikipedia.org/wiki/Multiple_inheritance) (in common with many languages, such as C#, Java and Ruby). If you have a flashlight, you will want it to inherit takeable, but also to inherit switchable.

Secondly, the use of templates allows us to send parameters. We can give the flashlight a SWITCHABLE template, and at the same time set it to be turned on. Okay, we could have a class that inherits from switchable, but is turned on, but some templates are rather more complicated. You could add these parameters as additional attributes for your object, but the advantage of sending them to the template as parameters is that it is immediately clear what they relate to. It is less typing too!

# No data files

A lot of IF systems, including Quest 5, have software and data files. The data files contain all the information for a specific game, all the details for each item and location and probably more besides. The software loads it in and runs the game. Why not do that in Quest 6?

The problem arises with scripts. People will inevitably want to do something new, so absolutely need the ability to code or to write their own scripts, and that has to be in the data files. To then run code from a data file, you either need to run JavaScript, using `eval` (or some variant), which has significant security issues, or you need some kind of interpreter in the software, which is the approach Quest 5 takes (and I guess other systems).

It seemed better all around to have the data in JavaScript too. Scripts can be added very easily because it is already code. You have the full power of JavaScript immediately available, with no effort from me. And the data is easier to write too, than say XML (which Quest 5 uses) or JSON.

# No Named Capture Groups

Quest 5 uses named capture groups. JavaScript supports named capture groups. So why does Quest 6 not use them?

Simply because they are not universally implemented across all browser. This table indicates the version and date that various browsers introduced them:

Browser|version|date
---|---|---
Edge|79|15/Jan/20
Firefox|78|30/Jun/20
Chrome|64|24/Jan/18
Safari|11.1|29Mar/18
Opera|51|7/Feb/18
Android browser|81|21/Apr/20
Chrome for Android*|87|17/Nov/20

Data from [here](https://caniuse.com/?search=RegExp%20named%20groups)

The first upload of Quest 6 to Github was 2/Dec/18. Edge and Chrome had named capture groups for eleven months by then, but it would be some time before Firefix would. And who knows how many users had updated their browser?

Even as I write this (08/Dec/20), only 91% of users have browsers that can use this feature, so even now I would be reluctant to use it. In two years time I expect the situation will be different, but I have to go with what it is right now.