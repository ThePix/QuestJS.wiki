# Giving commands to NPCs

By default, the player can tell an NPC to do something, and the NPC will just do it. This will work for all the built in commands except LOOK, LOOK AT and SPEAK TO, and is relatively easy to implement for custom commands too.

However, you probably do not want your NPCs to be compliant robots. They will be more interesting if they sometimes say no. We will make a character who always say no first, then introduce some variation.

```
createItem("Lara",
  NPC(true),
  { loc:"dining_room", examine:"A normal-sized bunny.", properName:true, happy:false,
    getAgreement:function() {
      msg("'I'm not doing that!' says Lara indignantly.");
      return false;
    },
  }
);
```

The "getAgreement" function is a default for all actions. If it returns `true` the character will do everything, if it returns `false`, she will refuse to do anything. As with all these functions, you must provide a message to give the player a response if returning `false` (you could if returning `true` too, perhaps the NPC saying "Okay", but Quest will report the NPC doing the action, so it is optional).

You can selectively override the "getAgreement" function for specific commands. The name to use is "getAgreement" plus the "shortName" of the command, which is generally the name for the command for the player, so "Take", "Drop", "Go".

In this example, Lara will only follow a command telling her to go to another room if the attribute "happy" is true.
```
    getAgreementGo:function(dir) {
      if (!this.happy) {
        msg("'I'm not going " + dir + ",' says Lara indignantly. 'I don't like that room.'");
        return false;
      }
      return true;
    },
```
This example will have Lara refuse to pick up bricks, but will pick up other objects:
```
    getAgreementTake:function(item) {
      if (item === w.brick) {
        msg("'I'm not picking up any bricks,' says Lara indignantly.");
        return false;
      }
      return true;
    },
```

Where telling an NPC to do stuff becomes useful is if the player cannot. For example, the NPC could be half way round the world, talking on the phone. To allow the player to give commands (and to speak) to an NPC in another room, just have the     "canTalkToPlayer" function return `true`.

```
    canTalkToPlayer:function() { return true; },
```

This could be made more elaborate by having "canTalkToPlayer" depend on whether the player is currently on the phone to that NPC.