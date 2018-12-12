The system is made up of numerous files...


# User Interface

This is where I started, and is pretty much done. There are no status attributes, but that is trivial to add. The panes are on the left, but can be flipped to the right or removed. It originally used AngularJS, but I ran into problems, and was using it for so little, it was easier to remove it. It does use JQuery.

The panes can be switch or removed, the inventories modified, the compass turned off and the command line turned off in the settings file (see below). You can scroll back though your previous commands. Shift-arrow will move you in the compass direction.

Should be entirely language neutral.

### `page.html`

This is the actual web page. It loads in the other files, and besides that is pretty basic. The language file that is loaded is set in another file (settings.js).

### `style.css`

The CSS styles. These can be edited by uses to change the look-and-feel.

### `io.js`

The JavaScript relating to input and output.


# World Model

The world model is a set of objects that define some default behaviour in world.js. The world itself is an array of objects of those classes. Objects can override functions in the class to give unique behavior.

Currently objects are referenced by their name attributes, which are strings. It may be this wants to be changed to be more Quest-like so the ojects are named. They have a unique "htmlName", which is generated. And an "alias", which is not actually used!

### `data.js`

The creator's world is here, an array of items and rooms.

### `world.js`

Various classes that can be used in "data.js" to give default properties to items and rooms.



# Parser

Having had a quick read around, I can find no better way to parse player input than searching through an array of commands and testing regexs. JavaScript supports regexs exactly as Quest does (as far as I can tell), so these can be copied straight across. Translating patterns is not straight forward. For example, "get #object#;take #object#" needs to become /^(get|take) (?<object>.*)$/. Tricking if you have multiple objects.

### `parser.js`

Unlike Quest 5, the parser in context sensitive, and will try to guess what you mean based on the objects present. The parser will get all the commands with a matching Regex, then try and match objects, and score each from that, and will go with the highest scoring. You can add a score to a command to make it higher (or lower) priority.

This is pretty much done. It is (I think) language neutral, using constants defined in "settings.js", but I may change how this is done to something like dynamic templates at some point.

### `commands.js`

An array of commands.

# Editor

No progress as yet. It may not be done in JavaScript (how do I save from JS?).

# General functions

### `util.js`

Various functions that can be used by any component. Will probably be broken into other files as it gets bigger.

# Settings

The user can make changes here to modify how the game looks ad plays. Currently allows the panes to be on the right, left or off; the inventories to be set up, the compass rose to be turned off and labels given. Also a setup function where the title and introduction can be defined, as well as other stuff.

### `settings.js`

Creators can customise the nature of their game by changing this.

### `lang-en.js`

This contains all the language-specific text (in theory). Creators would point Quest to it in "settings.js", but should not need to change it otherwise.


