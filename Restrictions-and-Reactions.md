Quest 6 gives authors all the common features of a text adventure built-in, but inevitably authors will want to tweak these to do somethng different, to make their game different. A broad approach to doing that is with restrictions and reactions.

Restrictions prevent the player doing something. A hat cannot be picked up because it is nailed to the floor, or a belt cannot be removed because it is cursed.

Reactions occur when the player does something. The alarm goes off as the player enters the room, or the crowd gasp in astonishment when the sword is picked up.


### Restrictions when a Character Moves

To restrict how a specific character moves, give it a "testMoveRestrictions" function (with the exit as a parameter); this is checked as long as the exit does not have a custom "use" function (if it does, you should include a check for this, to ensure it works the same).

To restrict a specific exit, give it a custom "simpleUse" function.


### Reactions when a Character Moves

When the _player_ goes to a different location various scripts on the location he enters can fire: `beforeEnter()`, `beforeFirstEnter()`, `afterEnter()`, `afterFirstEnter()`. In addition, the `onExit()` script on the room he just left can trigger too.

You could also use a custom "simpleUse" function to trigger when a specific exit is used.

It may be you want to check what happens when an item is carried to another room. An example of this is the ROPE template, if the rope is tied to something in one room, the player will not be able to move that far away from there. Characters, including the player, have a "testCarryRestrictionsList" attribute and a "afterCarryList" attribute. Both are string arrays - a list of objects that are interested in these events. Before a character moves, the "testCarryRestrictions" function of every object listed in "testCarryRestrictionsList" will be run and if any return `false` (or fail to return anything!) will stop the move happening.

This example uses the movement to trigger something, illustrating the technique.

```
createItem("shakespeare_book", {
  loc:"school_bag",
  afterCarry:function() {
    // ...
  },
})
w.player.afterCarryList.push('shakespeare_book')
```

After the character moves, the "afterCarry" function of every object listed in "afterCarryList" will be run.

The parameters are character, destination name, direction for both "testCarryRestrictions" and "afterCarry".

Note that items can only be added to the lists after both the item and the character have been created. Also note you cannot use `game.player` to refer to the player, you need to do it by name, as above.

Do not use `world.setRoom` to move the character in either of these functions (moving other characters should be fine as long as that does not then cause the original character to move).


### Restrictions when an item is moved

There are a number of attributes you can set that will stop the player moving an item, depending on the verb. The table shows what in available, the "On" column indicates which item this should be an attribute of. The function will be sent the character doing the action, a Boolean indicating if multiple and, if the attribute is not on the item, the item.

Function|On|Extra parameters
---|---|--
testTakeRestrictions|item|count
testDropRestrictions|item|container, count
testWearRestrictions|item|
testRemoveRestrictions|item|
testGiveRestrictions|npc|object
testDropInRestrictions|location or container|object
testTakeOutRestrictions|location or container|object

Here is an example that will stop the player dropping anything in this location.

```
  testDropInRestrictions:function() {
    return falsemsg("It occurs to you that anything you drop here will be lost forever.")
  },
```

### Reactions when an item is moved

The `afterMove(toLoc, fromLoc, end)` function on the item will be called (`end` is used for ropes), `afterItemTakenFrom(this, end)` will be called for the location it went from and `afterItemDroppedHere(this, end)` for the location it went to (useful for reacting to things going into and out of containers).

For a garment, `afterWear(char)` and `afterRemove(char)` are called when a garment is taken on and off.

This example might be for a tree location. Anything dropped it will end up on the path below.

```
  afterItemDroppedHere:function(item) { item.loc = 'woodland path' }
```

### Restrictions and Reactions when an Item is Carried

This is specifically when an item is held, and the character holding the item moves. It is a bit more complicated, because one character could be holding several item, so we have to register the item with the character. In fact there are two lists, "testCarryRestrictionsList" and "afterCarryList". The first is for restricting and the second for reacting. Note that both are arrays of strings; they need the name of the object, not the object to ensure they are saved properly.

When the character tries to go to another room, all the items listed in "testCarryRestrictionsList" have their "testCarryRestrictions" function run (sent the character as a parameter). If any return false, the character will be stopped from moving.

If the move is successful, all the items listed in "afterCarryList" have their "afterCarry" function run (sent the character as a parameter).

Here is an example; a reel of wire attached at one end. We want to check there is enough wire left to allow us to move to the next room, and to give a message about the wire being fed out or wound up.

The "afterMove" is triggered when the item is picked up, and is used to add the item to the two lists. This example actually takes a simplistic approach, and once the item is picked up the first time, it stays on the lists forever. This means that the first thing the two functions need to do is check if the item is actually being held, and if not, just stop.

```
createItem("reel_of_wire", TAKEABLE(), {
  loc:"alchemy_lab",
  length:5,
  locs:[],
  afterMove:function() {
    if (!this.moved) {
      this.moved = true
      game.player.testCarryRestrictionsList.push(this.name)
      game.player.afterCarryList.push(this.name)
    }
  },
  testCarryRestrictions:function(char, dest) {
    if (this.loc !== game.player.name && this.loc !== 'school_bag') return true
    if (this.locs.length < this.length) return true // just in one room
    if (this.locs[0] === dest) return true // heading back where we came from
    msg("The reel of wire is not long enough, you cannot go any further while carrying it.")
    return false
  },
  afterCarry:function(char) {
    if (this.loc !== game.player.name && this.loc !== 'school_bag') return true
    if (this.locs[0] === game.player.loc) {
      msg("You wind the wire back onto the spindle.")
      this.locs.shift()
    }
    else {
      msg("The wire trails behind as you unwind the spindle.")
      this.locs.unshift(game.player.previousLoc)
    }
  },
})
```

