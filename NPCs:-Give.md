If you have NPCs you are likely to want to let the player give items to them. The NPC says he will help if the player gets the MacGuffin; the player gets it, now she has to give it to him.

We can see giving an item as a two step process. The first step involves the giver, and is handled by "getAgreementGive" (and "canManipulate"), which is discussed [elsewhere](https://github.com/ThePix/QuestJS/wiki/NPCs:-Allowing-the-player-to-give-commands).

What we are concerned with here is the second step, the character receiving the item and perhaps reacting, or refusing it. By default, NPCs will refuse any item the player gives him, but the player will accept any item given to her. But you can change that on an item-by-item basis for each character.

This is handled by two attributes, "receiveItems" and "receiveItemsFailMsg". The former is an array Quest will look though for a suitable response. The latter is a string or function that is used if the search fails.

The array, "receiveItems", is made up of dictionaries, each containing an "item" attribute that is a specific item or a "test" that is a function. This entry will be used if the item matches or the test returns true. If there is a match, the function, "f" is run, and the search terminates.

Here is an example for a carrot-obsessed rabbit called Lara. She will grudgingly accept the knife, but rejects anything else that is not a carrot. Note that carrots are clones, so we check the name starts with "carrot" in the second entry.

```
  receiveItemsFailMsg:"'That's not a carrot,' Lara points out.",
  receiveItems:[
    {
      item:w.knife, 
      f:function() { 
        msg("'A knife?' says Lara. 'I guess I could use that... for something?'")
        w.knife.loc = this.name
      }
    },
    {
      test:function(options) {
        return options.item.name.startsWith('carrot')
      },
      f:function(options) { 
        msg("'A carrot!' says Lara with delight, before stuffing it in her mouth. 'So, do you have any more?'")
        delete options.item.loc
      }
    },
  ],
```

The second example is for a character who will accept anything, but has a special response for the book.

```
  receiveItems:[
    {
      item:w.book, 
      f:function() { 
        msg("'Oh!' says Kyle. 'Is this a book?'")
        w.book.loc = this.name
      }
    },
    {
      test:function() { return true },
      f:function(options) { 
        msg("{multi}Done.", options)
        options.item.loc = this.name
      }
    },
  ],
```

The functions here use a single parameter, which is a dictionary with the following name-value pairs (they are named to be consistent with other parts of Quest 6; the last two are for "moveToFrom"):

Name|Description
---|---
item|The item being given
char|The giver
npc|The receiver
toLoc|The receiver's name
fromLoc|The giver's name


### Alternatively...

You can also code your own give function for each character, by giving him his own "handleGiveTo". Note that this is an attribute of the character receiving the item, and will be passed a dictionary with the attributes described above.

It is up to you to check the giver has the item, is willing and able to hand it over, and to handle the receiver dealing with it.

It should return a Boolean indicating success or failure.