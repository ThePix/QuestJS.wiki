... Continued from [Locks](https://github.com/ThePix/QuestJS/wiki/Tutorial-7:-Locks).

So we want a battery charger in the garage, and we want the player to CHARGE BATTERY, so we need a CHARGE command. This will be a very simple command, for more complicated commands, see [this page](https://github.com/ThePix/QuestJS/wiki/Creating-Commands).

There are two parts to this. First the command, and then the response for the torch.

The code for the command looks like this:

```
new Cmd('Charge', {
  regex:/^(charge|recharge) (.+)$/,
  objects:[
    {ignore:true},
    {scope:parser.isHeld},
  ],
  default:function(item, isMultiple) {
    msg(prefix(item, isMultiple) + pronounVerb(item, "'be", true) + " not something you can charge.");
    return false;
  },
});
```

What the code does is create a new command, giving it a name and a dictionary of data (just as we do when creating objects). The dictionary has three elements, "regex", "objects" and "default". The "regex" is what Quest matches to the text the player typed. The regex has two bits in brackets, "(charge|recharge)" and "(.+)"; these are called capture groups, and Quest will save the text it matched against them.

If the player types CHARGE TORCH, the first capture group will have "charge", the second will have "torch".

The "objects" attribute tells Quest what to do with each of those. The first will always be charge or recharge, we just ignore that. The second is an object, and for an object, we need to tell Quest where to look for that object. `parser.isHeld` is a built-in function; this will look for objects the player is holding first. Note that if a command fails to match an object in the scope you give, it will default to trying to find a match from all the visible objects, so you cannot assume an item is in a certain place just because you set its scope that way - it is just suggesting where to look first.

By default, a command will look for an attribute in the object that is the same as the name of the command, but lower case, so in this case "charge" (you can override this by setting "attName"; this is useful if your command's name is more than one word, as the attribute has to be a single word). We will add a "charge" attribute to the torch later, but we also need the command to handle any other object, so we add a "default" function which will get used for any object missing that attribute. Essentially it says that that is not possible and returns false.

So that is our command, but we also need it to be added to the list of commands, so the full code is this:

```
commands.push(new Cmd('Charge', {
  regex:/^(charge) (.+)$/,
  objects:[
    {ignore:true},
    {scope:parser.isHeld},
  ],
  default:function(item, isMultiple) {
    msg(prefix(item, isMultiple) + pronounVerb(item, "'be", true) + " not something you can charge.");
    return false;
  },
}));
```

This needs to go in the "data.js" file (I suggest keeping commands together, either at the top or bottom of the file).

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

In the next section we will look at how to implement talking to NPCs. It would be cool if we could tell an NPC to do our custom command. For simple commands involving a verb and an object, we can get Quest to do that for us. Just flag the command with the "npcCmd" attribute. To get it to work properly, you need your scripts to handle a "char" paramter, which could be the player or the NPC.

```
commands.push(new Cmd('Charge', {
  npcCmd:true,
  regex:/^(charge) (.+)$/,
  objects:[
    {ignore:true},
    {scope:parser.isHeld},
  ],
  default:function(item, isMultiple, char) {
    msg(prefix(item, isMultiple) + pronounVerb(item, "'be", true) + " not something " + char.pronouns.subjective + " can charge.");
    return false;
  },
}));
```

And...

```
    power:3,
    charge:function(isMultiple, char) {
      if (game.player.loc != "garage") {
        msg(prefix(this, isMultiple) + "There is nothing to charge the torch with here.");
        return false;
      }
      else {
        msg(prefix(this, isMultiple) + pronounVerb(char, "charge", true) + " the torch - it should last for hours now.");
        this.power = 20;;
        return true;
      }
    },
  },
);
```

Finally, you can modify the "getAgreement" function on the NPC to determine whether the NPC agrees to do it or not.

Continue to [Complex mechanism](https://github.com/ThePix/QuestJS/wiki/Tutorial-9:-Complex-mechanisms)...