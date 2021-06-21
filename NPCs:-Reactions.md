One way to give life to an NPC is to have him react to the world around him. If the player appears wearing a fancy hat, have the NPC react to it.

We can do that through a function or an array attribute called `reactions`. By default this will be checked each round the NPC is in the same room as the player. If you want it to happen even when not in the same location:

```javascript
settings.npcReactionsAlways = true
```


### The `reactions` array

Alternatively, you can set this up as an array of dictionaries, with each entry in the array being a different reaction.

Each reaction has a "name", a "test", an "action" and (optionally) an "override". The "test" and "action" attributes should be functions taking a parameter, the NPC; "override" attribute, if present, should be an array of strings. The "name" attribute is just a string used by the reaction system to identify each reaction. If an NPC has several reactions with the same name, only one will ever get used - this can be useful!

If the NPC is present, Quest will go through each reaction in the dictionary. If the reaction has already been used, it will be skipped. Otherwise, the test is run, and if it returns `true`, the action will be run and any reactions listed in override will be flagged as completed as well as this one. Only one action will be used per turn per character - the first in the list that returns true from its "test" function.

In this example, two reactions are set. The two test functions determine if the reaction will be used, whilst the action functions do the work of the reaction. The parameter in "test" and "action" can be omitted when not used, the second "action" uses it to illustrate how to do so.

Note that the "bigHat" reaction takes priority, it overrides "smallHat". If the first reaction fires, it will override the second, so Mary will never comment on the small hat if she sees the player wearing the big hat first. The reaction that takes priority must appear earlier in the list.

```javascript
    reactions:[
      {
        name:'bigHat',
        test:function() {
          return game.player.getOuterWearable("hat") === w.bigHat
        },
        action:function() { 
          msg("'Wow, what a great hat,' Mary says.") 
        },
        override:"smallHat",
      },

      {
        name:'smallHat',
        test:function() {
          return game.player.getOuterWearable("hat") === w.smallHat
        },
        action:function(npc) {
          msg("'What a lovely hat,' " + lang.getName(npc) + " says.") 
        },
      },
    ],
```

If there is a reaction, you may want to call pause() on the NPC to stop him doing anything else this turn.


### The `reactions` function

​For ultimarcontrol, Yy
u can use it to test the state of the player or world, and have the NPC react. For example, if the player puts on a hat, this function could check if the player is wearing it; if she is, a comment is made and a flag set (so it only happens once).