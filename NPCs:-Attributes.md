# Standard attributes

Most of the standard attributes also apply to NPCs. See [here](https://github.com/ThePix/QuestJS/wiki/Attributes-for-items) for more.

# Custom Attributes

You can replace these with your own functions to make each NPC unique.

###  askoptions, telloptions

Arrays for ASK/ABOUT and TELL/ABOUT. See [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations) for more.

### agenda, followers, suspended

Used by the agenda system. See [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Following-an-agenda) for more.

### reactions()

This function will be called each round the NPC is in the same room as the player. You can use it to test the state of the player or world, and have the NPC react. For example, if the player puts on a hat, this function could check if the player is wearing it; if she is, a comment is made and a flag set (so it only happens once).

Alternatively, you can set this up as a dictionary of dictionaries. Each entry in the top dictionary is a different reaction. Each reaction has a `test`, an `action` and (optionally) an `override` entries ( `test` and `action` should be functions, `override` a string). If the NPC is present, Quest will go through each reaction. If it has already been used, it will be skipped. Otherwise, the `test` is run, and if it returns true, the `action` will be run and any reactions listed in `override` (separated with spaces) will be flagged as completed as well as this one.

In this example, two reactions are set. The two `test` functions determine if the reaction will be used, whilst the `action` functions do the work of the reaction. Note that the "bigHat" reaction takes priority, it overrides "smallHat". If the first reaction fires, it will override the second, so Mary will not comment on the small hat if she sees the player wearing the big hat first. The reaction that takes priority must appear in the list before any reaction it can override, otherwise you may see both in the same turn (though in this case the test conditions would not allow that).

```
    reactions:{
      bigHat:{
        test:function() { return w.player.getOuterWearable("hat") === w.bigHat; },
        action:function() { msg("'Wow, what a great hat,' Mary says.") },
        override:"smallHat",
      },
      smallHat:{
        test:function() { return w.player.getOuterWearable("hat") === w.smallHat; },
        action:function() { msg("'What a lovely hat,' Mary says.") },
      },
    },
```


If there is a reaction, you may want to call `pause()` on the NPC to stop him doing anything else this turn.

### canManipulate, canMove, canPosture, canTalk

These are called before certain commands. If they return true, the NPC can do it, otherwise, they should print a message and then return false. This allows you to have the NPC incapacitated in various ways.

### getAgreement(cmdName, item)

Used to determine whether the NPC will do as the player asks. If they return true, the NPC is willing to do it, otherwise, they should print a message and then return false. This will be sent the name of the command and the item, if applicable, so you can finely control what the NPC will or will not do.

# Utility Functions.

Generally you should not change these; they are there to make it easier for you to do things.

### getHolding(), getWearing(), getWearingVisible(), getTopics()

Each will return a list of objects for this NPC.
  
### isHere()

Returns true if the player is in the same location as the NPC.
  
### msg(s)

Prints the given string only if the player is in the same location as the NPC.

### setLeader(npc)

Assign a leader to this NPC. The NPC will become part of a group following the leader's agenda.

### pause()

Stops the NPC following his agenda (or the group following his leader's agenda) for a single turn.

### moveWithDescription(dest)

Move the NPC to the destination. If the player is at the destination or the original location, she will see a message that the NPC has moved.

### getOuterWearable(slot)

Returns the outer-most (i.e. visible) garment at the given slot.