If you have NPCs you are likely to want to let the player give items to them. The NPC says he will help if the player gets the MacGuffin; the player gets it, now she has to give it to him.

By default, Quest will let the player hand any item that is currently held to an NPC, or to ask any NPC to give an item he is carrying to the player, or indeed to ask any NPC to give anything to any other NPC. However, what we really want is to have the NPC or item or game world react to the action.

The only real complication is deciding who or what gets to decide what that will be: the giver, the receiver or the item.

You have the choice of any of the them. Quest will check the receiver first, then the giver, then the item, before falling back on the default.

name|on|parameters
---|---|---
giveToReaction|receiver|item, multiple, giver
giveFromReaction|giver|item, multiple, receiver
giveItemReaction|item|multiple, giver, receiver

This example gives the responsibility to the receiver, which is probably most common. The player could be handing items out to anyone, and it is generally best to let the NPC decide how to handle it.

```javascript
  giveToReaction:function(obj, multiple, char) {
    if (obj !== w.boots || w.tiny_man.bootsState !== 1) {
      return falsemsg("You give {nm:item:the} to the tiny man. 'What'd I want something like that?' he asks.", {item:obj})
    }
    msg("You give the boots to the tiny man. 'I'll get on that as soon as I've done these,' he says.")
    return true
  },
```

This example handles the player asking for something back; this time it is the giver who has the responsibility. Because of the way the game is structured, this NPC can only ever carry this one item, so no need to check others.

```javascript
  giveFromReaction:function(obj, multiple, char) {
    obj.loc = game.player.name
    obj.worn = false
    msg("'Give me the boots,' you say.")
    msg("Patch looks at you in surprise, then sadness. Forlornly he sits on the floor, and slowly pulls off the boots, before handing them to you.")
    return true
  },
```