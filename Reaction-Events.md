A reaction event is an event that happens in reaction to something else. The player drops an item, and that causes it to smash, or causes an NPC to appear or whatever.

Often we want to check before hand if we want to stop the action altogether, and we otherwise want to react after the event.


### When a character moves to a different location

When the player goes to a different location various scripts on the location he enters can fire: `beforeEnter()`, `beforeFirstEnter()`, `afterEnter()`, `afterFirstEnter()`. In addition, the `onExit()` script on the room he just left can trigger too.


It may be you want to check what happens when an item is carried to another room. An example of this is the ROPE template, if the rope is tied to something in one room, the player will not be able to move that far away from there. Characters, including the player, have a "onGoCheckList" attribute and a "onGoActionList" attribute. Both are string arrays - a list of objects that are interested in these events. Before a character moves, the "onGoCheck" function of every object listed in "onGoCheckList" will be run and if any return `false` (or fail to return anything!) will stop the move happening.

This example uses the movement to trigger something, illustrating the technique.

```
createItem("shakespeare_book", {
  loc:"school_bag",
  onGoAction:function() {
    // ...
  },
})
w.player.onGoActionList.push('shakespeare_book')
```

After the character moves, the "onGoAction" function of every object listed in "onGoActionList" will be run.

Note that items can only be added to the lists after both the item and the character have been created. Also note you cannot use `game.player` to refer to the player, you need to do it by name, as above.

Do not use `world.setRoom` to move the character in either of these functions (moving other characters should be fine as long as that does not then cause the original character to move).


### When at item is moved

The `onMove(toLoc, fromLoc, end)` function on the item will be called (`end` is used for ropes), `itemTaken(this, end)` will be called for the location it went from and `itemDropped(this, end)` for the location it went to (useful for reacting to things going into and out of containers).

For a garment, `afterWear(char)` and `afterRemove(char)` are called when a garment is taken on and off.