Determining what item should be listed when is very complicated once you have a sophisticated world-model. Some issues are:

* A room within a room (for example, stood on a chair, in the dining room)
* An item that is in more than one room
* Items in containers that could be open or closed, transparent or opaque, or inside another container
* Items held or worn by NPCs
* Items that can or cannot be found when it is dark
* Items considered scenery


### Methods on items

getContents() will return the child objects of a container, surface or NPC.

isAtloc(loc) will return true if the object is at the named location. This can be modified for items in odd situations. The background object returns true because it is everywhere, a component returns true if its parent is here.

isAt(loc, fns, options) uses `isAtLoc`, but also applies all the filters listed in `fns`.

isReachable(), isVisible(), isObvious() all use `isat` with specific parameters.


### Filters

The filters start "if", and only allow objects where it is true, so `ifNotScenery` only allows items that are not scenery. These can be combined for the fns parameter of `isAt()`

### Scope functions

The scope functions start "is", and most use the `isAt()` method.