# Random functions

### random.int(n1, n2)

Returns a random number from 0 to n1 if n2 is omitted, or from n1 to n2, inclusive.

### random.chance(percentile)

Returns true percentile out of 100 times, false otherwise.

### random.fromArray(arr, remove)

Returns a random element from the array, or null if it is empty. If `remove` is true, the selected element is removed from the array, prventing it being selected a second time.

### random.shuffle(arr)

Returns the given array, in random order using the Fisher-Yates algorithm.

### random.dice(dice)

Loads up a buffer with the given number or array of numbers. The random.int function will grab the first number from the buffer and return that instead of a random number, if there is anything in the buffer. Note that the other random functions all use random.int, so you can use random.prime to force any of them to return a certain value. Note that there is no checking, so random.int(4) could return 7 or even "seven". It is up to you to ensure the numbers you prime the buffer with make sense. This is most useful when testing, as you know in advance what the random number will be.

### random.prime(number or array)

Loads up a buffer with the given number or array of numbers. The random.int function will grab the first number from the buffer and return that instead of a random number, if there is anything in the buffer. Note that the other random functions all use random.int, so you can use random.prime to force any of them to return a certain value. Note that there is no checking, so random.int(4) could return 7 or even "seven". It is up to you to ensure the numbers you prime the buffer with make sense.

This is most useful when testing, as you know in advance what the random number will be.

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


# Array functions

### function array.subtract(a, b)

Returns a new array, as a, but excluding any member that is in b.

### function array.compare(a, b)

Returns true if each element in a matches the corresponding element in b, in the same order.


### function array.compareUnordered(a, b)

Returns true if each element in a matches the elements in b, but not necessarily in the same order (assumes each element is unique; repeated elements may give spurious results).



### function array.filterByAttribute(a, name. value)

Returns a new array based on `a`, but including only those objects for which the attribute `name` is equal to `value`. To filter for objects that do not have the attribute you can filter for the value `undefined` (or just omit the third parameter).


### function array.remove(a, el)

Removes the element el from the array, a.  Unlike array.subtract, no new array is created; the original array is modified, and nothing is returned.


### function array.atts(a, name)

Returns a new array based on `a`, by extracting the value of the given attribute (which defaults to "name" if not specified). If an element has a function for the given attribute, the function is run and the return value used (undefined if none is returned). If an element does not have the attribute, undefined is used.

If you have an array of objects or exit, use this to get an array of names.

### function array.next(ary, el, circular)

Returns the next element after el from the array, ary. If el is present more than once, it goes with the first. If el is the last element, and circular is true it return the fist element and false otherwise.

### function array.nextFlagged(ary, el, att, circular)

Returns the next element after el from the array, ary, for which the attribute, att, is true. If el is present more than once, it goes with the first. If el is the last element, and circular is true it return the fist element and false otherwise.


### function array.clone(ary, options)

Returns a copy of the given array. Members of the array are not themselves cloned. If in the options you set "compress" to true, repeated elements will be omitted in the copy. If you set "reverse" to true, the order will be reversed. If "value" is set, the value of that attribute is used, and if "function" then the named attribute will be run and he result added to the array. If attribute is set, it will be run if a function, otherwise the value will be used.
