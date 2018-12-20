The world is contained in an array, `data`, that is defined in data.js. Each member of the array is an object, and should be created using either `createItem` or `createObject`, defined in world.js.

It may be that this should be done in an XML file, as is the case for Quest 5. JavaScript should be able to handle that readily enough. What is not so clear is whether scripts can be handled readily in this format, given it is generally considered bad to use `eval` in JavaScript, because of the security issues. XML would mean more typing if you are creating the file by hand. It may come down to what the editor can cope with.


# The `data` array.

An array is set up in JavaScript like this:

```
var data = [
];
```

Between the square brackets, we put each item or room, in the form of a JavaScript function call. The basic form looks like this:

```
  createItem("coin", [
    TAKABLE,
    { loc:"lounge", examine: "A gold coin."  }
  ]),
```

We start by calling the `createItem` function, and the parameters go in brackets. The first parameter is the name, "coin" in this case, in double quotes. Every item or room must have a unique name. I suggest lower case except for proper names which should be capitalised.

The second parameter, after the comma, is an array (or list), and is actually spread over four lines. The square brackets note the start and end. This array has two elements, each followed by a comma but you might only have one, you might have more.

Each element is a dictionary. The first is a built-in dictionary called TAKABLE which loads in some defaults that will allow the player to pick up and put down this object.

The second dictionary is where we customise this specific item, so we better concentrate on that:

```
    { loc:"lounge", examine: "A gold coin."  }
```

A dictionary is actually a series of name-value pairs, separated by commas, surrounded by curly braces. In this case there are two pairs, the first is "loc", which gives the location, the second is "examine", which gives the description when the item is examined.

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
  ]),
```


This has a third name-value pair, a custom attribute called "sharp". Also, the "examine" attribute here is a function (equivalent to a script in Quest 5), so the text the player sees will depend on the value of the custom attribute.

In the example below, the item is set to be both takable and wearable. Also, because we want Quest to refer to the boots as "they" or "them" we set the pronouns attribute to use plural.

```
  createItem("boots", [
    TAKABLE,
    WEARABLE,
    { loc:"lounge", pronouns:PRONOUNS.plural, examine:"Some old boots.", }
  ]),
```  

Here is an example with two rooms and one item:

```
var data = [
  
  createItem("me", [
    PLAYER,
    { loc:"lounge", }
  ]),

  createObject("kitchen", [{
    examine:'A clean room.',
    north:new Exit('lounge'),
  }]),

  createObject("lounge", [{
    examine:'A smelly room.',
    east:'kitchen'
  }]),

  createItem("coin", [
    TAKABLE,
    { loc:"lounge", examine: "A gold coin."  }
  ]),
  
```

Note that the first object is given the PLAYER attributes; you must have one in your game; this will become the player.

The two rooms are created using `createObject` rather than `createItem`. The `createItem` adds some defaults for items ("You can't do that"), and then calls `createObject`. For rooms we can just use `createObject` directly (it does not matter much for rooms; if you have something that is both a room and an item, use `createItem`).


There are several built-in properties, as you will see below.

