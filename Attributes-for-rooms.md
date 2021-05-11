_Note 1:_ Attributes will only be saved if they are string, number, Boolean, string array or number array. Functions, other arrays and objects will not be saved.

_Note 2:_ Attributes should not be  deleted or set to `undefined` or `null`, as they will not get saved in that state.

For attributes on exits, go [here](https://github.com/ThePix/QuestJS/wiki/Attributes-for-exits).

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

# Notes

### When a location is created

You can use `settings.roomCreateFunc` to do something each time a location is created. You could use this to set an attribute on every location, in the example the zone is set to the current value of the global variable 'zone' (eg see [here](https://github.com/ThePix/QuestJS/wiki/Handling-regions)). You could include a counter too.

```
settings.roomCreateFunc = function(o) {
  o.zone = zone
}
```
