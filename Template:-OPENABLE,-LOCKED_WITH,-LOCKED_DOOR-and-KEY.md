# OPENABLE

An openable object is like a [container](https://github.com/ThePix/QuestJS/wiki/Template:-CONTAINER-and-SURFACE), but in the reverse sense of a surface - it can be opened and closed, but cannot hold something. When using the template, it takes a single Boolean, indicating whether it starts open.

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

# KEY

You can use any object as a key for LOCKED_WITH; all the KEY template really does is give the item an icon in list of items at the side (but does automatically include TAKEABLE).


# LOCKED_DOOR

A door can be tricky to implement as it straddles two rooms, and has to control an exit in both room. But not with this simple template!

It needs to be given the name of a key (or array of names), followed by the two rooms it is between.

```
createItem("garage_door", LOCKED_DOOR("garage_key", "kitchen", "garage"), {
  examine: "The door to the garage is very solid-looking.",
});
```

Note that you _must_ create the door after both rooms have already been created (i.e., lower down the file) and obviously the two rooms need an exit going to the other. Bedefault, a locked door is scenery.