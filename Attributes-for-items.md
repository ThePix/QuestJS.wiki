This lists the attributes you might want to add or modify for items in your game. Several are functions; I am wanting to pass responsibility for decisions to the item, so, for example, the container can decide if it is blocking access to its contents (which by default depends on the "closed" attribute, but can be modified for your container).

_Note 1:_ Attributes will only be saved if they are string, number, Boolean, string array or number array. Functions, other arrays and objects will not be saved.

_Note 2:_ Attributes should not be  deleted or set to `undefined` or `null`, as they will not get saved in that state.

# Names

There are a surprising number of attributes just to give an item a name! The only one you _must_ provide is "name", and that is usually enough. However, using the others where required will make your game far more slick, as Quest will know how to properly refer to the object.

When you refer to an object in text the user will see, you should be using the `lang.getName` function - or better, use a [text processor directive](https://github.com/ThePix/QuestJS/wiki/The-Text-Processor#nm-and-nms) - as again this will allow Quest to decide exactly how to modify the name.

For full details on attributes related to names, go [here](https://github.com/ThePix/QuestJS/wiki/Naming-Items-and-Rooms).


# Location attributes

These are attributes involving in defining where the item is. Note that "loc" (short for location) is always a string, the _name_ of the location, not the object that is the location. To change a location, use `moveChar` for the player or an NPC and for items it is usually best to use the `moveToFrom` method described below, though if you know for certain what the item is and that it has a "loc" attribute, and you do not want events getting triggered, it should be safe to set "loc".

### `loc`

Used by the default `isAtLoc` to determine where the item is. You cannot rely on setting this to work for all items, as some (for example COUNTABLE items) will ignore it.

_Only use this attribute to determine an item's location when you are certain it will exist for that specific item._

### `isAtLoc(location_name, situation)`

_This is the definitive source for where an item is - this is how Quest ultimately decides where things are._

Is this object at the given location? By default, this returns `true` if the given location matches the "loc" attribute (which must be the name of the location, not the location itself), but you can override this to give ultimate control on where an item is. If it always returns `true`, an item will be everywhere. In this example, the door is in two rooms (and note, has no "loc" attribute):

```javascript
createItem("garage_door", OPENABLE(false), LOCKED_WITH("garage_key"), {
  examine: "The door to the garage.",
  alias: "garage door",
  isAtLoc:function(room_name) {
    return (room_name == "kitchen" || room_name == "garage")
  }
});
```

For an item that is everywhere, check if the location is actually a location (so it does not appear in the player inventory or containers):

```javascript
createItem("walls", {
  examine:"They're walls, what are you expecting?", 
  regex:/^wall$/,
  isAtLoc:function(location_name) { return w[room_name].room },
});
```

In fact, for walls you will probably want to flag it as scenery, and in that case your "isAtLoc" function needs to also take account of the situation - the walls are there if the user does EXAMINE WALL, but not if the user does LOOK. The best way to do that is to use "complexIsAtLoc", which will handle the complexities of the situation behind the scenes, and is discussed in the next section.

Let us look at the situation attribute in more detail.

If the parser is asking if the item is there, situation will be `world.PARSER`. If it is the LOOK command, or the equivalent, then situation will be `world.LOOK`. A scenery object would return `true` for the former, but not the latter. If the information has been requested by the inventories in the side pane, the value will be `world.SIDE_PANE`. If the situation is `world.ALL`, then the item should just be there (this is used to determine if a container holds the item or an NPC has it).

This example is for a component, which should be present for the parser so the player can interact with it, but not otherwise, as it will be listed as the whole item.

```javascript
  isAtLoc:function(loc, situation) {
    if (situation !== world.PARSER) return false
    const container = w[this.loc]
    return container.isAtLoc(loc)
  },
```

_It is god to glag an item as "scenery" even if you have an "isAtLoc" function, as the parser will check that when the player does ALL. Its flagged as scenery will be excluded from the list in that case._

### `simpleIsAtLoc(loc)`

If it exists, the default "isAtLoc" will use "simpleIsAtLoc" to determine the item's location. The "isAtLoc" function can worry about the "situation", while "complexIsAtLoc" worries about the location side. In the example below, the item is present in every room, but flagged as scenery.

```javascript
createItem("walls", {
  examine:"They're walls, what are you expecting?", 
  regex:/^wall$/,
  scenery:true,
  simpleIsAtLoc:function(room_name) { return w[room_name].room; },
});
```

In these two examples, the sky will be in any room flagged at an "exteriorRoom" and sand in any room that starts "beach"; again both are scenery.

```javascript
createItem("sky", { 
  simpleIsAtLoc:function(room_name) {
    return w[room_name].exteriorRoom
  },
  scenery:true,
  examine:"The sky is blue; no clouds in sight.",
});


createItem("sand", { 
  simpleIsAtLoc:function(room_name) {
    return /^beach/.test(room_name)
  },
  scenery:true,
  examine:"The sand is almost white.",
});
```


This example checks if the item is in any room in a list.

```
createItem("tamarind_pod", {
  locList:['greenhouse_catwalk_west', 'greenhouse_west'],
  simpleIsAtLoc:function(room_name) { return this.locList.includes(room_name) },
  scenery:true,
  examine:'The pods are pale brown, knobbly and about as long as your hand. And out of reach.',
})
```

Note that this will only work if the item uses the default "isAtLoc" function. It will not be used for items using COMPONENT, ROPE, TRANSIT_BUTTON, COUNTABLE, CHARACTER, PLAYER or NPC templates.


### `countAtLoc(loc)`

For a COUNTABLE item, returns the number at the given location. Otherwise returns 1 if the item is there, 0 otherwise.


### `moveToFrom(fromLoc, toLoc, count)`

Use this to move an item. This will ensure items that do not use the "loc" attribute get moved properly. The "toLoc" and "count" parameters are optional, and probably only useful for COUNTABLE items ("toLoc" will get set to the items currently location if not set, so should be supplied for items that do not use "loc").

If fromLoc is the same as toLoc, nothing happens (i.e., the three event functions below will not get called).

For the player, use the `world.setRoom` function, as that also takes a direction, allowing the system to inform the user what the character is doing, among other things. For NPCs, there is also `moveWithDescription`.

_If you have an item with a custom "isAtLoc" or "complexIsAtLoc" you will need to give it a custom "moveToFrom" if the item can be moved._

### `moveChar(roomName, dir)`

Moves the given character (which could be the player) to the given location. Characters are different to items for a number of reasons. If a hat is moving, it is because something else is doing it, and we can rely on that thing to tell the user about it. NPCs move on their own, so we may want to tell the user about, they may have followers, they might be carry an item that does something special when moved, etc.

If the `dir` paramter is omitted, this is done silent - the user will not be given any messages about it.

### `onMove(fromLoc, toLoc)`

If an item has this function (but not a character), it will be called after the item is moved.

Note that if this function uses `moveToFrom` to subsequently move the item, you could end up in an endless loop! You will need to use "loc" and some care in that situation.

### `itemTaken(item, count)`, `itemDropped(item, count)`

These are attributes of the location (or container or character), and will be triggered when an item goes from it or arrives at it - as long as `moveToFrom` has been used. This means you can have a container or room respond when an item is put there or is taken away.

### `previousLoc`

Stores the previous location for the player and NPCs (as long as they are moved using `world.setRoom`). Note that by default this will initially be `undefined`, so if you use this, you need to either check that or set an inital value in the `createItem` call..

This could be useful for a lift system. When the player enters the lift, you want to know what floor she is currently on, which you can get from what the `previousLoc` value. If the game starts in the lift, you might want to set `previousLoc` to "lobby", say, to have the lift start the game on that floor.


# Other

### `scenery`

Just as with Quest 5, setting this to true makes the object scenery, so it will not appear in a room description (say when the user does LOOK), but the player can still interact with it.

If the player picks up an item, this attribute will automatically be set to false.

It can be a good idea to check the value of this attribute in a room description via the text processor, so the item only gets mentioned when the attribute is true. When the player picks it up, `scenery` is set to false, and the room description no longer says it is there.

```
The shed is disappointingly empty{if:flashlight:scenery:, apart from a torch in the far corner}.
```

By default, items flagged as scenery do not appear in the lists in the side panes. However, setting `settings.showSceneryInSidePanes` to `true` will change that; items will still not appear in the list for rooms, but will appear in the side panes. This is important if you have no command line in your game.

### `examine`

This can be a string or a function, and will be used when an item is looked at.

If this is a function, it can be given two parameters. The first is a Boolean that will be true if this is one of several objects being examined. To allow for that, you should prefix the output with `prefix(item, isMultiple)`, for example like this:

```javascript
  examine:function(isMultiple) {
    msg(prefix(item, isMultiple) + "A funny-looking thing.")
  }
```

If it is a long description that makes clear what the object is, you may consider that to be unnecessary.

The second parameter is the character doing the examining. By default that will only ever be the player, so generally this can be ignored, as in the example above.

The function should return `true` to indicate the action was successful.

Some templates (such as ROPE) use `examineAddendum()` to automatically append the state of the rope to the description - but only if it is a string. You can add it to your own function like this:

```javascript
  examine:function(isMultiple) {
    msg(prefix(this, isMultiple) + "The rope is about 40' long." + this.examineAddendum())
    return true
  },
```

### `parsePriority`

If the parser cannot decide if the user is referring to a number of different items, the disambiguation menu is displayed. Sometimes we can guess in advance, and you can use this attribute to encourage or discourage the parser to pick this item when decided what the user is referring to. Use a positive value to have the parser tend towards this item (perhaps 10) and a negative to indicate it should tend not to (say -10).

### `excludeFromAll`

If the user does GET ALL, any item with `excludeFromAll` set to true will be skipped. This is set by default for NPCs and items flagged as scenery


### `takeable`, `player`, `room`, `wearable`, `countable`, etc.

Most templates set a Boolean flag, so items can be identified as that type. Should not be changed!

### `lightSource()`

A function, defaults to LIGHT_FULL for rooms and LIGHT_NONE for items.

### `icon()`

Returns the file name of the item's icon. As this is a function, the name returned could depend on the item state, for example, whether a container is open or closed.

# Notes

### When an item is created

You can use `settings.itemCreateFunc` to do something each time an item is created. You could use this to set an attribute on every item, in the example the zone is set to the current value of the global variable 'zone'. You could include a counter too.

```
settings.itemCreateFunc = function(o) {
  o.zone = zone
}
```