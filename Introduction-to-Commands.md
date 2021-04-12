Quest 6 is designed for parser-based games, and therefore the handling of commands is a fundamental part of the game.

When the player types a command, the text is passed to the parser to deal with. This can be found in lib\_parser.js. The parser will attempt to match the text to one of the commands in the list `commands`, using the first that gives a match, and then will attempt to match objects. If successful, it will then call the "script" function attribute of the command.

[This page](https://github.com/ThePix/QuestJS/wiki/Tutorial-8:-Commands) takes you through how to create a simple command (if you did the tutorial, you have already seen it). For more complex commands, see [here](Creating-Commands).

There is a note on what value a command should return [here](Command-results), and notes about meta-Commands [here](https://github.com/ThePix/QuestJS/wiki/Meta-Commands) (meta-commands are commands about the game system, rather than the game world).

Your command's response text (and indeed all text) should ideally be able to handle different pronouns - that is, if the player tries to pick up a man, a table or some sand, the response should not be "you cannot pick it up" every time. To learn about neutral language, see [here](https://github.com/ThePix/QuestJS/wiki/Using-Neutral-Language).

There is more about the parser [here](The-Parser).
