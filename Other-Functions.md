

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


