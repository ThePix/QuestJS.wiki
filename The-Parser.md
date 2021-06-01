This documents the parser (and in effect tells the users what is possible). As a game creator you would probably not need to touch the parser at all, but there may be times you wonder what is going on.

The parser uses the same basic principle as Quest 5, which is comparing a list of commands with the input text, using regular expressions, but has some big differences.

# Features

### Supports ALL, ALL BUT, IT

You can type:

> GET THE HAT
>
> PUT IT AND TEAPOT IN THE OLD CHEST
>
> DROP ALL BUT SWORD

The "it" will match to the last subject typed by the user, for a command the parser understood. If the hat turns out to be nailed to the ground, the parser will still understand the first command, so "it" will get set to the hat, even though the command failed.

After the second command, the teapot will be "it". The chest is the subject of he command, so not eligible.

It will remember separately for "it", "he", "she" and "they".

Note that this does mean the parser could be letting through objects that are no longer present, so game authors should check if items are present.

The ALL option excludes scenery items.

### Concatenated commands

Users can string commands together using full stops and "then".

> get book, then read it.e.drop book

### Shortcuts

You can use the arrow keys on the number pad (with number lock on) as a short hand for the compass direction, `-` and `+` for UP and DOWN (this feels right, as the `-` is above the `+`), `/` and `*` for IN and OUT. You can also `5` for LOOK or the dot for WAIT.

In "dev" mode, the `0` can be used for TEST, or with Alt and Ctrl for WT A and WT C respectively.

### Context sensitive

The parser will attempt to guess what object the user referred to in various ways. These are mostly set up in the "objects" attribute of a command, which means they can be set for each item (for PUT HAT IN BOX, you can set for both the hat and the box).

_Scope:_ It first looks for objects in the command's scope; for example, the REMOVE command has a scope of `parser.isWorn`, so the parser will look first at items that are worn, before falling back on any object visible if that fails. If a command has multiple objects, each can be given its own scope.

_Item attribute:_ Secondly the parser will give priority to certain objects. It gives higher priority if the item has the right attribute. If you are in a room with a "garage key" and a "garage door", and type OPEN GARAGE, the parser will assume you mean the door, because that has an "open" attribute.

By default, the attribute will be the name of the command, but all lower case, but can be set with "attName" in the "objects" attribute.

_Specific items:_ You can give an "items" attribute, and list the names of items to take priority

_Item priority:_ Items can be given an innate bonus by giving them a "parsePriority" attribute (or set to a negative number if you want the parser to favour every other object).

This means that if there is a "box" and a "big box" and only the big box can be opened (and so has an "open" attribute, OPEN BOX will assume the big box. Or, if there is a room with a woman, Mary, and an item, map, the user can type M,GET M and the parse will understand that Mary should get the map.

### Disambiguation

This is when the parser cannot tell which item the user is referring to. Let us suppose there is a book, a pair of boots and seven bricks here, and the user types TAKE B. The parser cannot choose between the three, so offers a disambiguation menu.

If the player types BRICK, clearly the bricks will be taken.

If the player types BOO, the parser will select the first in the list that matches; the book in this case.

If the player types something that does not match any of the items, this will get treated as a new command, and the TAKE command will be abandoned.


# Debugging

If you are wondering about the parser's decisions, type PARSER during play to turn the debugger on. Now each time you type a command, it will tell you what it is consider as a match for both the command and the candidate objects.


### Access the command

You can use `parser.currentCommand` to access information about the current command, either in your own commands or in the console. The "cmd" attribute is the command that goes matched and "string" is what the user actually typed. The "all" attribute will be true if ALL was used, while the "objects"  array will list matched items.


# Parser Functions

There are a lot of functions in the parser that are probably left there unless you know what you are doing, but are discussed later. However, a few may be usefully called from elsewhere.

### parser.parse(string)

This is the main function. Hand it a string containing a command, and it will try to parse it and execute the command. This is used by both text input and commands from clicking the side pane.

### parser.overrideWith(function)

You can use this to temporarily subvert the parser. The command string sent to `parser.parse` will get passed to the given function, and no other action will be taken. This is used when asking the player a question, as you want to capture the response to handle it, rather than have the parser deal with it.

Once it has been used the function is automatically discarded and normal service resumes. You can force that to happen by calling `parser.overrideWith()` (i.e., with no parameters). This may be useful if the player does a mouse click instead of text input, and you need to clear it ready for the next command.

### parser.currentCommand

A dictionary with the data for the current command, including `objects`, `matches`, `cmd` and `cmdString`.

Name|Type|Comment
---|---|---
cmd|object|The command object that was matched
string|string|The input text, as typed
cmdString|string|The input text as the parser saw it
objects|array|The matched items; this is what gets passed to the command's "script" attribute
objectTexts|array|The text the items were matched against
score|number|The score evaluated by the parser when deciding hood good the match was

### parser.pronouns

What object does "it" "her" etc. currently point to?

### parser.keepTogether

The parser uses this to decide if a line of text input shoulkd be treated as a single command or should be broken up by full stops. The only use-case I can think of is for comments - if the text starts with an asterisk, the parser should treat it as one command, regardless of any full stops in it.

This then is the default:

```
parser.keepTogether = function(s) {
  return lang.regex.MetaUserComment.test(s)
}
```

It is just possible an author might want different types of comments, so could start each type with a different character.

# Technical Notes

The parser is important, but is also complex and potentially hard to comprehend. Generally you do not need to worry about how it does what it does, but in case you do, or are just interested, this section goes into the inner workings.

The parser attempts to get a dictionary, `parser.currentCommand`, that has the command, "cmd", and the objects, "objects" as attributes. It is worth mentioning how the "objects" attribute is arranged, as this is an array of arrays of arrays of objects.

At the top level, `objects` has one element per _position_ in the command. KYLE, PUT HAT, CUP IN BOX has three positions for items, the first being Kyle, the second being the hat and the cup, and the third being the box (but remember they always count from zero!). Each _position_ element has itself a number of elements corresponding to the _words_ in that position. In the case the first and third, they have a single _word_ element, but the second has two, hat and cup.

Each of these _word_ element starts life as an array of _possible_ items, but these will be converted to the actual items before the command script gets it. If that array has zero items, the passer has failed to find a match, and will report it cannot understand. If there is more than one, the parser will need to ask the user to say which she means. If there is just one, it gets converted directly to the item.


### `parser.parse`

This is the top level of the process. It gets given the input string, and everything that happens starts here. That said, the function itself really only handles two things.

Firstly, if `parser.override` is set to a function, Quest calls the functions, deletes `parser.override` and returns. This is used for when the player is typing something other than a command, for example by `askQuestion`. As the name indicates, it allows the parser to be bypassed.

Secondly, it breaks the string into each individual command, which is passed to 

### `parser.parseSingle`

Here, `parser.convertInputTextToCommandCandidate` is called. If the parser fails to understand the input text, this returns a string, which is printed. Otherwise, it returns a dictionary that includes the best matched command and any matched objects. This dictionary can be accessed via `parser.currentCommand`, allowing you to see what the parser is working with.

Then we handle disambiguation. Let us suppose the user typed PUT HAT, CUP IN BOX, and the player happens to be carrying three hats, as well as the cup and box..

`parser.currentCommand.objects` is an array of objects (or texts) corresponding to item positions in the string. For PUT HAT, CUP IN BOX, there are two item positions - HAT, CUP in the first, and BOX in the second so the array will have a length of 2. The length is determined by the length of objects array of the command.

`parser.currentCommand.objects[0]` is an array of objects at the first position in the string. For PUT HAT, CUP IN BOX, there are two items in the first position, so the array will have a length of 2 (and a length of 1 for the second position).

'parser.currentCommand.objects[0][0]' is an array of possible matches. If there are three different hats here, then the array will have a length of 3.

With that in mind, we have to go though the array and sub-array to check each element. If it is an object, fine. If it is an array of length one, we change it to be an object, then fine. However, if it is a longer array, as in this case, then we need to disambiguate. We ask the user to select one from the list, and then we call `parser.parse` again. Calling `parser.parse` with no text skips the first two sections, so we reuse the existing `parser.currentCommand` dictionary, now with the disambiguation resolved.

Lastly, `parser.parse` calls `parser.execute`, as long as the disambiguation has been resolved.

#### `parser.execute`

The `parser.execute` function is pretty straightforward. It first saves the items in case the user uses IT or other pronouns in the next commands. Then it calls the "script" function on the command we found earlier.

It does all that inside a `try/catch` block, so any exceptions thrown will get caught. This allows Quest to give (hopefully) friendly and useful error messages - at least for errors during play.

### `parser.convertInputTextToCommandCandidate`

The `parser.convertInputTextToCommandCandidate` function takes a string, and returns a dictionary with the best matching command - or an error message if it could not find a match. Note that this is just an error for the command; if another command is found, the parser will go with that, and ignore this one. The error message will only be used if no better alternative is found.

The function first normalises the input text, so it is all lower case, tabs are converted to spaces, multiple spaces reduced to single spaces and spaces at the start and end removed. It will also convert numbers in words to digits, if desired.

Then it gets a lists of all the commands that match the input text, using the "regexes" attribute of the command, not considering any items at this stage.

Next it goes through each candidate command, and looks at how well it matches items, using `parser.matchItemsToCmd`. This returns a dictionary, with an assigned a score to each candidate - if item matching is successful. The function uses the scores to find the best match, and returns the winning dictionary.

The dictionary has these keys:

key|comment
---|---
inputString|the initial string
cmdString|the sanitised string
cmd|the matched command object
objects|a list (of a list of a list), one member per capture group in the command regex, as discussed above
score|how this command/item combination scored; negative if an error happened (an error in the input text, rather than in code)
error|a string to report why it failed, if it did


### `parser.matchItemsToCmd`

The `parser.matchItemsToCmd` function is passed the normalised input string and a dictionary with the candidate command. A command can have multiple regexes; the dictionary also contains the one that got the match so we can use it later.

We want to see if this command is a good match to the string. This will involve trying to match objects, according to the values in the command. An array, `arr`, is created with each element being a capture group from the command's regex. There is a chance to manipulate this.

The function goes through each element in `arr`, attempting to match the contains of the capture group to objects in the game world, and as it does so it updates the score attribute of the results dictionary, `res`.

It gets complicated as we can also match against text instead of an item, and then we need to handle ALL and ALL BUT...

### `parser.matchToNames`

Finds a set of items for this position in the command from the string fragment. For PUT HAT, CUP IN BOX, the first position is HAT, CUP, and the second is BOX.

Also takes a set of options from the command that correspond to this position, `cmdParams`, the fallback scope, and a results object, `res`, which will be updated by this function.

Firstly the string fragment is broken up. If there is more than one item name, and the command does not allow that, then `res` is flagged as an error.

Then a list of objects is found for the command's scope, and added to the fallback scope, to give the `scopes`.

Now we can go though the array of item names we got earlier and try to match them to objects, using `parser.matchToName`, which adds the matched items to `objs` and their matches to `matches`.



### `parser.matchToName`

Finds a suitable item for the given string fragment, scopes (array of item arrays) and command parameters (the objects attribute for this bit of the command). It is also passed `objs`; this is an array that the found object lists are added to. We do not want to add duplicates, so this is accumulative.

The complicated part is removing duplicates, which can happen if a name has a comma or "and" in it.



### `parser.findInScope`

Finds a suitable item for the given string fragment and array of item arrays, with a set of options, `cmdParams`, too.

First it handles IT, etc. Then it looks for suitable objects in the array of item arrays. This is the various scopes; if it finds a suitable object in the first scope, it will go with that, but if it fails, it will try the next.

It returns a list of found objects, plus a score that is simply which scope the items were found in; if the first of three scopes, the score is three. If the last, it will be one. Note that the score will be one if a pronoun was used - pronouns ignore scope.

_NOTE:_ I can see an issue here with the user doing GET IT when the item IT refers to is no longer here. Authors might expect the scoping to ensure the item is here, and unless they test really carefully, that might appear to be reliable. It would be possible to check IT is in scope at this point, but I think that has more potential to be confusing, so have chosen not to.


### `parser.findInList`

Finds a suitable item for the given string fragment and item array, with a set of options, `cmdParams`, too.

For each item in the list, it gets a score using `parser.scoreObjectMatch`. It returns an array of the highest scoring items, which could be empty if no suitable iems were found.


### `parser.itemSetup`

The parser needs to derive a few values for every item, and it is best to just do this once, when the item is first encountered (called by `parser.scoreObjectMatch`). It sets "parserOptionsSet" to flag that it has been done.

attribute|type|comment
parserItemName|string|the alias, in all lower case
parserItemNameParts|string array|each word in the alias and alternative names, plus combinations
regex|regex|if this does not already exist, it will be set from "pattern"
parserAltNames|string array|if this does not already exist, it will be set from "pattern"

You could override this. Suppose you have items with double quotes in the names, it would be best to have the parser ignore them. This version, which only differs in the third line, will strip all none alphanumeric characters from the alias the parser uses.

```
  parser.itemSetup = function(item) {
    item.parserOptionsSet = true
    item.parserItemName = item.alias.toLowerCase().replace(/[^\w ]/g, '')
    item.parserItemNameParts = array.combos(item.parserItemName.split(' '))
    if (item.pattern) {
      if (!item.regex) item.regex = new RegExp("^(" + item.pattern + ")$") 
      if (!item.parserAltNames) item.parserAltNames = item.pattern.split('|')
    }
    if (item.parserAltNames) {
      item.parserAltNames.forEach(function (el) {
        if (el.includes(' ')) {
          item.parserItemNameParts = item.parserItemNameParts.concat(el.split(' '))
        }
      })
    }
  }
```


### `parser.scoreObjectMatch`

Determines a score for the given string fragment and item, with a set of options, `cmdParams`, too.

The score is:

score|when
---|---
100|`cmdParams.items` includes the name of the item
60|string exactly matches the alias
55|string exactly matches the regex
50|string exactly matches a part of the name
15+n|string matches the first n letters of the alias
10+n|string matches the first n letters of a part of an alternative alias
n|string matches the first n letters of a part of the name
-1|No match (returned directly)

In addition, an item will have a +20 bonus if the item has an attribute `cmdParams.attName`. If the item has a "parsePriority" attribute, this is also added.

The item's "cmdMatch" attribute is set to the string fragment in case we need to later check what it was matched against and the score returned.

Note that item scores are used only when comparing items for a specific command; they are not considered when comparing commands.