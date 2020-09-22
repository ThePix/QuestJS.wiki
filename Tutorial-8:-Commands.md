... Continued from [Locks](https://github.com/ThePix/QuestJS/wiki/Tutorial-7:-Locks).

So we want a battery charger in the garage, and we want the player to CHARGE BATTERY, so we need a CHARGE command. This will be a very simple command, for more complicated commands, see [this page](https://github.com/ThePix/QuestJS/wiki/Creating-Commands).

There are two parts to this. First the command, and then the response for the torch.

The code for the command looks like this:

```javascript
new Cmd('Charge', {
  regex:/^(?:charge|recharge) (.+)$/,
  objects:[
    {scope:parser.isHeld},
  ],
  default:function(item) {
    msg("pv:item:'be:true} not something you can charge.", {item:item});
    return false;
  },
});
```

What the code does is create a new command, giving it a name and a dictionary of data - just as we do when creating objects. The dictionary has three elements; "regex", "objects" and "default". The "regex" is a regular expression; what Quest matches to the text the player typed. The regular expression has two bits in brackets, "(?:charge|recharge)" and "(.+)"; these are called capture groups, and allow Quest to match against different texts. The first will match either "charge" or "recharge". The second will match anything (the dot indicates any character, the plus indicates one or more of them).

The question mark and colon at the start of the first capture group tells Quest we are not interested in what it is; it can be discarded. Thus, if the player types CHARGE TORCH, the first capture group will have "charge", and is ignored, the second will have "torch" and will be used.

The "objects" attribute tells Quest what to do with each capture group it has not discarded. In this case it is an object, and for an object, we need to tell Quest where to look for it. `parser.isHeld` is a built-in function; this will look for objects the player is holding first. Note that if a command fails to match an object in the scope you give, it will default to trying to find a match from all the visible objects, so you cannot assume an item is in a certain place just because you set its scope that way - it is just suggesting where to look first.

By default, a command will look for an attribute in the object that is the same as the name of the command, but lower case, so in this case "charge" (you can override this by setting "attName"; this is useful if your command's name is more than one word, as the attribute has to be a single word). We will add a "charge" attribute to the torch later, but we also need the command to handle any object that does _not_ have a "charge" attribute, this is what the "default" function is for. Essentially it says that that is not possible and returns false (it uses a text processor directive - nv - to modify the text depending on the item; eg "The book is not something you can charge." or "The boots are not something you can charge." (more on that [here](https://github.com/ThePix/QuestJS/wiki/Using-Neutral-Language)). 

So that is our command, but we also need it to be added to the list of commands, so the full code is this:

```javascript
commands.push(new Cmd('Charge', {
  regex:/^(?:charge|recharge) (.+)$/,
  objects:[
    {scope:parser.isHeld},
  ],
  default:function(item) {
    msg("pv:item:'be:true} not something you can charge.", {item:item});
    return false;
  },
}));
```

This needs to go in the "data.js" file (I suggest keeping commands together, either at the top or bottom of the file; it just makles it easier to find them when your game gets big).

So now we should be able to type CHARGE TORCH, but it will say it cannot be charged. We need to go to the torch and give it its own charge response. We can add this after the "power" attribute (and I am only showing the torch from there downwards):

```javascript
    power:3,
    charge:function() {
      if (game.player.loc != "garage") {
        msg("There is nothing to charge the torch with here.");
        return false;
      }
      else {
        msg("You charge the torch - it should last for hours now.");
        this.power = 20;;
        return true;
      }
    },
  },
);
```

What the code does is check if this is the garage. It not, it fails. If so, it succeeds, and the power on the torch gets set to 20.

### Get An NPC To Do It

In the next section we will look at how to implement talking to NPCs, but before that it would be cool if we could tell an NPC to do our custom command. For simple commands involving a verb and an object, we can get Quest to do that for us. Just flag the command with the "npcCmd" attribute.

To get it to work properly - that is, have appropriate responses -  you need your scripts to handle a "char" parameter, which could be the player or the NPC. In the "default" function below, we use the "sb" text processor directive to insert the subjective pronoun of the character into the string.

```javascript
commands.push(new Cmd('Charge', {
  npcCmd:true,
  regex:/^(?:charge|recharge) (.+)$/,
  objects:[
    {scope:parser.isHeld},
  ],
  default:function(item, isMultiple, char) {
    msg("pv:item:'be:true} not something {sb:char} can charge.", {item:item, char:char});
    return false;
  },
}));

```

And...

```javascript
    power:3,
    charge:function(isMultiple, char) {
      if (game.player.loc != "garage") {
        msg("There is nothing to charge the torch with here.");
        return false;
      }
      else {
        msg("pv:char:charge:true} the torch - it should last for hours now.", {char:char});
        this.power = 20;;
        return true;
      }
    },
  },
);
```

Finally, it is worth mentioning that you can modify the "getAgreement" function on the NPC to determine whether the NPC agrees to do it or not, though we will not bother in this tutorial.

Continue to [Complex mechanism](https://github.com/ThePix/QuestJS/wiki/Tutorial-9:-Complex-mechanisms)...