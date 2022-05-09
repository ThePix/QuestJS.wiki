The compass has been a part of parser-based games since the very first game, and there is a very good reason for that - it works. Pretty much everyone knows how north and south work, it is much less complicated to implement that a system that depends on which way the player is facing. However, it does not feel that natural. It is rare that a novel will mention a compass direction.

One possible alternative is to offer the user a list of destinations. Instead of clicking on the compass rose, the user selects a destination from a list.

This is pretty easy to do. 

### The Sidepane

All of this needs to go in settings.js; if you are not using the side pane, you can skip it.

```javascript
settings.compassPane = false

settings.setup = function() {
  createAdditionalPane(2, "Go to", 'directions', function() {
    let html = ''
    if (!currentLocation.dests) return html

    for (const ex of currentLocation.dests) {
      const dest = w[ex.name]
      html += '<div style="margin-bottom: 10px;"><p class="item" onclick="runCmd(\'go to ' + dest.alias.toLowerCase() + '\')">' + dest.headingAlias + '</p></div>'
    }
    return html
  })
}


settings.roomCreateFunc = function(o) {
  if (o.dests) {
    for (const ex of o.dests) {
      ex.origin = o
      ex.dir = 'to ' + (o.dirAlias ? o.dirAlias : o.alias)
    }
  }
}
```

The first line just turns off the existing compass. The next bit adds a new pane, with the `createAdditionalPane` function, which is discussed [here](https://github.com/ThePix/QuestJS/wiki/Additional-Side-Pane), and includes a special function that authors can add and will be called each turn to update any custom UI elements. The rest is then defining that function.

The `settings.roomCreateFunc` goes through exits after a room is created, and sets its origin (this is done behind the scenes normally).


### The locations

Locations need to be set up differently because we now have a list of destinations, rather than attributes taking their name from compass points. Thus, we have a "dests" attribute - an array of Exit objects.

This example has three possible destinations one of which has extra attributes - just like a normal exit.

```javascript
createRoom("kitchen", {
  desc:'A clean room, a clock hanging on the wall. There is a sink in the corner.',
  dirAlias:'the kitchen',
  dests:[
    new Exit("garage"),
    new Exit("lounge"),
    new Exit('basement', {
      isHidden:function() { return w.trapdoor.closed; },
    }),    
  ],
  afterFirstEnter:function() {
    msg("A fresh smell here!");
  },
})
```

There is also a "dirAlias" attribute. This will be used when the game says the player is going somewhere. We want it to say the player is going to "the kitchen".

Quest sets the "dir" and "origin" attributes of exits automatically, but because our exits are in an unexpected place, we will need to do that. However, we can still get Quest to do most of the work, by adding this to settings.js.

This will be run after a location is created, and will now automatically set the attributes for all our exits.

```
settings.roomCreateFunc = function(o) {
  if (o.dests) {
    for (const ex of o.dests) {
      ex.origin = o
      ex.dir = 'to ' + (o.dirAlias ? o.dirAlias : o.alias)
    }
  }
}
```

### The command

All of this needs to go in code.js. Even if you are not using the text input, you still need it, as the side pane uses it.

```javascript
parser.isRoom =function(o) { return o.room }

commands.unshift(new Cmd('GoTo', {
  npcCmd:true,
  regex:/^(?:go to|go) (.+)$/,
  objects:[
    {scope:parser.isRoom, extendedScope: true}
  ],
  script:function(objects) {
    const room = objects[0][0]
    if (room === currentLocation) return failedmsg("As if by magic, you are suddenly... where you already were.")
    if (!room.room) return failedmsg("{pv:item:be:true} not a destination.", {item:room})
    for (const ex of currentLocation.dests) {
      log(ex.name)
      if (room.name === ex.name) {
        return ex.use(player, ex) ? world.SUCCESS : world.FAILED
      }
    }
    return failedmsg("{pv:item:be:true} not a destination you can get to from here.", {item:room})
  },
}))
```
