How might you implement phoning an NPC in QuestJS?

A big issue here is how you envisage this playing out for the user. Let us suppose an NPC called Lara... Perhaps you want the user to be able to type PHONE LARA, and then get a greeting. What now? Can the user do ASK LARA ABOUT LITIGATION? How does the user terminate the call? Just as there are numerous ways of [handling face-to-face conversations](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations), there are just as many when the conversation is on the phone.

### Simple

We will start easy. The user types PHONE LARA, and is just given a set conversation (equivalent to "simple TALK TO").

The trick with all these is to have a scope function that will pick up NPCs in the phone's contact list, so the first thing is to create that. By convention, it belongs to the parser.

```
parser.isContact = function(o) { return o.contact}
```

Then we need a function. The scope for the object uses the function we just defined, so Quest will look for any object with "contact" set to true - and then any item present, so we cannot reply on this being set.

```
commands.unshift(new Cmd('Phone', {
  npcCmd:true,
  regex:/^(?:telephone|phone|call|contact) (.+)$/,
  objects:[
    {scope:parser.isContact}
  ],
  script:function(objects) {
    const npc = objects[0][0]
    log(npc)
    if (!npc.npc) return failedmsg("Why would you want to phone {nm:item:the}?", {item:npc})
    if (!npc.contact) return failedmsg("You wish you had {nms:item:the} number in your phone.", {item:npc})
    if (npc.isHere()) return failedmsg("You think about phoning {nm:item:the}, but as {pv:item:be} is standing right here, that might look a bit odd.", {item:npc})

    return npc.phone() ? world.SUCCESS : world.FAILED
  },
}))
```

The script itself follows the usual format. We check through a set of conditions that would disallow the action - trying to phone an inanimate object, trying to phone someone we do not have he number for, trying to phone someone stood in the room with you.

If all goes well, we call the "phone" attribute on the NPC, and return a value depending on whether that returns `true` or `false`.

Here is our NPC. She is already flagged as a contact, but you could omit that here and set it in game, once Lara gives you her number.

```
createItem("Lara", NPC(true), {
  loc:'kitchen',
  contact:true,
  phone:function() { 
    msg("You phone Lara.")
    return true
  },
})
```

The "phone" function here does not do much, but has a lot of potential; if could check or set a number of attributes to make the phone change depending on game state.

### Advanced

An advanced system is any where we maintain the line, allowing the player to continue to communicate.

What we need to do is fake the NPC being in the room while the conversation is on going - but to stop being thre when the call ends. Conveniently, all the relvant commands use the same scoping function, `parser.isNpcAndHere`, and we can create our own version to do what we want.

The new bit is at the start of the second like, and just says we want the item that is named in `player.onPhoneTo`.

```
parser.isNpcAndHere = function(item) {
  return player.onPhoneTo === item.name || (item.isAtLoc(player.loc, world.PARSER) && (item.npc || item.player))
}
```

Next we need to update the command, to make sure `player.onPhoneTo` gets set. We will only set it if the "phone" function returns `true`.

```
commands.unshift(new Cmd('Phone', {
  npcCmd:true,
  regex:/^(?:telephone|phone|call|contact) (.+)$/,
  objects:[
    {scope:parser.isContact}
  ],
  script:function(objects) {
    const npc = objects[0][0]
    log(npc)
    if (!npc.npc) return failedmsg("Why would you want to phone {nm:item:the}?", {item:npc})
    if (!npc.phone) return failedmsg("You wish you had {nms:item:the} number in your phone.", {item:npc})
    if (npc.isHere()) return failedmsg("You think about phoning {nm:item:the}, but as {pv:item:be} is standing right here, that might look a bit odd.", {item:npc})

    if (npc.phone()) {
      player.onPhoneTo = npc.name
      return world.SUCCESS
    }
    else {
      world.FAILED
    }
  },
}))
```

We also need a HANG UP command.

```
commands.unshift(new Cmd('HangUp', {
  npcCmd:true,
  regex:/^(?:hang up|end call)$/,
  objects:[
  ],
  script:function() {
    if (!player.onPhoneTo) return failedmsg("You are not on a call.")
    const npc = w[player.onPhoneTo]
    if (npc.phoneEnd) {
      npc.phoneEnd()
    }
    else {
      msg("You say your goodbyes to {nm:npc:the} and hang up.", {npc:npc})
    }
    delete player.onPhoneTo
    return world.SUCCESS
  },
}))
```

We also need to update the various commands to ensure they use our new function. This involves finding each, and setting a new objects array

```
findCmd('TalkTo').objects = [
  {scope:parser.isNpcAndHere},
]

findCmd('AskAbout').objects = [
  {scope:parser.isNpcAndHere},
  {special:'text'},
  {special:'text'},
]

findCmd('TellAbout').objects = [
  {scope:parser.isNpcAndHere},
  {special:'text'},
  {special:'text'},
]
```

And we are done. Give your NPCs the attributes for conversations as normal, and it should work fine. You can optionally give an NPC a "phoneEnd" function for when the call is terminated, and you might want to have different responses when on the phone - just check the value of `player.onPhoneTo`.