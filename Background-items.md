The world is full of stuff no one really gives a hoot about, but some jerk is sure to try to examine it anyway. Someone, sometime will try to EXAMINE WALL or LOOK AT SKY. Ideally, you game will handle this gracefully.

One way to do that is to create some generic items. As a lot of the code will be the same for all, it is convenient to create a template first, to go in code.js.

```javascript
const BACKGROUND_ITEM = function() {
  return {
    scenery:true,
    parserPriority:-15,
    isLocatedAt:function(loc, situation) {
      const room = w[loc]
      if (!room.locationType) return false
      if (w[loc + '_' + this.alias]) return false
      if (locationTypes[room.locationType][this.alias]) return true
      return false
    },
    examine:function() {
      const room = w[player.loc]
      if (typeof room['examine_' + this.alias] === 'function') {
        room['examine_' + this.alias]()
      }
      else if (typeof room['examine_' + this.alias] === 'string') {
        msg(room['examine_' + this.alias])
      }
      else {
        msg(zones[room.zone][this.alias])
      }
    }  
  }  
}
```

This will handle whether the item is there and the basics of what happens when it is examined.

The "isLocatedAt" function uses a location's "locationType". This allows you to have different responses in different areas. Examining the wall of the cave will be quite different to the castle, and if the location is a field there should be no wall there at all.

The items are then very simple - all the work is done elsewhere!

```javascript
createItem("generic_wall", BACKGROUND_ITEM(), {
  alias:"walls",
})

createItem("generic_floor", BACKGROUND_ITEM(), {
  alias:"floor",
  synonyms:["ground"],
})
```

Now we need to set up the location types. This is fairly simple, but does require some typing. The more location types and the more generic items, the longer this will be. Clearly you need to tailor to your game.

```javascript
locationTypes = [
  castle:{
    smell:'The room does not smell good; there is a definitely odour of dung.',
    floor:"The floor is rough wood.",
    walls:"The walls are all rough-cut stone.",
  },
  castle:{
    smell:'The air in the cave smells stale.',
    floor:"The sides of the cave are smooth and damp.",
    walls:"The ground is uneven, and strewn with rocks.",
  },
  outside:{
    smell:'The air is fresh!',
  }
]
```

Note that you should use the item alias, rather than the name.

Each location will now need a "locationType" - a string that matches one of the types listed above.

```javascript
  locationType:'castle',
```

Sometimes there will be something distinctive about the generic item. No problem, you can override the default by adding an attribute to the location, prefixing "examine_" to the alias of the item. You can set it to a string or function.

```javascript
  examine_floor:"The floor is packed earth; there are patches that look darker, where something might have been spilt perhaps.",
```

Generic items have the "parserPriority" set low, so you can have specific instances of the item in the location. If there is a strange wall in one location, create an item as normal. When the player does EXAMINE WALL, your special item will take priority, and the generic wall will be ignored. This is useful if there are further commands the player might want to do on the item.

You can also tie the SMELL and LISTEN commands into this system, so all rooms of the same type default to the same smell or sound.

```javascript
findCmd('Smell').script = function(options) {
  if (currentLocation.smell) {
    printOrRun(player, currentLocation, "smell");
  }
  else if (currentLocation.locationType) {
    msg(locationTypes[currentLocation.locationType].smell)
  }
  else {
    msg(lang.no_smell, options)
  }
  return world.SUCCESS;
}
```