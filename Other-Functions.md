# Random functions

### function randomInt(n1, n2)

Returns a random number from 0 to n1 if n2 is omitted, or from n1 to n2, inclusive.


### function randomChance(percentile)

Returns true percentile out of 100 times, false otherwise.


### function randomFromArray(arr, remove)

Returns a random element from the array, or null if it is empty. If `remove` is true, the selected element is removed from the array, prventing it being selected a second time.


### function diceRoll(dice)

Returns a random number based in the standard RPG dice notation. For example 2d6+3 means roll two six sided dice and add three. Returns null if the string cannot be interpreted. Returns the value (non-random) if dice is a number.

# Scope functions

### function scopeReachable

Returns a list of reachable items.

### function scopeHereListed

Returns a list of items at the current location and not scenery (i.e., listed if the player types LOOK).


# Array functions

### function arraySubtract(a, b)

Returns a new array, as a, but excluding any member that is in b.

### function arrayCompare(a, b)

Returns true if each element in a matches the corresponding element in b.
