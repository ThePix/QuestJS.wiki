# CONTAINER

The CONTAINER template should be sent a Boolean, indicating if it can be opened and closed. A container that can be opened defaults to starting closed. A container that cannot be opened and closed defaults to being open.

Here is an example of a container that can be picked up, and starts the game open.

```
createItem("jewellery_box", TAKEABLE(), CONTAINER(true), { 
  loc:"glass_cabinet",
  examine:"A nice box.",  
  closed:false,
});
```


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

### `testRestrictions(object, char)`

Checks if the container will allow the given character to put the given object in it. If not, it should give a message and return `false`.


# SURFACE

A surface (an object things can be put on, such as a table) is similar to a container that cannot be closed. The `getContents()` and `listContents()` functions work as they do for containers.

Surfaces are very easy to set up, as this example shows.

```
createItem("big_kitchen_table",  SURFACE(), {
  loc:"kitchen",
  examine: "A Formica table.",
});
```

# OPENABLE

An openable object is like a container, but in the reverse sense of a surface - it can be opened and closed, but cannot hold something. When using the template, it takes a single Boolean, indicating whether it starts open.

The only important attribute is "closed". However, you can override the default open and close messages with your own `openMsg` and `closeMsg` functions.





```
createItem("secret_door", OPENABLE(false), {
  loc:"lab",
  scenery:true,
  examine:'The door blends perfectly with the wall.',
  openMsg:function(isMultiple, char) {
    msg(prefix(this, isMultiple) + "The door silently opens.");
  },
  closeMsg:function(isMultiple, char) {
    msg(prefix(this, isMultiple) + "The door silently closes, and is hardly noticeable.");
  },
});
```

# LOCKED_WITH

You can add the LOCKED_WITH template to a container or openable to have it lockable. The template can be give a string or an array of strings - the names of the key objects. If multiple names are given, the object can be locked by any one of them.

Here is an example of an object that is both openable and locked. The complication here is that - like most doors - it is in two rooms, so the "isAtLoc" function has to return `true` for both.

```
createItem("garage_door", OPENABLE(false), LOCKED_WITH("garage_key"), {
  examine: "The door to the garage.",
  isAtLoc:function(loc) { return (loc == "kitchen" || loc == "garage"); },
});
```

You can give the object a custom "testKeys" function if you have unusual requirements for the keys. This should be sent the character doing the unlocking, and optionally a Boolean indicating if the character is trying to lock the object. It should return `true` if the character has the required keys (or password or whatever).

Here is a simple example that will let anyone lock the door, but it can only be unlocked by a character with the password.

```
    testKeys:function(char, toLock) {
      if (toLock) return true;
      return char.hasPassword;
    }
```


# A note about recursion

By recursion, I mean putting one container inside another, when the second container is already insider the first. Suppose we have a box, and instead the box there is a bag. How do we hand:

> PUT BOX IN BAG

Containers and surfaces have a "testRecurision" function that will check for this. Note that it relies on a container having a "loc" property set for any container or surface. This means that a container that straddles two rooms may have issues, and you may need to modify its "testRecurision" function to take account of that.