If you have NPCs you are likely to want to let the player give items to them. The NPC says he will help if the player gets the MacGuffin; the player gets it, now she has to give it to him.

By default, Quest will let the player hand any item that is currently held to an NPC, or to ask any NPC to give an item he is carrying to the player, or indeed to ask any NPC to give anything to any other NPC. However, what we really want is to have the NPC or item or game world react to the action.

The only real complication is deciding who or what gets to decide what that will be: the giver, the receiver or the item. You have the choice of any of the them.

Most functions here use a single parameter, which is a dictionary with the following name-value pairs (they are named to be consistent with other parts of Quest 6; the last two are for "moveToFrom"):

Name|Description
---|---
item|The item being given
char|The giver
npc|The receiver
toLoc|The receiver's name
fromLoc|The giver's name


### The Giver

The player is asking the NPC to do something, so we use "getAgreementGive" to determine if she will do it or not, as described [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Allowing-the-player-to-give-commands).

```javascript
  getAgreementGive:function(obj, npc) {
    if (obj === w.boots) return true
    if (obj === w.rake) return true
    return falsemsg("'I'm not giving that to anyone!' he says.")
  }
```

Once it has been deermined that the NPC is agreeable, by default, Quest will print a message and transfer the item from the giver to the receiver. However, you can do that yourself by giving the giver a "giveItem" function. Remember that it has to give a message and transfer the item.

In this example, the NPC can be asked to give the boots to the player. Our "getAgreementGive" function means there are only two items the NPC is willing to give, and each is handled individually (and only the one is shown). The game is set up so the NPC can only give it to the player - he can never be in the same room as another NPC.

```javascript
  giveItem:function(options) {
    if (options.item === w.boots) {
      options.item.moveToFrom(options)
      options.item.worn = false
      msg("'Give me the boots,' you say.")
      msg("He looks at you in surprise, then sadness. Forlornly he sits on the floor, and slowly pulls off the boots, before handing them to you. You cannot look at his face without feeling guilty.")
      return true
    }
    //...
  },
```

### The receiver

Quest will check if the receiver is willing to accept the item after checking the giver is willing to hand it over. If this example, the NPC will refuse the boots, but accept anything else.

```javascript
  testGive:function(options) {
    if (options.item === w.boots) return falsemsg("'I don't want any smelly boots!'")
    return true
  }
```

If the giving goes ahead, the receiver can react to it with their "afterGive" function. Remember the user has already seen a message saying it has happened, and the item is now with the giver. In this example, the NPC will become happier when given flowers, and her attraction to the giver will be increased.

```javascript
  afterGive:function(options) {
    if (options.item === w.flowers) {
      this.happiness += 10
      this['attraction_to_' + options.char.name] += 20
    }
  }
```

### The item

The item gets no choice about whether it is given or not. If it can be picked up, we assume it can be handed to another NPC.

It can, however, react to being given, if it has an "afterBeingGiven" function. Let us suppose the item curses all who hold it.

```javascript
  afterBeingGiven:function(options) {
    options.npc.cursed = true
  }
```

Note that if the curse was only on those who are currently holding the item, it would probably be better to test who is holding it as required, rather than setting an attribute, as there is no chance of getting out of sync. Here we assume everyone who has every touched the item is cursed.