# Standard attributes

Most of the standard attributes also apply to NPCs. See [here](https://github.com/ThePix/QuestJS/wiki/Attributes-for-items) for more.

# Attributes to Customise an NPC

You can replace these with your own values to make each NPC unique.

###  askOptions, tellOptions

Arrays for ASK/ABOUT and TELL/ABOUT. See [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations) for more.

### agenda, followers, suspended

Used by the agenda system. See [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Following-an-agenda) for more.

### reactions

Used by the reactions system. See [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Reactions) for more.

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

### multiMsg(array)

Prints the given array of strings, in order, one string per call of the function (the first time the function is called, the first string is print, etc.). Once it gets to the end of the list, it will repeat the last item.

As with `msg`, only printed if the player is in the same location as the NPC (if the player is not present, the list does not iterate, so no entries are missed).

Note that this uses the first entry to create a counter attribute (stripping out all non-letters). This could cause a naming collision, but should be fine as long as the first entry is long and unique for this NPC.

### setLeader(npc)

Assign a leader to this NPC. The NPC will become part of a group following the leader's agenda.

### pause()

Stops the NPC following his agenda (or the group following his leader's agenda) for a single turn.

### moveWithDescription(dest)

Move the NPC to the destination. If the player is at the destination or the original location, she will see a message that the NPC has moved.

### getOuterWearable(slot)

Returns the outer-most (i.e. visible) garment at the given slot.