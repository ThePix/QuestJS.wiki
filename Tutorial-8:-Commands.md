... Continued from [Locks](https://github.com/ThePix/QuestJS/wiki/Tutorial-7:-Locks).

So we want a battery charger in the garage, and we want the player to CHARGE BATTERY, so we need a CHARGE command. This will be a very simple command, for more complicated commands, see [this page](https://github.com/ThePix/QuestJS/wiki/Creating-Commands).

There are three parts to this. First the command, then the default response and then the response for the torch.

The code for the command looks like this:

```
new Cmd('Charge', {
  regex:/^(charge|recharge) (.+)$/,
  objects:[
    {ignore:true},
    {scope:isHeld}
  ]
});
```

What the code does is create a new command, giving it a name and a dictionary of data. The dictionary has two elements, "regex" and "objects". The "regex" is what Quest matches to the text the player typed. The regex has two bits in brackets, "(charge|recharge)" and "(.+)"; these are called capture groups, and Quest will save the text it matched against them.

If the player types CHARGE TORCH, the first capture group will have "charge", the second will have "torch".

The "objects" tells Quest what to do with each of those. The first will always be charge or recharge, we just ignore that. The second is an object, and for an object, we need to tell Quest where to look for that object. `isHeld` is a built-in function; this will look for objects the player is holding first. Note that if a command fails to match an object in the scope you give, it will default to trying to find a match from all the visible objects, so you cannot assume an item is in a certain place just because you set its scope that way.

So that is our command, but we also need it to be added to the list of commands, so the full code is this (note that in this case I have set "multiple" to `true` so the player can CHARGE ALL; whether than is useful in this case is debatable!):

```
commands.push(new Cmd('Charge', {
  regex:/^(charge) (.+)$/,
  objects:[
    {ignore:true},
    {scope:isHeld}
  ]
}));
```

This needs to go at the top of the "data.js" file, above all the items and rooms.

The command needs to be followed by the default response, which again must be before all the items and rooms in "data.js". What the code does is add a new "kick" attribute to the DEFAULT_ITEM.

```
DEFAULT_ITEM.charge = function() {
  msg(pronounVerb(this, "'be", true) + " not something you can charge.");
  return false;
}
```

> The syntax for the function is a little different here because we are adding to an existing dictionary (before the function was set up inside the curly braces). We need the name of the dictionary first, then a dot, and then the attribute name, and then an equals rather than a colon.

It is very basic; it just prints a message, then returns `false` to note that the command failed. Here is a slightly more complicated version for handling multiple objects (it will add the name of the object at the start where appropriate):

```
DEFAULT_ITEM.kick = function(isMultiple) {
  msg(prefix(this, isMultiple) + pronounVerb(this, "'be", true) + " not something you can charge."));
  return false;
}
```

So now we should be able to type CHARGE TORCH, but it will say it cannot be charged. We need to go to the torch and give it its own charge response. We can add this after the "power" attribute (and I am only showing the torch from there downwards):

```
    power:3,
    charge:function(isMultiple) {
      if (game.player.loc != "garage") {
        msg(prefix(this, isMultiple) + "There is nothing to charge the torch with here.");
        return false;
      }
      else {
        msg(prefix(this, isMultiple) + "You charge the torch - it should last for hours now.");
        this.power = 20;;
        return true;
      }
    },
  },
);
```

All the code does is check if this is the garage. It not, it fails. If so, it succeeds, and the power on the torch gets set to 20.