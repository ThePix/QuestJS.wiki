# CONTAINER

The CONTAINER template should be sent a Boolean, indicating if it can be opened and closed. A container that can be opened defaults to starting closed. A container that cannot be opened and closed defaults to being open.

Here is an example of a container that can be picked up, and starts the game open.

```javascript
createItem("jewellery_box", TAKEABLE(), CONTAINER(true), { 
  loc:"glass_cabinet",
  examine:"A nice box.",  
  closed:false,
});
```

To make a container locked, you can use the LOCK_WITH template, discussed [here](https://github.com/ThePix/QuestJS/wiki/Template:-OPENABLE,-LOCKED_WITH,-LOCKED_DOOR-and-KEY).


### `container`, `closed`, `locked`, `transparent`, `openable`

Boolean flags with obvious meanings. Note using "closed" instead of "isopen" as in Quest 5 so we can still use "open" and "close" as verbs.


### `canReachThrough()`, `canSeeThrough()`

Functions return Booleans. Rather than checking the state of the Boolean flags above, it is better practice to use these to determine whether the contents can be see or reached.


### `getContents()`

Gets the contents of the container, an array of items.


### `listContents()`

Gets the contents of the container as a single string.


### `testKeys(char, toLock)`

Checks if the given character has the key (or keys) required to open this container. The "toLock" parameter should be `true` if the item is to be locked, `false` otherwise.

### `testDropInRestrictions(char, multiple, object, count)`

Checks if the container will allow the given character to put the given object in it. If not, it should give a message and return `false`.

### See also...

Containers use the OPENABLE template to handle opening/closing; more details [here](https://github.com/ThePix/QuestJS/wiki/Template:-OPENABLE).


# SURFACE

A surface (an object things can be put on, such as a table) is similar to a container that cannot be closed. The `getContents()` and `listContents()` functions work as they do for containers.

Surfaces are very easy to set up, as this example shows.

```javascript
createItem("big_kitchen_table",  SURFACE(), {
  loc:"kitchen",
  examine: "A Formica table.",
});
```

# Reacting to what the player does

Both containers and surfaces can react to items going in or out. This is discussed under the TAKEABLE template, [here](https://github.com/ThePix/QuestJS/wiki/Template:-TAKEABLE#events).

# A note about recursion

By recursion, I mean putting one container inside another, when the second container is already insider the first. Suppose we have a box, and inside the box there is a bag. How do we handle:

> PUT BOX IN BAG

Containers and surfaces have a "testRecurision" function that will check for this. Note that it relies on a container having a "loc" property set for any container or surface. This means that a container that straddles two rooms may have issues, and you may need to modify its "testRecurision" function to take account of that.


# Reacting to items going in and out

Use `afterItemDroppedHere(item, count)` and `afterItemTakenFrom(item, count)` to have a container or surface react to an item being put in/on or take out/off.

```
  afterItemDroppedHere:function(item) {
    if (w.control_rod.loc === this.name) {
      msg("The reactor starts to glow with a blue light, and you can hear it is now buzzing.")
      w.reactor_room.reactorRunning = true
    }
  },
```