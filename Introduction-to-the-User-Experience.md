This section is all about what the user sees and hears, beyond just the raw text. It is about adding colours and fonts, menus and maps.

Quest offers a number of options for the player to interact with the game:

* Command bar
* Game panes on the right
* Hyperlinks

Before releasing your game, you should consider if all these are applicable to the game.

### Command bar

The command bar is the traditional input method for interactive fiction. It offers the most flexibility to the player, creating a great sense (or illusion at least) of freedom. At the same time, this puts extra demands on the creator, as she has to anticipate all reasonable commands. If an object is mentioned in a room description, many players will expect to be able to look at it. You will also need to think of all possible synonyms for objects and verbs.

However, if you decide to turn off the command bar, you need to address the limitations of hyperlinks and the game panes. By default, they can only handle moving the player to another room and simple VERB OBJECT commands. How will the player do stings like SAVE, PUT BALL IN SACK and ATTACK ORC WITH FIREBALL?

### Game panes

Quest supports a series of panes in a vertical panel to the right or left of the main text. They give a very different feel to a game. Firstly nothing is hidden. The compass also gives a quick indication of what exits are available, the inventory lists tell the player exactly what objects can be used at any moment.

Secondly - if there is no text input - the player is restricted to just a handful of possible actions at any moment. On the plus side, this makes game creation easier.

### Hyperlinks

Hyperlinks are the bread-and-butter of hypertext books, and Quest allows you to build games that are entirely navigated by such link, but still has a sophisticated world model (i.e., objects and rooms existing in a meaningful relationship to each other).

Links are not created automatically in Quest 6, but you can easily use text processor commands to add your own. Text processor commands are indicated by curly braces, with the sections separated by colons.

> If you would like help, click {command:HELP:here}.
>
> Perhaps you could {command:PUT BALL IN SACK:put the ball in the sack}

The text processor command in this case is called “command”, so that is the first section. The next part I put it in capitals, but it does not have to be; this is the actual command, what the player would type into the command bar. This can be as complicated as you like - just as long as Quest can understand it. The last bit is the text the player sees.


### Further consideration

It can be easier to create puzzles for a game using the command bar, as it is far less obvious to the player what to do at a certain point (in contrast to randomly linking links until something works). This can also lead to the “guess the verb” problem, where the player is trying to work out what obscure phrase the game is expecting next.

If you choose to have the command bar in addition to either hyperlinks or the game panes, be aware that some players may assume they can complete the game using exclusively one or the other.

### Further reading

* [Printing Text Functions](Printing-Text) Quest 6 has several functions just for printing text to the screen. By using the right one for the right situation you can let the player know what the text is. For example, text about the game system, say for the HELP command, should use the `metamsg` function.
* [Special Text Effects](Special-Text-Effects) There are some built-in functions for special printing effects, such as a type-writer effect. You can add custom effects too.
* [Menus and pauses](Menus-and-pauses) Want to pause the text for a few second or wait for the player to press a button? Or perhaps you want to ask the player a question. Also how to clear the screen.

* [The UI](The-UI) An introduction to styling the user interface (UI).
* [Settings](Settings) Numerous game settings can be defined in the settings.js file, most of them relate to the user interface.
* [Styling with CSS](Styling) Colours, fonts, etc. are defined in styles.css, which uses CSS.
* [Character Creation](Character-Creation) A customisable dialog panel that is displayed at the start of the game, where you could ask the player to create an individual character.
* [Images](https://github.com/ThePix/QuestJS/wiki/Images) Images can be inserted into the text, or in their own pane.
* [Sounds](https://github.com/ThePix/QuestJS/wiki/Adding-Sounds) You can add one-off and ambient sounds very easily.
* [Adding a map](https://github.com/ThePix/QuestJS/wiki/Adding-A-Map) Quest 6 has two map systems, this page introduces them.
* [Node-based maps](https://github.com/ThePix/QuestJS/wiki/Node-based-Maps) A set of shapes, liked by lines showing exactly where the player can go.
* [Image-based maps](https://github.com/ThePix/QuestJS/wiki/Image-based-Maps) A single image map, with the player's current position indicated.
* [Adding a playing board](Showing-a-board) A game board... well, it might be useful.