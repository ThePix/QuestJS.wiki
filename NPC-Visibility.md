In the simplest cases, if the NPC is in the same location as the player, the player can see what he is doing, and if not she cannot. But there are situations where that is not the case, where the player is in one location, and the NPC in another, but the player can still see him.

Quest uses a function attribute on the NPC called "insight" to determine if the player can see him. You can add your own to an NPC to do this how you like. This trivial example will have the NPC visible wherever he is.

```javascript
  res.inSight = function(room) {
    return true
  }
```

Usually the built-in version will work fine, and you just need to set up the _location_ so it will work properly. You need to do this for the location the NPC is in, rather than the player - though usually that means doing both, as if the player can see the NPC from one location to the other, she will also be able to see him when their positions are reversed.

To make NPCs visible in a location, you need to give the location a "visibleFrom" attribute. This can be an array  or a function.

#### Using an array

The array should be a list of locations it can be seen from. This example just has one, but it can be as many as you like. You can also set a string attribute "visibleFromPrefix", and this will be prepended to the description of what the NPC is doing. The same string will be used for all the locations in the array.

```javascript
createRoom("garden", {
  desc:"Very overgrown. The garden opens onto a road to the west, whilst the conservatory is east. There is a hook on the wall.",
  east:new Exit("conservatory"),
  visibleFrom:["dining_room"],
  visibleFromPrefix:"Through the window you can see",
})
```


#### Using a function

The function is more flexible, but more complicated. It should return `false` if the NPC cannot be seen, and either `true` or a string if he can. The string will be prepended if available.



