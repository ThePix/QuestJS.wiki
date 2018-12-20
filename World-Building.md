The world is created in the file "data.js". Each room or item should be created using either `createRoom` or `createItem`, which add default values, before getting `createObject` to do all the hard work. These are defined in "world.js".

It may be that this should be done in an XML file, as is the case for Quest 5. JavaScript should be able to handle that readily enough. What is not so clear is whether scripts can be handled readily in this format, given it is generally considered bad to use `eval` in JavaScript, because of the security issues. XML would mean more typing if you are creating the file by hand. It may come down to what the editor can cope with.

### Items

Here is a simple item:

```
  createItem("coin", [
    TAKABLE,
    { loc:"lounge", examine: "A gold coin."  },
  ]);
```

We start by calling the `createItem` function, and the parameters go in brackets, with a semi-colon at the end. The first parameter is the name, "coin" in this case, in double quotes. Every item or room must have a unique name, composed only of letters, digits and underscores. I suggest lower case except for proper names which should be capitalised, so the item isdisplayed properly (though as with Quest you can use alias as an alternative).

The second parameter, after the comma, is an array (or list), and is actually spread over four lines. The square brackets note the start and end. This array has two elements, each followed by a comma but you might only have one, you might have more.

Each element is a dictionary. The first is a built-in dictionary called TAKABLE which loads in some defaults that will allow the player to pick up and put down this object.

The second dictionary is where we customise this specific item, so we better concentrate on that:

```
    { loc:"lounge", examine: "A gold coin."  },
```

A dictionary is actually a series of name-value pairs, separated by commas, surrounded by curly braces. In this case there are two pairs, the first is "loc", which gives the location, the second is "examine", which gives the description when the item is examined.

Note that the name does not go into quotes (and can only be letters, digits and underscrores). In this instance both values are strings, so go in double quotes (single quotes can also be used as long as they are the same at each end), but could be a number, Boolean, etc.

Here is a more complicated example:

```
  createItem("knife", [
    TAKABLE,
    { loc:"lounge", sharp:false, examine:function(item) {
      if (item.sharp) {
        msg("A really sharp knife.");
      }
      else {
        msg("A blunt knife.");
      } },
    }
  ]);
```

It has a different name, obvious, but the custom dictionary is quite different. In this example, it has a third name-value pair, a custom attribute called "sharp", which is given the Boolean value `false`. Also, the "examine" attribute here is a function (equivalent to a script in Quest 5), so the text the player sees will depend on the value of the custom attribute.

In the example below, the item is set to be both takable and wearable. Also, because we want Quest to refer to the boots as "they" or "them" we set the pronouns attribute to use plural.

```
  createItem("boots", [
    TAKABLE,
    WEARABLE,
    { loc:"lounge", pronouns:PRONOUNS.plural, examine:"Some old boots.", }
  ]);
```  

In this example, the item can be read. The READ command is built-in, so that is all sorted, we just need to give a "read" attribute, providing the text. There are two extra attributes, which will add the "Read" verb to the item when it is listed in the inventory panes.

```
  createItem("book", [
    TAKABLE,
    { loc:"lounge", examine:"A leather-bound book.", read:"It is not in a language you understand.", heldVerbsX:["Read"], hereVerbsX:["Read"], }
  ]);
```

The lists used are defined in he "settings.js" file. When an item is held, the "heldVerbs" attribute will determine the displayed verbs. We could set that directly, but it is better to use the _extra_ attribute to add the new verb to the existing list. So we use heldVerbsX. Note that this needs an array, so the verb itself goes inside double quotes (as it is a string), inside square brackets to indicate an array.

Here is another version, where the player had to pick the book up before reading it. There is no "hereVerbsX" as we do not want that displayed. And the "read" attribute is now a function that tests if the player is holding it.

```
  createItem("book", [
    TAKABLE,
    { loc:"lounge", examine:"A leather-bound book.", heldVerbsX:["Read"], read:function(item) {
        if (isHeld(item)) {
          msg ("It is not in a language you understand.");
          return true;
        }          
        else {
          msg ("You're not holding it.");
          return false;
        }          
      }
    }
  ]);
```

### The player

The player is a special item that must be present. Flag an item as the player with the PLAYER template. You must give a location for the player to start in too. This example uses a function for the "examine" attribute, but you can use a string too.

```
  createItem("me", [
    PLAYER,
    {
      loc:"lounge", examine:function(item) {
        msg("Just a regular guy. Or girl.");
      },
    }
  ]);
```


### Rooms

Rooms are created in a very similar way, but with `createRoom`, rather than `createItem`. The difference is a different set of default properties. Here is an example:

```
  createRoom("lounge", [{
    examine:"A smelly room.",
    east:"kitchen"
  }]);
```

As with an item, there is a name and an array. In this case the array has just one dictionary. Rooms should have an "examine" attribute, which can be a string or function, various directions and any of five special scripts. For the lunge there is one simple direction, an exit east to the kitchen. Exits can also be functions or `Exit` objects.

Here is the garden, which has a function for the exit. This could be used to check if the way is passable or to set other attributes. In this case it prints a messahe, then uses `setRoom` to move the player:

```
  createRoom("garden", [{
    examine:'A wild and over-grown garden.',
    south:function(room) {
      msg("You head back inside.");
      setRoom('kitchen');
    },
  }]);
```

Let us move into the kitchen, which is a bit more complicated.

```
  createRoom("kitchen", [{
    examine:'A clean room.',
    west:"lounge",
    north:new Exit('garden', {locked:true, lockedmsg:"It seems to be locked." } ),
    afterEnterFirst:function() {
      msg("A fresh smell here!" + this.name);
    }
  }]);
```

This has two exits, one of which is done as an Exit object (more on that later). It also adds a function called `afterEnterFirst`. This is one of five functions you can add that will automatically get run as the player enters of leaves:

onExit
beforeEnter
beforeEnterFirst
afterEnter
afterEnterFirst

Note that onExit will run after the exit script has run, and I would advise onlky having one print a message as they will be in the wrong order!

The `Exit` object allows you to give the exit attributes of its own. You can add any, but some are built-in. If 'hidden' is true, then in effect the exit does not exist, If `locked` is true, the exit is locked. You can set a custom message with 'lockedmsg'. The `use` attribute is a function that runs when the exit is used, and can be over-ridden.

Exits can be locked and unlocked with the `setExitLock` function, but only if created as Exit objects. Similarly, use `setExitNonexistent` to set or unset hidden.

Note that the first object is given the PLAYER attributes; you must have one in your game; this will become the player.


