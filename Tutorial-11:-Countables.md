Often in a text adventure there are several instances of the same thing. Perhaps there are arrows the player can shoot or sticks the player can build with or healing potions the player can use. To track all the instances of one type, Quest 6 uses the COUNTABLE template.

Behind the scenes, Quest uses some trickery to make one object appear to be any number in several places, so when you create your countable, you just create a single item, but you have to state where it is and in what quantity.

Here is a simple example:
```
createItem("brick",
  COUNTABLE({lounge:7, dining_room:1}),
    { examine:"A brick is a brick.", regex:/^(\d+ )?bricks?$/}
);
```
Note that the COUNTABLE template needs to be given a list (actually a dictionary) of locations and numbers. This means there is no need to give it a "loc" attribute.

The other complicated bit is the "regex" attribute. Quest uses this attribute to match against alternative names. In this case we want to match "1 BRICK" or "23 BRICKS" or whatever. If you want, you can just replace "bricks" with the plural of your countable item name, and skip the next section.

### The Regex

Here is the regex, so we can look in detail:

```
/^(\d+ )?bricks?$/
```
The slashes at the start and end just signify that this is a regular expression, just like quote marks fir a string. The `^` and `$` match the start and end of a string. This leaves two parts:
```
(\d+ )?
bricks?
```
The first part matches numbers - `\d` indicates a digit, and \d+ indicates one or more digits. We wrap that in bracks and append a `?` to indicate that it is optional.

The `bricks` just matches thyat word, but the `?` on the end indicates the `s` is optional.

### Functions

There are three functions that facilitate using countables.

`countAtLoc(loc)` - Returns the number at the given location.

`takeFrom(loc, count)` - Removes the given number from the location.

`giveTo(loc, count)` - Adds the given number to the location.
