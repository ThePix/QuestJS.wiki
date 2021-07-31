This is the map from "The House on Highfield Lane".

![map](https://user-images.githubusercontent.com/9852110/127743762-a3ed5c0d-78ab-45f2-98a5-272dc1952ca9.png)

I wanted to create a map that had some weirdness to it, but without being too disorientating. It would be easy to have each and every room randomly connected to other rooms, but would it be fun? How could the player character track which way north is? So instrad the rooms lop around, and do so slightly off from what is expected.

Each location is assigned to a zone, and I arranged them so each zone has its own file. A way to handle zones is described [here](https://github.com/ThePix/QuestJS/wiki/Attributes-for-rooms#when-a-location-is-created), though I modified it, to add a `register` function.

```
const zones = {}
let zone

const register = function(name, data) {
  w.uniform.uniforms[name] = data.uniform
  w.shakespeare_book.names[name] = data.book
  zones[name] = data
  zone = name
}
```

Each file then starts with a call to `register`, which sets `zone` and adds the zone's data to `zones`. That data includes default descriptions for smell and listen, and some generic scenery items. These were set up like this:

```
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

createItem("generic_wall", GENERIC(), {
  alias:"walls",
})

createItem("generic_floor", GENERIC(), {
  alias:"floor",
})
```



[House](The-House-on-Highfield-Lane)