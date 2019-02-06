Note that attributes will only be saved if they are string, integer or Boolean. Functions and objects will not be saved.

Attributes of Exits are not currently saved.

# Rooms

### `desc`

This can be a string or a function (taking a single parameter, this item), or an array of strings and functions, and will be used when a room is entered.

If it is a single string, you can put objects in square brackets; if the player looks at them, the parser will acknowledge they are there but give a general "it is not important" message. The message can be customised by changing DEFAULT_DESCRIPTION in lang-en.js. You can add alternative names, too, separated by colons. For example:
```
  new Room("lounge", {
    examine:"A smelly room with an [old settee:couch:sofa] and a [tv:telly].",
    east:new Exit('kitchen'),
  }),
```
The player will see:

> "A smelly room with an old settee and a tv."

... And will be able to LOOK AT COUCH, etc.

Note that by default the "desc" attribute will not be saved. If you want it to be saved for a specific item, set "mutableDesc" to true on the item (and make sure the "desc" attribute is a string).


### `backgroundNames`

If your description is not a simple string, you can still fake objects in it, just put all the names in an array called "backgroundNames".

```
  new Room("lounge", {
    examine:"A smelly room with an old settee and a tv.",
    east:new Exit('kitchen'),
    backgroundNames:["old settee", "couch", "sofa", "tv", "telly"],
  }),
```


### Compass direction

An `Exit` object.

Note that the attribute names depend on what you have set in EXITS, which by default is set in the language file. If you are producing a game in a language other than English, the attributes will be the compass directions in your language. Or if your game is set on a ship, and you are using "post" and "starboard", the attributes will be "post" and "starboard".

Create an exit like this:
```
  north:new Exit("garage", {use:useWithDoor, door:"garage_door", doorName:"garage door"},),
```
The "use" attribute is a script that is run when the player uses the exit. In this case it is set to a built-in function that links it to a door. The default "use" function will look for an attribute called "msg", which can be a string or function. If you have NPCs, this should be a function so it can react to the player or NPC, but only needs to print a message - everything else is done for you (note that this uses the same system as items, so the function will be sent a Boolean and then the character, even though the Boolean is meaningless in this context).

```
  down:new Exit('basement', {isHidden:function() { return w.trapdoor.closed; }, msg:function(isMultiple, char) {
    if (char === game.player) {
      msg("You go through the trapdoor, and down the ladder.");
    } else {
      msg("You watch " + char.byname("the") + " disappear through the trapdoor.");
    }
  }}),
```

You can also use your own (it will be sent the exit itself, the character using it and the direction as parameters).

Note that exits are not saved, so any attributes set on the exit, as opposed to the room, will not get saved. That said, the "locked" and "hidden" attributes WILL get saved, as they get added to the room before the room is saved. However, the best solution may be to link the state of the exit to an item or room, as in the example above.

### `lightSource()`

A function, defaults to LIGHT_FULL for rooms and LIGHT_NONE for items.

### `visited`

A count of how many times the player has visited this room.

### `beforeEnter()`, `beforeEnterFirst()`, `afterEnter()`, `afterEnterFirst()`, `onExit()`

Functions that run when the player enters of exits a room.

### `description()`

This is called when the player enters a room or does LOOK, and gives the room description, based on the template set up in ROOM_TEMPLATE, and the "desc" attribute. You will probably never need to touch this.

### `onSmell` and `onListen`

Add these to a room to add a smell or sound, to be displayed if the player does SMELL or LISTEN.

# Exits

### `use`

This is the script that runs when the player uses the door. If this is a door (locked or not), you can use the built-in `useWithDoor` function.

```
  north:new Exit("garage", {use:useWithDoor, door:"garage_door", doorName:"garage door"},),
```

### `door` and `doorName`

Used by the `useWithDoor` function.

### `isHidden()`

If it return `true`, the player will be unable to see this exit.

### `msg`

Used when the player uses the exit (if the default `use` script).