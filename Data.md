The world is contained in an array, `data`, that is defined in data.js. Each member of the array is an object, and should be of one of the classes defined in world.js.

# Properties

### `examine`

This can be a string or a function, and will be used when an item is looked at or a room is entered.

For a room, if it is a string, you can put objects in square brackets; if the player looks at them, the parser will acknowledge they are there but give a general "it is not important" message. The message can be customised by changing DEFAULT_DESCRIPTION in lang-en.js. You can add alternative names, too, separated by colons. For example:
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

### `loc`

Determines where the item is. Should be a string; the name of the room or container. You can also use "Held" and "Worn" to have the item be held or worn at the start of the game. Can be "Ubiquitous" to have the item appear in every room.

### `alt`

An array of strings, alternative names the item can be referred to.

### `display

Defaults to "visible", or "invisible" for the player. An invisible item will not get listed, but can be interacted with.
Set to "not here" to have the item in effect be somewhere else (that may not make sense at first glance but it is often useful to have items appear or disappear; the most convient way is to have it in the room all the time, but set it to "not here".

### `pronouns`

How this item is to be referred. Should be one of:

PRONOUNS.thirdperson (the default)
PRONOUNS.firstperson
PRONOUNS.secondperson (default for the player)
PRONOUNS.male
PRONOUNS.female
PRONOUNS.plural

You can modify PRONOUNS in setting.js

### Verbs

The actions seen when the player clicks an object depends on three attributes (be default); hereVerbs, heldVerbs and wornVerbs. Each should be an array of strings.

### `run` and `runTurnscript`

Used for turnscripts - which is any object with these attributes. The "run" attribute should be a function to run, whilst "runTurnscript" is a Boolean. The turnscript will run if "runTurnscript" and the item is either present or "loc" is not set.

### `takable`, `container`

Boolean flags.

### `properName`

Set to true to indicate the name is a proper name. The will stop Quest prepending "the" when it saw, for example, "You drop the teapot".