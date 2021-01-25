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



### log(anything)

Sends the given thing to the console. This is just a shortcut for `console.log`; it can be sent a string, a number, an array, an object, whatever.

### runCmd(s)

You can use this to run a command as though it was typed by the player. It will get echoed to the screen, and then sent to `parser.parse`.

### printOrRun(char, item, attname, options)

If the given attribute of the given item is a string it is printed, if it is a function it is called. Otherwise an error is generated.

This function is used by several commands as it allows an attribute to be a string or a function. Generally the `char` will be the player, but if the player is telling an NPC to do it, it will be the NPC.


If the attribute is a string:

* If `options.multi` is `true`, the object name is prefixed
* If the item also has an attibute called `[attname]Addendum`, then the latter will be appended

If the attribute is a function:

* These parameters will be sent: options.multi, char, options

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

### function scopeHeldBy(chr, situation)

Returns a list of items held (or worn) by the NPC.

### function scopeNpcHere(ignoreDark), scopeAllNpcHere(ignoreDark)

Returns a list of NPCs who are here. The former excludes those flagged as scenery, the latter does not.

### scopeBy(func)

The `getObs` function gets an array of objects (items and rooms) for which the given function returns `true`. This simple example gets a list of items for which the "candidate" attribute is true (or indeed any non-falsy value).

```
const candidates = scopeBy(function(o) {
 return o.candidate
})
```

JavaScript has a shorthand that is useful for simple functions. This example is exactly the same as the above:

```
const candidates = scopeBy(o => o.candidate)
```
