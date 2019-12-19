_By default, this feature is turned off. To turn it on, go to the setting.js file, and find the NO_ASK_TELL constant. Set it to be false._

```
const NO_ASK_TELL = false;
```

One approach to conversations is to allow the player to ask the NPC about each topic, in the form ASK KYLE ABOUT THE GARDEN. By default, Quest will just response that the NPC has nothing to say on the subject, but we can give Kyle some opinions by giving him an "askoptions" attribute.

```
createItem("Kyle", NPC(false),
{ 
  loc:"lounge",
  examine:"A grizzly bear. But cute.", 
  properName:true,
  askoptions:[
    {
      test:function(p) { return p.text.match(/house/); }, 
      msg:"'I like it,' says Kyle.",
    },
    {
      test:function(p) { return p.text.match(/garden/); },
      msg:"'Needs some work,' Kyle says with a sign.",
    },
    {
      test:function(p) { return p.text.match(/garden/); },
      msg:"'I'm giving up hope of it ever getting sorted,' Kyle says.",
    },
    {
      msg:"Kyle has no interest in that.",
      failed:true,
    }
  ],
});
```

Each response is a dictionary, with a "test" and either a "msg" or a "script". The test should be a function that return a Boolean; if `true` this response is the one used. If it is used, the optional function "script" will be called, and the the optional string "msg" will be printed. 

The "test" and "script" functions are sent a dictionary parameter, with the values: "text" (what the player typed), "actor" (this character) and "action" (either "tell" or "ask").

The last entry has no "test"; this is the default that gets used when all else fails. Note that it has "failed" set to true, so this will count as a failed turn to the player.

It would be possible to add new topics as the game progresses, but currently they would not be saved with the game when the player does SAVE. A better way is to test the game progress in the "test" function. In the example below, another option is added; this will be used if the text matches AND the garden has been fixed. If the garden has not been fixed, it will fall through to the next option.

A counter has also been added, together with another entry, so there is less repetition (and this also has a "script")./ The regular expression in the first option has been expanded so it will match "house" or "home".

```
createItem("Kyle", NPC(false),
{ 
  loc:"lounge",
  examine:"A grizzly bear. But cute.", 
  properName:true,
  askoptions:[
    {
      test:function(p) { return p.text.match(/(house|home)/); }, 
      msg:"'I like it,' says Kyle.",
    },
    {
      test:function(p) { return p.text.match(/garden/) && w.garden.fixed; },
      msg:"'Looks much better now,' Kyle says with a grin.",
    },
    {
      test:function(p) { return p.text.match(/garden/) && w.Kyle.needsWorkCount === 0; },
      msg:"'Needs some work,' Kyle says with a sign.",
      script:function(p) { w.Kyle.needsWorkCount++; },
    },
    {
      test:function(p) { return p.text.match(/garden/); },
      msg:"'I'm giving up hope of it ever getting sorted,' Kyle says.",
    },
    {
      msg:"Kyle has no interest in that.",
      failed:true,
    }
  ],
  needsWorkCount:0,
});
```

### Topics

The player can use the TOPICS command to see some suggested topics for a character.

> TOPICS KYLE

To be included in the list, a topic must be given a name. In the below example, the TOPICS command will pick up the two topics "House" and "Garden". Note that a topic will be suggested whether the game state would allow it or not (it cannot test to see if that is the case as it cannot match the text).

```
  askoptions:[
    {
      name:"House",
      test:function(p) { return p.text.match(/(house|home)/); }, 
      msg:"'I like it,' says Kyle.",
    },
    {
      name:"Garden",
      test:function(p) { return p.text.match(/garden/) && w.garden.fixed; },
      msg:"'Looks much better now,' Kyle says with a grin.",
    },
    {
      test:function(p) { return p.text.match(/garden/) && w.Kyle.needsWorkCount === 0; },
      msg:"'Needs some work,' Kyle says with a sign.",
      script:function(p) { w.Kyle.needsWorkCount++; },
    },
    {
      test:function(p) { return p.text.match(/garden/); },
      msg:"'I'm giving up hope of it ever getting sorted,' Kyle says.",
    },
    {
      msg:"Kyle has no interest in that.",
      failed:true,
    }
  ],
```

To have the TOPICS command change dynamically, give you NPCs their own custom "topics" function.


### Notes

By default, Quest will report that the player is asking the question, and then resolve the response, if any. To disable that, set GIVE_PLAYER_ASK_TELL_MSG to `false` in settings.js.

You can also do TELL/ABOUT in just the same way.

If you choose to do this you should give the player some big hints about what an NPC should be asked about to complete the game AND try to cover all reasonable options. This makes this perhaps the most work, but it is properly open-ended, in the spirit of a parser game (unlike dynamic conversations, which are more in the spirit of a game book).