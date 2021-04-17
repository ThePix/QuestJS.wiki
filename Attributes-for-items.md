This lists the attributes you might want to add or modify for items in your game. Several are functions; I am wanting to pass responsibility for decisions to the item, so, for example, the container can decide if it is blocking access to its contents (which by default depends on the "closed" attribute, but can be modified for your container).

_Note 1:_ Attributes will only be saved if they are string, number, Boolean, string array or number array. Functions, other arrays and objects will not be saved.

_Note 2:_ Attributes should not be  deleted or set to `undefined` or `null`, as they will not get saved in that state.

# Names

There are a surprising number of attributes just to give an item a name! The only one you _must_ provide is "name", and that is usually enough. However, using the others where required will make your game far more slick, as Quest will know how to properly refer to the object.

When you refer to an object in text the player will see, you should be using the `lang.getName` function (or better, use a [text processor directive](https://github.com/ThePix/QuestJS/wiki/The-Text-Processor#nm-and-nms)), as again this will allow Quest to decide exactly how to modify the name. You can include a number of options:

* article: Set to DEFINITE to prepend "the" or INDEFINITE to prepend "a" (if appropriate)
* modified: Set to `true` to have any modifier added such as "(worn)" for clothing or the contents for a container
* [itemname]_count: The count (of a COUNTABLE) to be prepended to the name
* possessive: Gives the possessive form (appending `'s` by default) if `true`



### `name`

This is how the item will be identified and must be unique. Unlike Quest 5, it can be modified during the game, _but you should not anyway_!

A name can only include letters, digits and underscores. I suggest using lower case, except for proper names, which should be properly capitalised, and substituting spaces for underscores. Thus, for a character called Lara, set the name to "Lara", for the red ball set it to "red_ball". Following this convention will allow Quest to set other values correctly.

### `alias`

An alternative name, this is what Quest will match against when the player types a command and what Quest prints to screen. If you do not set one, Quest will set this to the name, but with underscores replaced with spaces. Setting it yourself allows you to include accents, hyphens, etc. or have a number at the start.

You should capitalise proper names and use lower case otherwise so they are displayed properly.

### `listAlias`

This is what is displayed in the pane on the left. It is _not_ used when trying to match a command. If you do not set one, Quest will set it to the alias, but with a capital letter at the start.

### `setAlias`

Obviously the parser uses the alias to match commands, but does so using its own set of attributes on the object. The only time you need to worry about that is if you change the alias during play. The easiest way is to use `setAlias` (which will delete the attributes the parser uses, a dictionary called "parserOptionsSet", and let the parser re-create them). It will also update the list alias, but you can send a second string if you do not like the default.

Here is an example:

```
w.mysteryObject.setAlias('Orb of Nightmares')
```

### `parserAltNames`

A list of alternative names the parser can use to match against. If the parser does not get a full match with the alias or one of these then it will try matching against the start, so if we have a flashlight set up, using the example code below, the parse will match "f" or "t" (if it has no better match).

```
parserAltNames:['torch'],
```

### `regex`

A [regular expression](Regular-expressions) allowing alternative names to be matched. The parser will consider a match with this or the alias or a "parserAltNames" to be good. Otherwise a partial match with the alias or "parserAltNames" will be taken as a lesser match.

A couple of examples; note `^` and `$` are used to mark the start and end. Use a vertical bar to separate options. The `?` indicates the preceding character is optional, so in the second example, the "s" at the end is optional.

```
regex:/^(me|myself|player)$/
regex:/^(shoe|boot)s?$/
```

### `pluralAlias`

This is only used by COUNTABLE items, but could also be used for others where there might be more than one and they are grouped together. It will be set by default by appending an "s". You only need to use it if your object has an unusual plural form (and might be referred to in the plural).

### `properName`

A Boolean. Set to true for if this item has a proper name, to prevent "a" or "the" getting prepended. Quest will set this automatically depending on whether the alias (or name if not set) starts with a capital or not, but you cvan set yourself to override. You might need to set it if the alias changes too.

### `indefArticle`

You can use this to override how Quest adds "a" to an item. By default, nothing is added if it is a "properName" or mass noun, "some" is added if it is a plural, "an" is added if it starts with a vowel and "a" otherwise.



### `pronouns`

How this item is to be referred. Should be a dictionary the keys of which are illustrated here:

```
{subjective:"it", objective:"it", possessive: "its", poss_adj: "its", reflexive:"itself"}
```

The best way to do this is to use the built-in dictionaries (and some functions assume this is the case):

```
lang.pronouns.thirdperson (the default)
lang.pronouns.firstperson
lang.pronouns.secondperson (default for the player)
lang.pronouns.male
lang.pronouns.female
lang.pronouns.plural
lang.pronouns.massnoun
```

You can modify `lang.pronouns` in the language file (lang-en.js).

If `item` is set to be female, for example, `item.pronouns.subjective` will be "she". You can use "massnoun" for underwear, and "plural" for pants, for example.

If you use your own dictionary, you should also set "indefArticle" to the string to prefix for the indefinite article (probably "a ", "some" or "").

### `byname(options)`

This was used at one time where `lang.getName` is now. Originally it made sense to have a function that is an attribute of the object, but that does not work too well with internationalisation - for example, forming the possessive in English is generally done by adding apostrophe s, but in German is done by modifying the ending in a number of ways. This necessarily has to be done in the language file, and so the functionality of "byname" is now in `lang.getName.`


# Location attributes

Attributes involving in where the item is. Note that "loc" (short for location) is always a string, the _name_ of the location, not the object that is the location. To change a location, use `world.setRoom(char, roomName, dir)` for the player or an NPC. For items it is usually best to use the `moveToFrom` method described below, though if you know for certain what the item is and that it has a "loc" attribute, and you do not want events getting triggered, it should be safe to set "loc".

### `loc`

Used by the default `isAtLoc` to determine where the item is. You cannot rely on setting this to work, as some items (for example COUNTABLE items) will ignore it. Use `moveToFrom` to move items generally, and `setRoom` for the player and NPCs. Use `isAtLoc` to check if an item or character is at a location.

_Only use this attribute to determine an item's location when you are certain it will exist; for a specific item._

### `isAtLoc(room_name, situation)`

Is this object at the given location? Returns a Boolean. By default, this returns `true` if the given location matches the "room" attribute (which must be the name of the room, not the object), but you can override this to give ultimate control on where an item is. If it always returns `true`, an item will be everywhere. In this example, the door is in two rooms (and has no "loc" attribute):

```javascript
createItem("garage_door", OPENABLE(false), LOCKED_WITH("garage_key"), {
  examine: "The door to the garage.",
  alias: "garage door",
  isAtLoc:function(room_name) {
    return (room_name == "kitchen" || room_name == "garage");
  }
});
```

For an item that is everywhere, check if the "room" is actually a room (so it does not appear in the player inventory or containers):

```javascript
createItem("walls", {
  examine:"They're walls, what are you expecting?", 
  regex:/^wall$/,
  isAtLoc:function(room_name) { return w[room_name].room; },
});
```

In fact, for walls you will probably want to flag it as scenery, and in that case your "isAtLoc" function needs to also take account of the situation - the walls are there if the player does EXAMINE WALL, but not if the player does LOOK. The best way to do that is to use "complexIsAtLoc", which will handle the complexities of the situation behind the scenes, and is discussed in the next section.

Let us look at the situation attribute in more detail.

If the parser is asking if the item is there, situation will be `world.PARSER`. If it is the LOOK command, or the equivalent, then situation will be `world.LOOK`. A scenery object would return true for the former, but not the latter. If the information has been requested by the inventories in the side pane, the value will be `world.SIDE_PANE`. If the situation is `world.ALL`, then the item should just be there (this is used to determine in a container holds the item or an NPC has it).

This example is for a component, which should be present for the parser so the player can interact with it, but not otherwise, as it will be listed as the whole item.

```javascript
  isAtLoc:function(loc, situation) {
    if (situation !== world.PARSER) return false;
    let cont = w[this.loc];
    if (cont.isAtLoc(loc)) { return true; }
    return cont.isAtLoc(loc);
  },
```

### `complexIsAtLoc(loc)`

This is like isAtLoc, but for complex items. It is used by `isAtLoc`, if it exists, to determine the items location, while `isAtLoc` can worry about the "situation". In the example below, the item is present in every room, but flagged as scenery.

```javascript
createItem("walls", {
  examine:"They're walls, what are you expecting?", 
  regex:/^wall$/,
  scenery:true,
  complexIsAtLoc:function(room_name) { return w[room_name].room; },
});
```

In these two examples, the sky will be in any room flagged at an "exteriorRoom" and sand in any room that starts "beach"; again both are scenery.

```javascript
createItem("sky", { 
  complexIsAtLoc:function(room_name) {
    return w[room_name].exteriorRoom;
  },
  scenery:true,
  examine:"The sky is blue; no clouds in sight.",
});


createItem("sand", { 
  complexIsAtLoc:function(room_name) {
    return /^beach/.test(room_name);
  },
  scenery:true,
  examine:"The sand is almost white.",
});
```


### `countAtLoc(loc)`

For a COUNTABLE item, returns the number at the given location. Otherwise returns 1 if the item is there, 0 otherwise.


### `moveToFrom(fromLoc, toLoc, count)`

Use this to move an item. This will ensure items that do not use the "loc" attribute get moved properly. The "toLoc" and "count" parameters are optional, and probably only useful for COUNTABLE items ("toLoc" will get set to the items currently location if not set, so should be supplied for items that do not use "loc").

If fromLoc is the same as toLoc, nothing happens (i.e., the three event functions below will not get called).

For the player, use the `world.setRoom` function, as that also takes a direction, allowing the system to inform the player what the character is doing, among other things. For NPCs, there is also `moveWithDescription`.

### `world.setRoom(char, roomName, dir, forced)`

Moves the given character to the given location. Can also be used to move an NPC, but just gives a message and set "loc", however, this does make it char-neutral 9i.e., you can use this if you do not know if this in the player or an NPC). Also calls onCarry, so rope works! You can suppress output (if, say, that is done elsewhere) by sending `false` for dir. If "force" is `true`, the move will happen even if the character is already in this room.


### `onMove(fromLoc, toLoc)`

If an item has this function, it will be called after the item is moved.

Note that if this function uses `moveToFrom` to subsequently move the item, you could end up in an endless loop! You will need to use "loc" and some care in that situation.

### `itemTaken(item, count)`, `itemDropped(item, count)`

As long as `moveToFrom` has been used, these will be called when an item moves. This means you can have a container or room respond when an item is put there or is taken away.

### `previousLoc`

Stores the previous location for the player and NPCs (as long as they are moved using `world.setRoom`). Note that by default this will initially be `undefined` (but you could give it a value in `createItem`), so if you use this, you might need to check that.

This could be useful for a lift system. When the player enters the lift, you want to know what floor she is currently on, which you can get from what the `previousLoc` value. If the game starts in the lift, you might want to set `previousLoc` to "lobby", say, to have the lift start the game on that floor.


# Other

### `scenery`

Just as with Quest 5, setting this to true makes the object scenery, so it will not appear in a room description (say when the player does LOOK), but the player can still interact with it.

If the player picks up an item, this attribute will automatically be set to false.

It can be a good idea to check the value of this attribute in a room description via the text processor, so the item only gets mentioned when the attribute is true. When the player picks it up, `scenery` is set to false, and the room description no longer says it is there.

```
The shed is disappointingly empty{if:flashlight:scenery:, apart from a torch in the far corner}.
```

By default, items flagged as scenery do not appear in the lists in the side panes. However, setting `settings.showSceneryInSidePanes` to `true` will change that; items will still not appear in the list for rooms, but will appear in the side panes. This is a good idea if you have no command line in your game.

### `examine`

This can be a string or a function, and will be used when an item is looked at.

If this is a function, it can be given two parameters. The first is a Boolean that will be true if this is one of several objects being examined. To allow for that, you should prefix the output with `prefix(item, isMultiple)`, for example like this:

```javascript
msg(prefix(item, isMultiple) + "A funny-looking thing.");
```

The second parameter is the character doing the examining. By default that will only ever be the player, so generally this can be ignored.

The function should return `true` to indicate the action was successful.

Some templates (such as ROPE) use `examineAddendum()` to automatically append the state of the rope to the description - but only if it is a string. You can add it to your own function like this:

```javascript
  examine:function(isMultiple) {
    msg(prefix(this, isMultiple) + "The rope is about 40' long." + this.examineAddendum())
    return true
  },
```

### `parsePriority`

If the parser cannot decide if the player is referring to a number of different items, the disambiguation menu is displayed. Sometimes we can guess in advance, and you can use this attribute to encourage or discourage the parser to pick this item when decided what the player is referring to. Use a positive value to have the parser tend towards this item (perhaps 10) and a negative to indicate it should tend not to (say -10).

### `excludeFromAll`

If the player does GET ALL, any item with `excludeFromAll` set to true will be skipped. This is set by default for NPCs.


### `takeable`, `player`, `room`, `wearable`, `countable`, etc.

Most templates set a Boolean flag, so items can be identified as that type. Should not be changed!


### `lightSource()`

A function, defaults to LIGHT_FULL for rooms and LIGHT_NONE for items.


### `icon()`

Returns the file name of the item's icon. As this is a function, the name returned could depend on the item state, for example, whether a container is open or closed.

# A Note About Verbs

An item's verbs are the options that appear under it in the list in the side pane. All items have "Examine", and if it has a "use" attribute, it will also have "Use". Templates add others. You can add your own too. There are two techniques. The first is as an array. Use the "heldVerbs", "hereVerbs" and wornVerbs" attributes.

This example will add "Read", but only when the item is held.

```javascript
createItem("book", TAKEABLE(), { 
  loc:"lounge",
  examine:"A leather-bound book.",
  heldVerbs:["Read"], 
}
```

The alternative is with the "verbFunction" attribute. This must be a function, that takes a list of verbs. You can then add new verbs as the situation dictates - or remove them, if necessary. See [here](https://github.com/ThePix/QuestJS/wiki/No-Command-Line#displaying-verbs) for more on that.

# A Note About Name Modifiers

A name modifier is a brief word or phrase that flags the current state of an object. It might flag a hat as "worn" or a torch as "providing light". Templates do this for you in a lot of instances, but you might want to add you own. Just add a "nameModifierFunction" function that accepts a list for the parameter.

```javascript
createItem("dynamite", TAKEABLE(), {
  loc:"shed",
  examine:"A stick of dynamite. Be very careful...",
  nameModifierFunction:function(list) {
    if (this.hasBeenLit) list.push('fuse burning')
  },
})
```

The function could also be used to remove modifiers.

You can modify the format of the modifiers by adding your own `util.getNameModifiers` function (say in code.js). This version puts them in square brackets, separated by a vertical bar - all the action takes place in the penultimate line.

```javascript
util.getNameModifiers = function(item, options) {
  if (!options.modified) return ''
  const list = []
  for (let f of item.nameModifierFunctions) f(item, list)
  if (item.nameModifierFunction) item.nameModifierFunctions(list)
  if (list.length === 0) return ''
  return ' [' + list.join('|') + ']'
}
```