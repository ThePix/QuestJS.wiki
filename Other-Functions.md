### doOnce(object, flag)

If you want something to just happen once, you can use this function together with `if`:

```
if (doOnce(obj)) obj.singleTimeFunction()
```

Behind the scenes, the function will add an attribute to the object and return `true` the first time it is called for that object. Subsequent calls will find the attribute is there, and return `false`. This ensures the function is only every run once for that object.

That is fine if there is just one such function for a particular object. If you have several, you will need to provide names for the flags, to ensure each is handled separately.

```
if (doOnce(obj, 'myCustomFlag')) obj.singleTimeFunction()
```


# Exit functions

### util.niceDirection(dir)

Given a string direction, eg "north", returns a string as it might be said in a sentence, eg "the north" (such as "Lara enters from _the north_").

### util.reverseDirection = function(dir)

Given a string direction, eg "north", returns the opposite direction as a string, eg "south".

### util.reverseDirectionObj

Given a string direction, eg "north", returns the opposite direction as an object (from `lang.exit_list`).



# Scope functions

### function scopeReachable

Returns a list of reachable items.

### function scopeHereListed

Returns a list of items at the current location and not scenery (i.e., listed if the player types LOOK).


