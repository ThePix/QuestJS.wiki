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
* article:    DEFINITE (for "the") or INDEFINITE (for "a"), defaults to none (see `lang.getName`)
* sep:        separator (defaults to comma)
* lastJoiner: separator for last two items (just separator if not provided); you should not include any spaces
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

If you set `settings.oxfordComma` to `true`, extra commas will be (erroneously) added before the last joiner when there are three or more items.


### function toRoman(number)

Converts the given number to Roman numerals.

### function getDateTime()

Gets the current game date/time as a nicely formatted string. Set up the format in settings.js.

### function displayMoney(n)

Gets the given number as a string formatted as currency. Set up the format in settings.js.

### function getDir(s)

Converts the string to the standard direction name, so "down", "dn" and "d" will all return "down". Uses the `lang.exit_list` array, so language neutral.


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
