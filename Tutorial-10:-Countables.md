Continued from [complex mechanisms](https://github.com/ThePix/QuestJS/wiki/Tutorial-9:-Complex-mechanisms)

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

### An example

Here is a full example for leaves, which is made more complicated because of the plural. If an NPC, Mary, is present the player cannot pick them up (compare to the take function in templates.js).

```
createItem("leaf",
  COUNTABLE({woods:INFINITY}),
  {
    regex:/^(\d+ )?(leaf|leaves)?$/,
    display:DSPY_SCENERY,
    pluralAlias:"leaves",
    infinity:"lots of",
    take:function(isMultiple, char) {
      var sourceLoc = findSource(this, char.loc);
      if (!sourceLoc) {
        msg(prefix(this, isMultiple) + CMD_NONE_THERE(char, this));
        return false;
      }
      var n = this.extractNumber();
      var m = this.countAtLoc(sourceLoc);

      if (!n) { n = (m === INFINITY ? 1 : m); }  // no number specified
      if (n > m)  { n = m; }  // too big number specified
      if (w.Mary.isAtLoc("woods")) {
        msg("You pick up " + this.byname({article:DEFINITE, count:n}) + ". 'Why do you want a bunch of leaves?' asks Mary.");
        msg("'No!' You quickly drop " + (n === 1 ? "it" : "them") + ".");
        return false;
      }
      else {
        msg(prefix(this, isMultiple) + CMD_TAKE_SUCCESSFUL(char, this, n));
        this.takeFrom(sourceLoc, n);
        this.giveTo(char.name, n);
        if (this.display === DSPY_SCENERY) {
          this.display = DSPY_DISPLAY;
        }
        return true;
      }
    },
  }
);
```

`giveTo(loc, count)` - Adds the given number to the location.
