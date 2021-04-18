One way to give life to an NPC is to have him react to the world around him. If the player appears wearing a fancy hat, have the NPC react to it.

We can do that through a function or a dictionary.

### The `reactions` function

This system revolves around a function attribute called `reactions`. This will be called each round the NPC is in the same room as the player. You can use it to test the state of the player or world, and have the NPC react. For example, if the player puts on a hat, this function could check if the player is wearing it; if she is, a comment is made and a flag set (so it only happens once).


### The `reactions` dictionary

Alternatively, you can set this up as a dictionary of dictionaries. Each entry in the top dictionary is a different reaction. Each reaction has a test, an action and (optionally) an override (test and action should be functions, override a string). If the NPC is present, Quest will go through each reaction in the dictionary. If it has already been used, it will be skipped. Otherwise, the test is run, and if it returns `true`, the action will be run and any reactions listed in override (separated with spaces) will be flagged as completed as well as this one.

In this example, two reactions are set. The two test functions determine if the reaction will be used, whilst the action functions do the work of the reaction. Note that the "bigHat" reaction takes priority, it overrides "smallHat". If the first reaction fires, it will override the second, so Mary will not comment on the small hat if she sees the player wearing the big hat first. The reaction that takes priority must appear in the list before any reaction it can override, otherwise you may see both in the same turn (though in this case the test conditions would not allow that).

```javascript
    reactions:{
      bigHat:{
        test:function() { return game.player.getOuterWearable("hat") === w.bigHat; },
        action:function() { msg("'Wow, what a great hat,' Mary says.") },
        override:"smallHat",
      },
      smallHat:{
        test:function() { return game.player.getOuterWearable("hat") === w.smallHat; },
        action:function() { msg("'What a lovely hat,' Mary says.") },
      },
    },
```

If there is a reaction, you may want to call pause() on the NPC to stop him doing anything else this turn.