This lists the properties you might want to add or modify for items in your game.

# Names

There are a surprising number of attributes just to give an item a name!

### `name`

This is how the item will be identified and must be unique. Unlike Quest 5, it can be modified during the game, but if it changes to something that is already in use, things will go badly.

### `alias`

An alternative name, this is what Quest will match against when the player types a command. If you do not set one, Quest will set this to the name.

### `listalias`

This is what is displayed in the pane on the left. It is not used when trying to match a command. If you do not set one, Quest will set it to the alias, but with a capital letter.

### `alt`

An array of strings, alternative names the item can be referred to. Must be all lower case.

### `byname`

A function that returns a string; the alias. This should be able to take attribute string, either "the" or "a", and return the item alias with the given prefix as appropriate.

This is built-in, but you might want to override for items that have an alias that changes. For example:

```
      byname:function(def){
        var res = this.alias;
        if (def) { res = def + " " + this.alias; }
        if (this.switchedon) { res += " (providing light)"; }
        return res;
      },
```

# Others

### `loc`

Determines where the item is. Should be a string; the name of the room or container. You can also use "Held" and "Worn" to have the item be held or worn at the start of the game. Can be "Ubiquitous" to have the item appear in every room.

### `display`

This determines how visible an object is (so covered the "scenery" and "visible" flags in Quest 5); an integer which should be set to one of these constants:

```
const DSPY_DISPLAY = 10;    // Item accessible and in lists and inventories
const DSPY_LIST_EXCLUDE = 9;// Item accessible and in inventories, but not lists
const DSPY_INV_EXCLUDE = 8; // Item accessible and in lists, but not inventories
const DSPY_SCENERY = 5;     // Item exist and accessible, but not mentioned at all
const DSPY_HIDDEN = 2;      // Item exists here, but not accessible (inc turnscripts)
const DSPY_NOT_HERE = 1;    // Item does not exist yet, but is ready to
const DSPY_DELETED = 0;     // Item no longer exists
```

Defaults to `DSPY_DISPLAY` (but `DSPY_SCENERY` for the player and `DSPY_HIDDEN` for turnscripts).

Set to `DSPY_NOT_HERE` to have the item in effect be somewhere else (that may not make sense at first glance but it is often useful to have items appear or disappear; the most convenient way is to have it in the room all the time, but set it to `DSPY_NOT_HERE` at first, then later change it to `DSPY_DISPLAY`).

### `examine`

This can be a string or a function (taking a single parameter, this item), or an array of strings and functions, and will be used when an item is looked at.

### `desc`

This can be a string or a function (taking a single parameter, this item), or an array of strings and functions, and will be used when a room is entered.

If it is a single string, you can put objects in square brackets; if the player looks at them, the parser will acknowledge they are there but give a general "it is not important" message. The message can be customised by changing DEFAULT_DESCRIPTION in lang-en.js. You can add alternative names, too, separated by colons. For example:
```
  new Room("lounge", {
    examine:"A smelly room with an [old settee:couch:sofa] and a [tv:telly].",
    east:'kitchen'
  }),
```
The player will see:

> "A smelly room with an old settee and a tv."

... And will be able to LOOK AT COUCH, etc.

### Compass direction or verb

Can be a string (name of a room), a script or (for a compass direction) an `Exit` object.

### `pronouns`

How this item is to be referred. Should be one of:

PRONOUNS.thirdperson (the default)
PRONOUNS.firstperson
PRONOUNS.secondperson (default for the player)
PRONOUNS.male
PRONOUNS.female
PRONOUNS.plural

You can modify PRONOUNS in setting.js

If `item` is set to be female, `item.pronouns.subjective` will be "she".

### Verbs

The actions seen when the player clicks an object depends on three attributes (by default); hereVerbs, heldVerbs and wornVerbs. Each should be an array of strings.

### `turnscript` and `runTurnscript`

Used for turnscripts - which is any object with these attributes. The "turnscript" attribute should be a function to run, whilst "runTurnscript" is a Boolean. The turnscript will run if "runTurnscript" and the item is either present or "loc" is not set.

Note there there is nothing special about a turnscript item. You could add these attributes to an NPC so the turnscript runs whenever the player is in the same room as the NPC.

### `takable`, `container`, `closed`, `locked`, `transparent`

Boolean flags. Note using "closed" instead of "isopen" as in Quest 5 so we can still use "open" and "close" as verbs.

### `properName`

Set to true to indicate the name is a proper name. The will stop Quest prepending "the" when it says, for example, "You drop the teapot". Quest 5 does this via the type, but the advantage of doing it as a flag is you can change it during the game, so "unknown man" can become "Fred", with "properName" getting set to `true` at the time.