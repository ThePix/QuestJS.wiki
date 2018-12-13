The world is contained in an array, `data`, that is defined in data.js. Each member of the array is an object, and should be of one of the classes defined in world.js.

It may be that this should be done in an XML file, as is the case for Quest 5. JavaScript should be able to handle that readily enough. What is not so clear is whether scripts can be handled readily in this format, given it is generally considered bad to use `eval` in JavaScript, because of the security issues. XML would mean more typing if you are creating the file by hand. It may come down to what the editor can cope with.


# The `data` array.

An array is set up in JavaScript like this:

```
var data = [
];
```

Between the square brackets, we put each item or room, in the form of a JavaScript object. The basic form looks like this:

```
  new UseableItem("chair", {
    loc:"lounge",
    examine:'A cheap plastic chair.'
  }),
```

We start by saying this is a new object, and then giving the type of the object, "UseableItem". This is actually a function, and the parameters go in brackets. The first paramter is the name, "chair" in this case, in double quotes. The second parameter, after the comma, is a dictionary - a series of name-value pairs, separated by commas, surrounded by curly braces. In this case there are two pairs, the first is "loc", which gives the location, the second is "examine", which gives the description when the item is examined.

Here is a more compicated example:

```
  new TakableItem("knife", {
    loc:"lounge",
    sharp:false,
    examine:function(item) {
      if (item.sharp) {
        msg("A really sharp knife.");
      }
      else {
        msg("A blunt knife.");
      }
    },
  }),
```

This has a third name-value pair, a custom attribute called "sharp". Also, the "examine" attribute here is a function (equivalent to a script in Quest 5), so the text the player sees will depend on the value of the custom attribute.

Here is an example with two rooms and one item:

```
var data = [
  
  new Player("me", {
    loc:"lounge",
  }),

  new Room("kitchen", {
    examine:'A clean room.',
    west:"lounge",
  }),

  new Room("lounge", {
    examine:'A smelly room with an [old settee:couch:sofa] and a [tv:telly].',
    east:'kitchen'
  }),

  new TakableItem("ball", {
    loc:'Held',
    examine:'A red ball.',
    drop:function(self) {
      msg('You drop the stupid ' + self.name + '.');
      self['loc'] = "lounge"
    },
  }),
];
```

There are several built-in properties, as you will see below.

# Properties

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

### `loc`

Determines where the item is. Should be a string; the name of the room or container. You can also use "Held" and "Worn" to have the item be held or worn at the start of the game. Can be "Ubiquitous" to have the item appear in every room.

### `alt`

An array of strings, alternative names the item can be referred to. Must be all lower case.

### `display

Defaults to "visible", or "invisible" for the player. An invisible item will not get listed, but can be interacted with.
Set to "not here" to have the item in effect be somewhere else (that may not make sense at first glance but it is often useful to have items appear or disappear; the most convenient way is to have it in the room all the time, but set it to "not here".

### `pronouns`

How this item is to be referred. Should be one of:

PRONOUNS.thirdperson (the default)
PRONOUNS.firstperson
PRONOUNS.secondperson (default for the player)
PRONOUNS.male
PRONOUNS.female
PRONOUNS.plural

You can modify PRONOUNS in setting.js

It `item` is set to be female, `item.pronouns.subjective` will be "she".

### Verbs

The actions seen when the player clicks an object depends on three attributes (by default); hereVerbs, heldVerbs and wornVerbs. Each should be an array of strings.

### `run` and `runTurnscript`

Used for turnscripts - which is any object with these attributes. The "run" attribute should be a function to run, whilst "runTurnscript" is a Boolean. The turnscript will run if "runTurnscript" and the item is either present or "loc" is not set.

### `takable`, `container`, 'closed`, `locked`, `transparent`

Boolean flags. Note using "closed" instead of "isopen" as in Quest 5 so we can still use "open" and "close" as verbs.

### `properName`

Set to true to indicate the name is a proper name. The will stop Quest prepending "the" when it says, for example, "You drop the teapot". Quest 5 does this via the type, but the advantage of doing it as a flag is you can change it during the game, so "unknown man" can become "Fred", with "properName" getting set to `true` at the time.