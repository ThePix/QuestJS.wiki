This could also be called namespaces; it is kind of the same thing in JavaScript.

Note that only `w` will be saved (and so `game` indirectly); nothing else gets saved.

# w

The world is held in a dictionary called `w`. This means you can access any item by prefixing its name with "w." and can access an item by a variable with square brackets.

```
// You can access the object called "hatstand" two ways:
name = "hatstand";
w.hatstand;
w[name];
```

The advantage of using a dictionary is there is no chance of a name collision. The `w` stands for "world", and is deliberately short.

# game

Some transitory game values are stored in a dictionary called `game` for convenience. It should be reset whenever the player changes rooms with `game.update()`, and when the lighting changes and possibly other times too. If the player object changes... hmm, that will be a problem. Don't do that!
```
game.player
game.room
game.dark
```
The `game` object is in `w` so string, integer and Boolean attributes will get saved.

# commands

An array of all the commands in the game. Do not expect this to get saved.

# cmdRules

Built-in rules for commands.

# parser

Functions for the parser.

# io

Hidden functions and variables for I/O.

# tp

The text processor.

# world

For the world model.

# test

For unit testing