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

If there is a reactio, you may want to call `pause()` on the NPC to stop him doing anything else this turn.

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