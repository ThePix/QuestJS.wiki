The world is contained in an array, `data`, that is defined in data.js. Each member of the array is an object, and should be of one of the classes defined in world.js.

# Properties

### `examine`

This can be a string or a function, and will be used when an item is looked at or a room is entered.

### Compass direction or verb

Can be a string (name of a room), a script or (for a compass direction) an `Exit` object.

### `loc`

Determines where the item is. Should be a string the name of the room or container.

### `alt`

An array of strings, alternative names the item can be referred to.