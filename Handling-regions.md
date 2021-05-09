A region in this context is a collection of locations that have some basic similarity. One region could be a cave system, while another is a swamp and a third is a castle. Features of a region tend to be the same, so sounds and smells default to the same, and there may be some identical background items too.

There is no built-in support for regions, as there are so many ways you may want to handle it. This documents one possible way.

I suggest splitting your game up into different files, with one file per region. However, we will start with settings.js. The `settings.roomCreateFunc` function will be run every time a room is created. It is sent the name of the room and an array of dictionaries that will be used to set all the attributes. We can add our own that just sets the "zone" attribute to the current value of the `zone` global variable.

```javascript
settings.roomCreateFunc = function(args) {
  args.push({zone:zone})
}
```

Now we go to code.js, which should be loaded before all your region files. In there we want to set up a dictionary to hold the region information - we will add to that in each file - plus that `zone` variable.

```javascript
const zones = {}
let zone
```

We also want a new template to handle generic objects; things like walls and sky that are the same across the region, and the user might decide to look at.

```javascript
const GENERIC = function() {
  return {
    scenery:true,
    isAtLoc:function(loc, situation) {
      if (situation !== world.PARSER) return false
      const room = w[loc]
      if (!room.zone) return false
      if (zones[room.zone][this.alias]) return true
      return false
    },
    examine:function() {
      const room = w[game.player.loc]
      if (room['examine_' + this.alias]) {
        room['examine_' + this.alias]()
      }
      else {
        msg(zones[room.zone][this.alias])
      }
    }  
  }  
}
```

Note: It is worth setting these to scenery despite the custom `isAtLoc` to stop them being including in GET ALL.

Then we can create some generic items. You may need to add more for your game, but there really is very little to them.

```javascript
createItem("generic_wall", GENERIC(), {
  alias:"walls",
})

createItem("generic_floor", GENERIC(), {
  alias:"floor",
})

createItem("generic_ceiling", GENERIC(), {
  alias:"ceiling",
})
```

The way these will work for walls, say, is Quest will check if the location has an "examine_walls" function, and run that if it does. If not it will use the general text for all walls in this zone. If there is no such text, it will say there are no walls here.

We also need to modify the SMELL and LISTEN commands:

```javascript
findCmd('Smell').script = function() {
  if (game.room.onSmell) {
    printOrRun(game.player, game.room, "onSmell");
  }
  else {
    msg(zones[game.room.zone].smell)
  }
  return world.SUCCESS;
}

findCmd('Listen').script = function() {
  if (game.room.onListen) {
    printOrRun(game.player, game.room, "onListen");
  }
  else {
    msg(zones[game.room.zone].listen)
  }
  return world.SUCCESS;
}
```

Now we go to the region files. At the start of each file, set the `zone` variable, then set the general attributes for the region. Here is an example; if the region has no walls, for example, just omit that.

```javascript
zone = 'castle'
zones.castle = {
  smell:'There is a faint musty smell, with just a hint of polish.',
  listen:'It is eerily quiet...',
  floor:"The floor is wooden, and well-polished.",
  walls:"The walls are all paneled in wood.",
  ceiling:"The ceiling is white, with simple decorations along each side.",
})
```

Now for every room in this region, the "zone" attribute will get set to "castle", and it will then get all these default values. For rooms that are different, do something like this:

```javascript
createRoom("solar", {
  onSmell:function() {
    msg("The room smells of expensive perfume. A lot it, like someone is trying to cover something up.")
  },
  examine_walls:function() {
    msg("The walls are hung with fine tapestries.")
  },
}
```