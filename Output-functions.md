# Printing Text

There are various output functions, reflecting the different types of messages to display. If you prefer to have a single, uniform style, you can modify styles.css.

Several of these take a parameter, a dictionary  called "params". All these will pass the input string (or strings) through the text processor, together with params, to give a modified string. For more on how you can use that, see [here](https://github.com/ThePix/QuestJS/wiki/The-Text-Processor).


### function msg(s, params, cssClass)

Print out the given text. The params and cssClass are optional. The params will be passed to the text processor.


### function msgDiv(arr, params, cssClass)

Print out the given text, which should be an array of strings, inside an HTML `div`. The params will be passed to the text processor. You can use the cssClass to format a group of paragraphs. Perhaps the player has picked up a piece of paper; you could put the text in a fancy font, with a border around it.


### function msgList(arr, ordered, params)

Print out the given text, which should be an array of strings, as an HTML list, either ordered (i.e., each entry is numbered) or unordered (with bullet points).


### function msgTable(arr, headings, params)

Print out the given text, which should be an array of arrays of strings, as an HTML list. The second parameter is optionasl, if supplied it should be an array of strings to use as headings.


### function heading(level, s, params) 

Print out the given text as a heading. Note that the text must have a number before it, indicating the types of heading, from 1 (highest) to 6 (lowest). This uses the standard H1 to H6 HTML headings. During testing, this is neither printed or saved.


### function failedmsg(s, params)

Print out the given text, using the class "failed", allowing you to diffentiate between a successful command and a failed command (one the parser understood but did not work because of the player's situation).

The params is optional and will be passed to the text processor.


### function metamsg(s, params)

Print out the given text. This should be used for messages to the player about the game, rather than about the game world, for example in response to HELP. The params will be passed to the text processor.


### function errormsg(s)

Print out the given text. This should be used for error messages that indicate bug. If your game is free of bugs, the player will never see this.

Does not use the text processor.


### function parsermsg(s)

Print out the given text. This should be used for messages that indicate the parser has failed to understand what the player is typing.

Does not use the text processor.


### function debugmsg(s) 

Print out the given text. This should be used for debugging messages when trying to work out why something is not working as it should, and will not be printed if DEBUG is `false`.

Does not use the text processor.

Arguably, you are better off using the built-in `console.log` command, which prints in the console (press F12 to see), as it will show objects and arrays nicely, and the line number.




# other functions

### function printOrRun(char, item, attname, isMultiple)

In general, prints or runs the given attribute, attname, of item. More specifically:

If item[attname] is:

* a string, then it is printed (using `msg`) and `true` returned; if "isMultiple" is true, the object name is prefixed to the message.
* a function, then it is called, with parameters `isMultiple, char`, and the result of the function returned.
* an array, then each element of the array will be printed or called; returns `true` if every element returns `true`, or `false` otherwise.

Otherwise if attname is:

* an array, then each element of the array will be printed or called; returns `true` if every element returns `true`, or `false` otherwise.
* a function, then it is called, with parameters `item, isMultiple, char`, and the result of the function returned.
* a string (that is not an attribute of item), then it is printed as is, and true returned.

This is used by a lot of commands. For example, the EXAMINE command, an author can set the "examine" attribute to be a string, function or array, and this will sort out what to do with it. The return value therefore reflects what a command needs when deciding if it is successful.


### function clearScreen()

Clears the screen


### function showMenu(title, options, fn)

Use like this:

```
showMenu('What is your favourite color?', ['Blue', 'Red', 'Yellow', 'Pink'], function(result) {
   msg("You picked " + result + ".");
});
```

### function showDropDown(title, options, fn)

Functionally identical to showMenu, but instead of a list of hyperlinks, you get a dropdown list.


### function cmdLink(command, str)

Returns an HTML string, a hyperlink that has the `str` as text and will run the command when clicked.