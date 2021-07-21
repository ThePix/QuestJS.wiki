How might you implement phoning an NPC in QuestJS?

A big issue here is how you envisage this playing out for the user. Let us suppose an NPC called Lara... Perhaps you want the user to be able to type PHONE LARA, and then get a greeting. What now? Can the user do ASK LARA ABOUT LITIGATION? How does the user terminate the call? Just as there are numerous ways of [handling face-to-face conversations](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations), there are just as many when the conversation is on the phone.

Alternatively, the user might click the phone item in her inventory, the select contacts, then select a name from there. This is a radically different approach that is probably not even compatible with the above, so we will look at them separately. If you want a phone that is accessed via the side pane, and not by the text input, you can [skip straight there](#Side-Pane).

# Command Line

### Simple

We will start easy. The user types PHONE LARA, and is just given a set conversation (equivalent to "simple TALK TO").

The trick with all these is to have a scope function that will pick up NPCs in the phone's contact list, so the first thing is to create that. By convention, it belongs to the parser.

```javascript
parser.isContact = function(o) { return o.contact}
```

Then we need a function. The scope for the object uses the function we just defined, so Quest will look for any object with "contact" set to true - and then any item present, so we cannot reply on this being set.

```javascript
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

```javascript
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

What we need to do is fake the NPC being in the room while the conversation is on going - but to stop being thre when the call ends. All the relevant commands use the same scoping function, `parser.isNpcAndHere`, and already is set up to include any NPC that is named in the player's "onPhoneTo" attribute.

We just need to update the command, to make sure `player.onPhoneTo` gets set. We will only set it if the "phone" function returns `true`.

```javascript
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

```javascript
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

And we are done. Give your NPCs the attributes for conversations as normal, and it should work fine. You can optionally give an NPC a "phoneEnd" function for when the call is terminated, and you might want to have different responses when on the phone - just check the value of `player.onPhoneTo`.

### A Phone Item

So far there is no actual phone item in the game. Do you need one?

If you feel you do, then the simplest approach is to give it to the player at the start, and stop her doing anything with it.

```javascript
createItem("phone", {
  loc:"me",
  examine: "Your phone.",
})
```

Actually, that will just say the phone cannot be dropped, leaving the user wondering why. Perhaps we should give a message.

```javascript
createItem("phone", {
  loc:"me",
  examine: "Your phone.",
  testDropIn:function(options) { return falsemsg("The think about putting your phone in {nm:container:the}, but figure it is best to keep it to hand.", options) },
  drop:"The think about putting down your phone, but figure it is best to keep it to hand.",
  testDrop:function(options) { return falsemsg("The think about putting down your phone, but figure it is best to keep it to hand.") },
})
```

I have to say that this would be how I would handle it. If the phone is important, do not let the player put it down (she will just lose it; I know what she is like). However, if you insist of having a phone the player can put down, we need a few changes, because we need to check if the player has the phone and we need to handle putting the phone down whilst on a call.

We will assume there is only one phone in the game, so we only ever have to check where that is.

In our "Phone" command, we currently have three checks with `failedmsg`s. We need to add a fourth. It is not vital where it goes, but I suggest above the rest.

```javascript
    if (w.phone.loc !== player.name) return failedmsg("You cannot phone anyone without a phone.")
```

The "HangUp" command would work as it is, but we want to hang up it other situations, so we will extract the core of the code into its own function.

```javascript
commands.unshift(new Cmd('HangUp', {
  npcCmd:true,
  regex:/^(?:hang up|end call)$/,
  objects:[
  ],
  script:function() {
    if (!player.onPhoneTo) return failedmsg("You are not on a call.")
    hangUp()
    return world.SUCCESS
  },
}))


const hangUp = function() {
  const npc = w[player.onPhoneTo]
  if (npc.phoneEnd) {
    npc.phoneEnd()
  }
  else {
    msg("You say your goodbyes to {nm:npc:the} and hang up.", {npc:npc})
  }
  delete player.onPhoneTo
}
```

Finally, we need to change the phone item so we hang up before the phone is dropped. We are going to cheat a bit and use the test function as that is run before the action is done. We just have to remember to return `true`.

```javascript
createItem("phone", TAKEABLE(), {
  loc:"me",
  examine: "Your phone.",
  testDrop:function(options) {
    log('here')
    if (player.onPhoneTo) hangUp()
    return true
  },
})
```

### USE

If we have an item, a player may want to use it. We can add a "use" attribute, and that should work.

```javascript
createItem("phone", TAKEABLE(), {
  loc:"me",
  examine: "Your phone.",
  testDrop:function(options) {
    if (player.onPhoneTo) hangUp()
    return true
  },
  use:function() {
    const contacts = scopeBy(parser.isContact)
    contacts.push('Never mind.')
    log(contacts)
    showMenuDiag('Who do you want to call?', contacts, function(result) {
      if (result === 'Never mind.') return
      if (result.isHere()) return failedmsg("You think about phoning {nm:item:the}, but as {pv:item:be} is standing right here, that might look a bit odd.", {item:npc})

      player.onPhoneTo = result.name
      result.phone()
    });    
  },
})
```

The function gets all the NPCs flagged as contacts, and uses them to produce a menu. I have chosen `showMenuDiag` but others can be found [here](https://github.com/ThePix/QuestJS/wiki/user-Input#menus). The callback function does a couple of checks,then sets `player.onPhoneTo` and calls the "phone" function of the NPC.

### Supporting the side pane

Later on we will look at how to implement a phone for the side pane only; what about side pane together with text input

First we need a new inventory to show the NPC is on the phone to. Yo might want to create your own array of inventories; I am just tagging this onto the existing one:

```javascript
settings.inventoryPane.push(
  {name:'On Phone To', alt:'onPhoneTo', test:function(item) { return item.name === player.onPhoneTo  } }
)
```

For each NPC, add this function:

```javascript
  verbFunction:function(list) {
    if (!this.isHere()) list.shift()
  },
```

This will remove "Look at" from the list of verbs if the NPC is not here.

Be aware of one limitation. If the player enters the same room as the NPC whilst on the phone, the call will continue. The NPC will appear in both the "On phone to" list and the "In the room" list - which I think is okay. However, if the user clicks one, the verbs will appear for both, which is not so good. One way around that is to stop the player getting to that room. Another is to terminate the call when the player enters the same room.

```javascript
settings.afterEnter = function() {
  if (player.onPhoneTo && w[player.onPhoneTo].loc === player.loc) {
    hangUp()
  }
}
```

# Side-Pane

This is a completely different approach, and we are starting from scratch, and though I will be referring back, you do not need to have read the above.

We will start from the phone object, and this time, it will not be possible to drop it.

