# String functions

### function sentenceCase(str)

Returns the string with the first letter capitalised


### function prefix(item, isMultiple)

If isMultiple is true, returns the item name to be prefixed to the command response. This is useful for commands that allow multiple objects, as you can just put this atthe start of the string.

```
msg(prefix(item, isMultiple) + "Okay.");
```


### function formatList(itemArray, options)

Creates a string from an array. If the array element is a string, that is used, if it is an item, its byname is used (and passed the `options`). Items are sorted alphabetically, based on the "name" attribute.

Options:
* article:    DEFINITE (for "the") or INDEFINITE (for "a"), defaults to none (see byname)
* sep:        separator (defaults to comma)
* lastJoiner: separator for last two items (just separator if not provided); you should include any spaces (this allows you to have a comma and "and", which is obviously wrong, but some people like it)
* modified:   item aliases modified (see byname) (defaults to false)
* nothing:    return this if the list is empty (defaults to empty string)
* count:      if this is a number, the name will be prefixed by that (instead of the article)
* doNotSort   if true the list isnot sorted
* separateEnsembles:  if true, ensembles are listed as the separate items

For example:

```
formatList(listOfOjects, {def:"a", joiner:" and"})
-> "a hat, Mary and some boots"

formatList(list, {joiner:" or", nothing:"nowhere");
-> north, east or up
```

Note that you can add further options for your own game, and then write your own byname function that uses it.


### function toRoman(number)

Converts the given number to Roman numerals.

### function getDateTime()

Gets the current game date/time as a nicely formatted string. Set up the format in settings.js.


# Language specific string functions

### function conjugate(item, verb)

Returns the correct form of the given verb (string) for the given item.


### function pronounVerb(item, verb, capitalise)

Returns a string containing the pronoun for the item with the verb conjugated, capitalised if "capitalise" is true.


### function nounVerb(item, verb, capitalise)

Returns a string containing the alias for the item with the verb conjugated, capitalised if "capitalise" is true.

### function toWords(number)

Converts the given number to the actual words.

### function toOrdinal(number)

Converts the given number to the ordinal word (first, second, etc.).


# Scope functions

### function scope(fn, options)

There is just one scope function, which covers everything. It takes two parameters, the first a function that returns a Boolean, true if the item is in scope, false otherwise (see later). The second is an optional dictionary of options, of which only `container` is currently used.

```
list = scope(isInside, {container:item});
list2 = scope(isVisible);
```

There are numerous scope functions to test if an item is present that you can use with `scope()`, and you can add your own too. Items have some default functions, but you can override these for individual objects, for example to have something visible in the dark. They all return false if it is too dark to see anything:
```
// True if the room is not dark, the object display propery is scenery
// or if the item "display" attribute is less than scenery.

// The item is at the specified location (and not a container there)
isAt(loc)

// If in a container, the container must be open
isReachable()

// If in a container, the container must be open or traparent
isVisible()

// As isVisible, but excludes scenery
isObvious()
```

Then there are a bunch of functions for use with `scope()` that use the above.



// Just returns true, so gets everything (even rooms)
function world(item)

// Held or here, but not in a container
function isPresent(item)

// ... but not in a container
function isHeldNotWorn(item)

function isHeld(item) {
  return item.isAt(game.player.name);
};
function isHere(item) {
  return item.loc === game.player.loc && item.display >= DSPY_SCENERY;
};
function isHereListed(item) {
  return item.loc === game.player.loc && item.display > DSPY_SCENERY;
};
function isWorn(item) {
  return item.isAt(game.player.name) && item.worn;
};

function isInside(item, options) {
  return item.isAt(options.container.name);
};


// Is the given item in the location named
// or in an open container in that location?
// An item is visible/obvious but not reachable
// if it is in a closed transparent container
// An item is visible but not obvious if it is scenery
function isReachable(item, options) {
  return item.isReachable();
}
function isVisible(item, options) {
  return item.isVisible();
}
function isObvious(item, options) {
  return item.isObvious();
}




# Random functions

### function randomInt(n1, n2)

Returns a random number from 0 to n1 (if n2 is omiited), or n1 to n2, inclusive.


### function randomChance(percentile)

Returns true percentile out of 100 times, false otherwise.

### function randomFromArray(arr)

Returns a random element from the array, or null if it is empty.

### function diceRoll(dice)

Returns a random number based in the standard RPG dice notation. For example 2d6+3 means roll two six sided dice and add three. Returns null if the string cannot be interpreted. Returns the value (non-random) if dice is a number.


# Output functions

There are various output functions, reflecting the different types of messages to display. If you prefer to have a single, uniform style, you can modify styles.css.


### function msg(s, params, cssClass)

Print out the given text. The params and cssClass are optional. The params will be passed to the text processor.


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


### function heading(level, s, params) 

Print out the given text as a heading. Note that the text must have a number before it, indicating the types of heading, from 1 (highest) to 6 (lowest). This uses the standard H1 to H6 HTML headings. During testing, this is neither printed or saved.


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

### function showDropdown(title, options, fn)

Functionally identical to showMenu, but instead of a list of hyperlinks, you get a dropdown list.


### function cmdLink(command, str)

Returns an HTML string, a hyperlink that has the `str` as text and will rn the command when clicked.