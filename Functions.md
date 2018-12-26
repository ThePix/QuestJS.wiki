# String functions

### function sentenceCase(str)

Returns the string with the first letter capitalised


### function prefix(item, isMultiple)

If isMultiple is true, returns the item name to be prefixed to the command response. This is useful for commands that allow multiple objects, as you can just put this atthe start of the string.

```
msg(prefix(item, isMultiple) + "Okay.");
```


### function formatList(itemArray, mappingFunc, lastJoiner) {

Creates a string from an array. If the array element is a string, that is used, if it is an item, its alias is used. Alternative, you can specify a mappingFunc, such as itemNameWithA or itemNameWithThe, in which case that is used to derive a string from the element.

Items are separated by commas, except the last two, which will use lastJoiner (defaults to " and").

```
formatList(listOfOjects, itemNameWithA)
-> "a hat, Mary and some boots"
formatList(list, false, " or");
-> north, east or up
```


# Language specific string functions

### function conjugate(item, verb)

Returns the correct form of the given verb (string) for the given item.


### function pronounVerb(item, verb, capitalise)

Returns a string containing the pronoun for the item with the verb conjugated, capitalised with "capitalise" is true.


### function nounVerb(item, verb, capitalise)

Returns a string containing the alias for the item with the verb conjugated, capitalised with "capitalise" is true.


### function itemNameWithThe(item)

Returns the alias with "the" prepended, unless "properName" is true.


### function itemNameWithA(item)

Returns the alias with "a" or whatever prepended. Set the "indefArticle" attribute of an item to override default behaviour.





# Object functions

### function getPlayer()

Gets the player object. This is the first item found with player set to true. Quest keeps a note of the current player in the global variable "player", and generally it is better andeasier to use that.


### function getCurrentRoom()

Gets the room the player is in.


### function getObject(name)

Gets the object with the given name.


### function getCommand(name)

Gets the command with the given name.




# Random functions

### function randomInt(n)

Returns a random number from 1 to n.


### function randomChance(percentile)

Returns true percentile out of 100 times, false otherwise



# Output functions

There are various output functions, reflecting the different types of messages to display. If you prefer to have a single, uniform style, you can modify styles.css.


### function msg(s, cssClass)

Print out the given text. The cssClass is optional.


### function metamsg(s)

Print out the given text. This should be used for messages to the player about the game, rather than about the game world, for example in response to HELP.


### function errormsg(errno, s)

Print out the given text. This should be used for error messages. Note that the text must have a number before it, indicating the types of error. These could be:

const ERR_QUEST_BUG = 21;   // A bug in Quest I need to sort out
const ERR_GAME_BUG = 22;    // A bug in the game the creator needs to sort out
const ERR_PARSER = 23;      // Player is typing something unintelligible
const ERR_PLAYER = 24;      // Player is typing something not allowed
const ERR_TP = 25;

function debugmsg(dbgno, s) 

Print out the given text. This should be used for debugging messages, and will not be printed in DEBUG is `false`. Note that the text must have a number before it, indicating the types of error. These could be:

const DBG_PARSER = 21;      // Debug message from the parser
const DBG_UTIL = 22;        // Debug message from util

function heading(level, s) 

Print out the given text as a heading. Note that the text must have a number before it, indicating the types of heading, from 1 (highest) to 6 (lowest). This uses the standard H1 to H6 HTML headings.


### function printOrRun(item, attname, isMultiple)

If attname is:

* a string attribute, then it is printed (using `msg`) and `true` returned.
* a function attribute it is called, and the result of the function returned.
* an array attribute, then each element of the array will be printed or called.
* an array, then each element of the array will be printed or called.
* a function it is called, and the result of the function returned.
* not an attribute, then it is printed as is, and true returned.

If isMultiple is true, the object name is prefixed.


### function clearScreen()

Clears the screen


### function showMenu(title, options, fn)

Use like this:

```
showMenu('What is your favourite color?', ['Blue', 'Red', 'Yellow', 'Pink'], function(result) {
   msg("You picked " + result + ".");
});
```
