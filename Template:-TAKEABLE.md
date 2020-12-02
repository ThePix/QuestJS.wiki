Use this template to allow the player to pick something up and drop it. Both use the moveToFrom function to do the work, which will call `onMove(toLoc, fromLoc)` if it exists.

```
createItem("old_newspaper", TAKEABLE(), {
  examine:'A newspaper from the eighties; yellow with age.',
  read:'You spend a few minutes reading about what happens on the day 14th June 1987 (or perhaps the day before).',
  loc:'basement',
  onMove:function(toLoc, fromLoc) {
    if (toLoc === game.player.name) msg("Great, now you are carrying an old newspaper...")
  },
});

createItem("postit_note", TAKEABLE(), {
  alias:'post-it note',
  examine:"The sticky yellow note has something written on it; the number 17.",
  loc:'office',
  scenery:true,
})

```

_NOTE: Several other templates (such as WEARABLE and EDIBLE) include this one, so there is no need to use both._

### Handling Location

The standard TAKE and DROP commands use the "moveToFrom" function attribute, which uses the "loc" attribute. If your item handles its location another way, then you will need a custom "moveToFrom" function attribute (as the ROPE and COUNTABLE templates do).

### Events

When an object is moved from a source location to a destination location (in fact any time "moveToFrom" is used):

* the source location's `itemTaken(item)` function is run
* the destination location's `itemDropped(item)` function is run
* the item's `onMove(toLoc, fromLoc)` function is run

### Other attributes

The attribute "takeable" will be `true`.

The function `takeFromLoc(char)` can be used to change when an item is taken from. This can be useful for weird objects, such as ropes, where you need to consider which end of the rope is picked up.


### Extending

The TAKEABLE template is a function. If you want to add the template to a custom template you are better using the dictionary TAKEABLE_DICTIONARY, and doing it like this:

```
const TEAPOT = function() {
  const res = $.extend({}, TAKEABLE_DICTIONARY)
  res.teapot = true
...
  return res
}
```
