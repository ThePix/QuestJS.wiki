Quest 6 is designed for parser-based games, and therefore the handling of commands is a fundamental part of the game. Even if you turn text input off, in the background the side pane or hyperlinks are still sending commands through the same system.

### The Parser

When the user types a command, the text is passed to the parser to deal with. This can be found in lib/_parser.js. The parser will attempt to match the text to one of the commands in the list `commands`, which is set up in lib\_commands.js, but authors can also add their own custom commands.

The parser will collect all the commands that match the text (using [regular expressions](https://github.com/ThePix/QuestJS/wiki/Regular-Expressions)), and for each one will try to match items in the game world. It will then decide which command and which items give the best match (you can use the [PARSER command](https://github.com/ThePix/QuestJS/wiki/The-Parser#debugging) in development mode to see the scoring). For commands it will tend to prefer those earlier in the list, but for items if it cannot decide it will ask the player to clarify.

Once it has a preferred command and item (or items, as many commands will accept multiple items, or no item), it will run the "script" function attribute of that command, passing the list of items.

There is more about the parser [here](The-Parser).

### The "script" function

The script function is where the command's response is, and we can use it to do literally anything in the game world.

Most scripts will start by checking if the items the user typed are applicable. If the user typed GET HAT, and the player already has the hat, then the command is not applicable. The script function should give a message saying why and return a special value `world.FAILED` to let Quest know the command ended in failure. The command might also check for game state; if the player types SMASH WINDOW, and the window is already broken, again a message should be given and `world.FAILED` returned.

Once everything has been checked, the script function can make any changes to the game world (move the hat to the player, set the "broken" flag on the window). It should also tell the user what has happened, as far as the player can see.

Finally, the script function should return `world.SUCCESS`. This will let Quest know that time has passed in the game world and that the game world has potentially changed. Quest will run any applicable game scripts, then update the world, and finally will update the user interace (specifically the side pane).


### Read More

[This page](https://github.com/ThePix/QuestJS/wiki/Tutorial-8:-Commands) takes you through how to create a simple command (if you did the tutorial, you have already seen it). For more complex commands, see [here](Creating-Commands).

There is a note on what value a command should return [here](Command-results), and notes about meta-commands [here](https://github.com/ThePix/QuestJS/wiki/Meta-Commands) (meta-commands are commands about the game system, rather than the game world).

Your command's response text (and indeed all text) should ideally be able to handle different pronouns - that is, if the player tries to pick up a man, a table or some sand, the response should not be "you cannot pick it up" every time. To learn about neutral language, see [here](https://github.com/ThePix/QuestJS/wiki/Using-Neutral-Language).

