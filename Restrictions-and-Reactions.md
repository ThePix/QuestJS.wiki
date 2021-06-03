Quest 6 gives authors all the common features of a text adventure built-in, but inevitably authors will want to tweak these to do somethng different, to make their game different. A broad approach to doing that is with restrictions and reactions.

Restrictions prevent the player doing something. A hat cannot be picked up because it is nailed to the floor, or a belt cannot be removed because it is cursed. Restriction function attributes are of the form `test[Verb]`, such as `testOpen` or `testDropIn`.

Reactions occur when the player does something - and the usder has been told it was successful. The alarm goes off as the player enters the room, or the crowd gasp in astonishment when the sword is picked up. Restriction function attributes are of the form `after[Verb]`, such as `afterClose` or `afterRemove`.


### Restrictions when a Character Moves

To restrict how a specific character, including the player, moves, give her a "testMove" function (with the exit as a parameter); this is checked as long as the exit does not have a custom "use" function - and if it does, you should include a check for this, to ensure it works the same!

To restrict a specific exit, give it a custom "simpleUse" function.


### Reactions when the player moves

When the _player_ goes to a different location various scripts on the location he enters can fire: `beforeEnter()`, `beforeFirstEnter()`, `afterEnter()`, `afterFirstEnter()`. In addition, the `afterExit()` script on the room he just left can trigger too.

You could also use a custom "simpleUse" function to trigger when a specific exit is used.


### Restrictions when an item is manipulated

There are a number of attributes you can set that will stop a character - usually the player - doing something with an item, depending on the verb. The table shows what is available, the "On" column indicates which item this should be an attribute of. The function will be sent the character doing the action, plus a dictionary of further options including a Boolean indicating if this ins one of _multiple_ items the command is handling. Other options are noted.

Function|On|Extra options
---|---|--
testTake|Item|count
testDrop|Item|container, count
testDropIn|Location or container|item
testTakeOut|Location or container|item
testOpen|Item|
testClose|Item|
testWear|Item|
testRemove|Item|
testCarry|Item|exit
testFill|Item|fluid
testEmpty|Item|fluid
testPostureOn|Furniture|posture
testGive|NPC|item
testSwitchOn|Item|
testSwitchOff|Item|

Here is an example that will stop the player dropping anything in this location.

```
  testDropIn:function() {
    return falsemsg("It occurs to you that anything you drop here will be lost forever.")
  },
```

### Reactions when an item is manipulated

There are a similar set of function attributes that get called (if they exist) after the event. Note that a message saying this happened will already have been shown. Again, the function will be sent the character that did it, plus any options.

Function|On|Extra options
---|---|--
afterMove|Item|toLoc, fromLoc, end
afterDropIn|Location or container|item
afterTakeOut|Location or container|item
afterOpen|item|
afterClose|item|
afterWear|Item|
afterRemove|Item|
afterCarry|Item|exit
afterFill|Item|fluid, source
afterEmpty|Item|fluid, sink
afterPostureOn|Furniture|posture
afterLock|Item|
afterUnlock|Item|
afterPress|Item|
afterSwitchOn|Item|
afterSwitchOff|Item|
afterIngest|Item|
afterAttach|Item|item
afterDetach|Item|item


Note that while TAKE and DROP are tested separately, there is a single "afterMove" that handles both, and possibly other scenarios too. There is to "afterGive" as it is assumed this will be handled on an individual basis anyway.

This example might be for a tree location. Anything dropped it will end up on the path below.

```
  afterDropIn:function(item) { item.loc = 'woodland path' }
```

