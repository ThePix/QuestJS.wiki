_Note 1:_ Attributes will only be saved if they are string, number, Boolean, string array or number array. Functions, other arrays and objects will not be saved.

_Note 2:_ Attributes should not be  deleted or set to `undefined` or `null`, as they will not get saved in that state.

# Rooms

### `name`, `alias`, `properName`

Room names work the same as [item names](https://github.com/ThePix/QuestJS/wiki/Attributes-for-items), and this is discussed more there. The important attributes are `name` (set from the createRoom function), `alias` and `properName`. For full details go [here](https://github.com/ThePix/QuestJS/wiki/Naming-Items-and-Rooms).


### `desc`

This can be a string or a function that returns a string, and will be used when a room is entered.

Note that you can use a vertical bar, `|`, to signal a new paragraph.

#### As a string

If it is a single string, you can put objects in square brackets; if the user looks at them, the parser will acknowledge they are there but give a general "it is not important" message. The message can be customised by changing `lang.default_description`. You can add alternative names, too, separated by colons. For example:

```javascript
  new Room("lounge", {
    examine:"A smelly room with an [old settee:couch:sofa] and a [tv:telly].",
    east:new Exit('kitchen'),
  }),
```

The user will see:

> "A smelly room with an old settee and a tv."

... And will be able to LOOK AT COUCH, etc.

If this is a function it needs no parameters, but should return the description as a string (rather than print it itself).

#### As a function

If "desc" is a function, it must return the string to be printed rather than print itself (this is to be compatible with `settings.roomTemplates`). A good general approach is to create a string with `let`, and then to add to it as required, before returning it.

```
  desc:function() {
    let s = "The cloakroom is {cloakHere:dimly:brightly} lit, and is little more than a cupboard. "
    if (w.cloak.isAtLoc('hook')) {
      s += "Your cloak is hung from the only hook."
    }
    else if (w.cloak.isAtLoc(this)) {
      s += "There is a single hook, which apparently was not good enough for you, to judge from the cloak on the floor."
    }
    else {
      s +="There is a single hook, which strikes you as strange for a cloakroom."
    }
    s += " The only way out is back to the east. "
    return s
  },
```

### `backgroundNames`

If your description is not a simple string, you can still fake objects in it, just put all the names in an array called "backgroundNames".

```javascript
  new Room("lounge", {
    examine:"A smelly room with an old settee and a tv.",
    east:new Exit('kitchen'),
    backgroundNames:["old settee", "couch", "sofa", "tv", "telly"],
  }),
```

### Direction attributes

An `Exit` object.

Note that the attribute names depend on what you have set in lang.exit_list, which by default is set in the language file. If you are producing a game in a language other than English, the attributes will be the compass directions in your language. If your game is set on a ship, and you are using "port" and "starboard", the attributes will be "port", "starboard", etc. (see [here](https://github.com/ThePix/QuestJS/wiki/Alternative-directions) for hoe that can be done).

Create an exit like this:

```javascript
  west:new Exit("lounge"),
  north:new Exit("garage", {use:useWithDoor, door:"garage_door", doorName:"garage door"},),
  down:new Exit('basement', {msg:function(isMultiple, char) {
    if (char === game.player) {
      msg("You go through the trapdoor, and down the ladder.");
    } else {
      msg("You watch " + char.byname({article:DEFINITE}) + " disappear through the trapdoor.");
    }
  }}),
```

The first example is a simple exit from one room to another. The other two show how an exit can be customised.

The "use" attribute is a script that is run when the player uses the exit. In this case it is set to a built-in function that links it to a door. 

The default "use" function will look for an attribute called "msg", which can be a string or function. If you have NPCs, this should be a function so it can react to the player or NPC, but only needs to print a message - everything else is done for you (note that this uses the same system as items, so the function will be sent a Boolean and then the character, even though the Boolean is meaningless in this context).

You can also use your own (it will be sent the exit itself, the character using it and the direction as parameters).

Note that exits are not saved, so any attributes set on the exit, as opposed to the room, will not get saved.

Exits are discussed more at the end of this document.

When the game starts, every location (in fact, every object) will be checked to ensure all direction attributes are Exit objects, and other attributes are not. It will also check the exit destination exists - if you want your exit to go nowhere, use the special name "_".

### `lightSource()`

A function, defaults to LIGHT_FULL for rooms and LIGHT_NONE for items.

### `visited`

A count of how many times the player has visited this room.

### `beforeEnter()`, `beforeFirstEnter()`, `afterEnter()`, `afterFirstEnter()`, `onExit()`

Functions that run when the player enters or exits a room. Note that the TRANSIT template uses the "beforeEnter" attribute; if you want to add this to a location that uses that template you will need to copy-and-paste the code from the template to your custom function.

### `afterEnterIf()`

A further function that runs when the player enters a room. It is often the case, I have found, that you want a one off-event when the player enters the room, but not necessarily the first time. To handle this you could use `afterEnter()`, checking the condition, and adding a flag to test if it has already happened, however, this is perhaps a better alternative.

The attribute should be a dictionary. Each entry in the dictionary should itself be a dictionary, with a test function and an action function. The "test" function should return `true` when you want the event to trigger. The "action" function should do the work.

This example has two events, but you can have as many or as few as you like.

```javascript
  afterEnterIf:{
    playerWearingHat:{
      test:function() { return game.player.hasHat },
      action:function() {
        msg("Everyone in the room applauds your hat.")
      },
    playerHasCompleted:{
      test:function() { return game.player.state === 7 },
      action:function() {
        msg("Everyone in the room is stunned you have managed to actually complete the game.")
      }
    },
  }
```

Note that each event will only ever fire once. You can check which have been done by looking at the room's "afterEnterIfFlags" attribute, which will be a string of the event names, separated by spaces.


### `description()`

This is called when the player enters a room or does LOOK, and gives the room description, based on the template set up in `settings.room_template`, and the "desc" attribute. You will probably never need to touch this.

### `onSmell` and `onListen`

Add these to a room to add a smell or sound, to be displayed if the user does SMELL or LISTEN.


# Exits

_Note 3:_ Attributes of Exits are not currently saved. It is generally better to have a function on the exit that checks the state of something else, such as the room. If you do want to save the attributes, you can add [preSave and postLoad](https://github.com/ThePix/QuestJS/wiki/Save-Load#customising-for-other-attributes) functions to a room.

This means that all the attributes on an exit can be divided between: those you set when creating them; those that are actually on the room; and a number of utility functions you can use during play.

_Note 4:_ For locked exits, consider using the [LOCKED_DOOR](https://github.com/ThePix/QuestJS/wiki/Template:-LOCKED_WITH,-LOCKED_DOOR-and-KEY#locked_door) template.


### `name`, `dir` and `origin`

These attributes are set implicitly when you create the exit. The "name" is where the name of the location the exit goes to, the "origin" is the location (not the name) where it comes from, and "dir" is the direction.

Consider:

```javascript
  new Room("lounge", {
    examine:"A smelly room with an [old settee:couch:sofa] and a [tv:telly].",
    east:new Exit('kitchen'),
  }),
```

In this example,  the "name" attribute will get set to "kitchen", the "dir" to "east" and the "origin" to "lounge".

NOTE: Set the destination of an exit to '_' to have it go nowhere. This acts as a kind of placeholder, and Quest will know it is not a proper exit.

NOTE: If you are doing something fancy that involves creating rooms and exits in `settings.setup`, you will need to set "dir" and "origin" for them yourself. Quest sets them during initialisation, and will do it before your fancy exits are created.

### `use`

This is the script that runs when the player uses the door. The default is just to move the player to the exit's destination,

If this is a door (locked or not), you can use the built-in `util.useWithDoor` function.

```javascript
  north:new Exit("garage", {use:util.useWithDoor, door:"garage_door", doorName:"garage door"},),
```

If the exit can never be used - it is just decoration or leads off scene - use `util.cannotUse`. The default message will say the door is locked, but you can add your own.

```javascript
  south:new Exit("_", {use:util.cannotUse, msg:'It is generally a bad idea to go into air locks.'}),
```

If you write your own `use` function, it should take the character and the direction as parameters, and return `true` if the character moves, `false` otherwise. In addition, you can access the exit itself (and so any attributes of it) using `this`.

Here is an example. It checks a couple of situations where the exit cannot be used, and just prints a message and returns false. If the exit can be, the default function is used to sort it all out.

```javascript
  west:new Exit("ballroom_hall", {use:function(char, dir) {
    if (w.ballroom.state === 1) {
      msg("You wonder if you can slip out unnoticed. Probably not.")
      return false
    }
    if (w.ballroom.state === 2) {
      msg("The door is locked.")
      return false
    }
    return util.defaultExitUse(char, dir, this)
  }}),
```

### `door` and `doorName`

Used by the `useWithDoor` function.

### `isHidden()`

This is a built-in function, but you may want to override it to do your own thing. If it returns `true`, the player will be unable to see or use this exit.

### `isLocked()` and `lockedmsg`

`isLocked()` is a built-in function, but you may want to override it to do your own thing. If `isLocked()` returns `true`, the player will be unable to use this exit, getting a message instead, a default message that it is locked, or `lockedmsg` if that is set.

### `msg`

Used when the player uses the exit (if the default `use` script).

### `scenery`

Set `scenery` to `true` (as with objects) to make an exit scenery. Note that by default this will not get saved when the user saves the game, so do not change the value during play.

An exit set to scenery will not appear on the compass rose.

### `alsoDir`

Sometimes you want an exit to be two (or more?) directions, for example, a staircase to the west could be used with UP or WEST. For a simple exit with no attributes, it is not much bother to just create two exits. If more complicated, however, just create one, but add an `alsoDir` attribute. This should be an array listing all the other directions.

```javascript
  west:Exit("cargo_bay", {
    msg:"You walk down the narrow stair way to the middle deck.",
    alsoDir:["up"],
  }),
```

The added directions will be added as scenery. This means that it will not appear on the compass rose (if it did, the user might conclude they were two different directions). In the example above, the user can type WEST or UP, but only W will be on the compass rose.

## Exit attributes on the room

If an attribute can change during play, it should be on the room, rather than the exit. There are two built-in

### exit_locked_[dir]

Set to `true` to have the exit in that direction locked.

```javascript
createRoom("practice_room", {
  desc:'A large room with straw scattered across the floor. The only exit is west',
  west:new Exit('great_hall'),
  south:new Exit('cupboard'),
  exit_locked_south:true,
})
```

You can add a custom locked message like this:

```javascript
createRoom("practice_room", {
  desc:'A large room with straw scattered across the floor. The only exit is west',
  west:new Exit('great_hall'),
  south:new Exit('cupboard', {
    lockedmsg:"It seems to be locked."
  }),
  exit_locked_south:true,
})
```


### exit_hidden_[dir]

Use to set an exit to be hidden. Works just like exit_locked_[dir].


## Exit utility functions

### `getExitObject()`

Gets the object from `lang.exit_list` for this direction. This can be useful because there is quite a bit of data attached to it.

### `isLocked()`

Returns `true` if the exit is locked. Behind the scenes, locked and hidden use attributes on the room (`'exit_locked_' + dir` and `'exit_hidden_' + dir`) to ensure the state is saved, and this function is a convenient way to access that.

### `setLock(locked)`

Locks the exit - see `isLocked`.

### `isHidden()`

Returns `true` if hidden - see `isLocked`.

### `setHide(hidden)`

Hides the exit - see `isLocked`.

### `nice()`

Returns a string as it might be said in a sentence, eg "the north" (such as "Lara enters from _the north_").

### `reverse()`

Returns the opposite direction as a string, eg "south" if this exit goes north.

