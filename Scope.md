Determining what item should be listed when is very complicated once you have a sophisticated world-model. Some issues are:

* A room within a room (for example, stood on a chair, inside a cage, in a room)
* An item that is in more than one room
* Items in containers that could be open or closed, transparent or opaque, or inside another container
* Items held or worn by NPCs
* Items that can or cannot be found when it is dark
* Items considered scenery
* Some instances of a countable could be in a container, whilst others are in another room and still more are held.

My first attempt at this involved iterating through every object, and for each object is turn, iterating through everything to see if it was accessible. For 100 objects, that would be 10,000 tests, which might be done four or five times a command. I have now abandoned that for a system that involves storing a snapshot of the scope at a moment in time. This has a very real risk that it could expire if not updated when the world changes. However, tests are now running at about 2.8 ms each, rather than about 4.2 ms.

Call `game.update()` to ensure scope is up-to-date (after moving the player or an item, changing lighting, opening/closing, etc.

### Methods on items

`getContents()` will return the child objects of a room, container, surface or NPC (items that return `true` for `isAtLoc`, and are visible (including scenery).

`isAtloc(loc)` will return true if the object is at the named location. This can be modified for items in odd situations. The background object returns true because it is everywhere, a component returns true if its parent is here.

`canReachThrough()` will return true if you can access the contents (the contain is open, or whatever)

`canSeeThrough()` will return true if you can access the contents (the contain is open, or whatever)

`scopeSnapshot(visible)` sets the scope snapshot for this and its contents


### Scope functions

There is a single scope function (to rule them all!). It takes a function parameter and optional dictionary, and it is there that we determine what we are listing. Here are a couple of simple examples:
```
const l = scope(isReachable);
const l = scope(isVisible);
```
In this example the JavaSAcript function `filter` is then used to further refine the list, in this case removing objects that are NPCs:
```
const listOfOjects = scope(isHereListed).filter(function(el) { return !el.npc; });
```
Here are two examples that use the dictionary of options. The first to get clothing worn by a specific NPC, the second for items inside the specific container.
```
const clothing = scope(isWornBy, {npc:this})
const l = scope(isInside, {container:this});
```

### How Does `scopeSnapshot` work?

The scope revolves around two attributes, scopeStatus and scopeStatusForRoom, so the first thing scopeSnapshot does is delete these for all objects.

Next we find the highest level room the player is in and is reachable (so if the player is in a barred cage, in a lab, the lab is reachable too). Each room has scopeStatusForRoom flagged as REACHABLE. We then call scopeSnapshot on the room object, with `false` to set the reachable objects.

Then we do the same thing again for visible, rather than reachable, and call scopeSnapshot on the highest room object, with `true`.

The `scopeSnapshot` function takes a boolean, `true` if we are checking visible, `false` for reachable. It firstly checks to see if scopeStatus is already set - if it is, this object has already been done, so nothing more happens. If not, this object is set to be visible or reachable.

If this is a container or has componentsd, then we need to check though them, and the rest of the function does that, calling `scopeSnapshot` for any contained objects as appropriate.


