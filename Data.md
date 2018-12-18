The world is contained in an array, `data`, that is defined in data.js. Each member of the array is an object, and should be created using either `createItem` or `createObject`, defined in world.js.

It may be that this should be done in an XML file, as is the case for Quest 5. JavaScript should be able to handle that readily enough. What is not so clear is whether scripts can be handled readily in this format, given it is generally considered bad to use `eval` in JavaScript, because of the security issues. XML would mean more typing if you are creating the file by hand. It may come down to what the editor can cope with.


# The `data` array.

An array is set up in JavaScript like this:

```
var data = [
];
```

Between the square brackets, we put each item or room, in the form of a JavaScript function call. The basic form looks like this:

```
  createItem("coin", [
    TAKABLE,
    { loc:"lounge", examine: "A gold coin."  }
  ]),
```

We start by calling the `createItem` function, and the parameters go in brackets. The first parameter is the name, "coin" in this case, in double quotes. Every item or room must have a unique name. I suggest lower case except for proper names which should be capitalised.

The second parameter, after the comma, is an array (or list), and is actually spread over four lines. The square brackets note the start and end. This array has two elements, each followed by a comma but you might only have one, you might have more.

Each element is a dictionary. The first is a built-in dictionary called TAKABLE which loads in some defaults that will allow the player to pick up and put down this object.

The second dictionary is where we customise this specific item, so we better concentrate on that:

```
    { loc:"lounge", examine: "A gold coin."  }
```

A dictionary is actually a series of name-value pairs, separated by commas, surrounded by curly braces. In this case there are two pairs, the first is "loc", which gives the location, the second is "examine", which gives the description when the item is examined.

Here is a more complicated example:

```
  createItem("knife", [
    TAKABLE,
    { loc:"lounge", sharp:false, examine:function(item) {
      if (item.sharp) {
        msg("A really sharp knife.");
      }
      else {
        msg("A blunt knife.");
      } },
    }
  ]),
```


This has a third name-value pair, a custom attribute called "sharp". Also, the "examine" attribute here is a function (equivalent to a script in Quest 5), so the text the player sees will depend on the value of the custom attribute.

In the example below, the item is set to be both takable and wearable. Also, because we want Quest to refer to the boots as "they" or "them" we set the pronouns attribute to use plural.

```
  createItem("boots", [
    TAKABLE,
    WEARABLE,
    { loc:"lounge", pronouns:PRONOUNS.plural, examine:"Some old boots.", }
  ]),
```  

Here is an example with two rooms and one item:

```
var data = [
  
  createItem("me", [
    PLAYER,
    { loc:"lounge", }
  ]),

  createObject("kitchen", [{
    examine:'A clean room.',
    north:new Exit('lounge'),
  }]),

  createObject("lounge", [{
    examine:'A smelly room.',
    east:'kitchen'
  }]),

  createItem("coin", [
    TAKABLE,
    { loc:"lounge", examine: "A gold coin."  }
  ]),
  
```

Note that the first object is given the PLAYER attributes; you must have one in your game; this will become the player.

The two rooms are created using `createObject` rather than `createItem`. The `createItem` adds some defaults for items ("You can't do that"), and then calls `createObject`. For rooms we can just use `createObject` directly (it does not matter much for rooms; if you have something that is both a room and an item, use `createItem`).


There are several built-in properties, as you will see below.

# Properties

### `name`

This is how the item will be identified and must be unique. Unlike Quest 5, it can be modified during the game, but if it changes to something that is already in use, things will go badly.

### `alias`

An alternative name, this is what Quest will match against when the player types a command. If you do not set one, Quest will set this to the name.

### `listalias`

This is what is displayed in the pane on the left. It is not used when trying to match a command. If you do not set one, Quest will set it to the alias, but with a capital letter.

### `alt`

An array of strings, alternative names the item can be referred to. Must be all lower case.

### `loc`

Determines where the item is. Should be a string; the name of the room or container. You can also use "Held" and "Worn" to have the item be held or worn at the start of the game. Can be "Ubiquitous" to have the item appear in every room.

### `display

Defaults to "visible" ("invisible" for the player). An invisible item will not get listed, but can be interacted with.
Set to "not here" to have the item in effect be somewhere else (that may not make sense at first glance but it is often useful to have items appear or disappear; the most convenient way is to have it in the room all the time, but set it to "not here".

### `examine`

This can be a string or a function (taking a single parameter, this item), and will be used when an item is looked at or a room is entered.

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

### `takable`, `container`, 'closed`, `locked`, `transparent`

Boolean flags. Note using "closed" instead of "isopen" as in Quest 5 so we can still use "open" and "close" as verbs.

### `properName`

Set to true to indicate the name is a proper name. The will stop Quest prepending "the" when it says, for example, "You drop the teapot". Quest 5 does this via the type, but the advantage of doing it as a flag is you can change it during the game, so "unknown man" can become "Fred", with "properName" getting set to `true` at the time.