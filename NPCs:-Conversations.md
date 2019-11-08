NPCs are characters in your story. Getting NPCs to act in a realistic way is very difficult, an we are just going to skim the surface here. This page looks at conversations. Quest 6 has four conversation mechanisms built-in.

### A Simple String

The first is very simple, just give the character a "talkto" attribute. For example:

```
createItem("Mary",
  NPC(true),
  { loc:"lounge", examine:"An attractive young lady.", properName:true,
    talkto:"You say 'Hello,' to Mary, and she replies in kind.",
  }
);
```

Note that "properName" is set to `true`, so Quest knows know to put "the" or "a" before her name.

This is a bit dull, if the player repeated does TALK TO MARY, they will just be saying hello to each other all the time.

### A Fairly Simple Function

We can make the "talkto" attribute a function, and have it print something different every time (at least, as many as the author is willing to write). Quest will automatically do the counting in the "talktoCount" attribute, so the function can just that with a `switch`. Here is an example:

```
createItem("Mary",
  NPC(true),
  { loc:"lounge", examine:"An attractive young lady.", properName:true,
    talkto:function() {
      switch (this.talktoCount) {
        case 0 : msg("You say 'Hello,' to Mary, and she replies in kind."); break;
        case 1 : msg("You ask Mary how to get upstairs. 'You know,' she replies, 'I have no idea.'"); break;
        case 2 : msg("'Where do you sleep?' you ask Mary."); msg("'What's \"sleep\"?'"); break;
        default: msg("You wonder what you can talk to Mary about."); break;
      }
    },
  }
);
```

> Note that JavaScript `switch` statements need a `break` at the end of every case (otherwise the next one also get done).


### Say

A superficially simple approach is to allow the player to type SAY and whatever phrase she wants.

> SAY HELLO

That is easy to implement, but getting it to trigger something in game is not so simple. The first issue is who responds if there are a crowd of NPCs present. The built-in SAY command decides this by going through everything in the game, and running its `sayCanHear` function if it has one. By default, all NPCs have one that will `true` if the NPC is in the same room as the player (but you could modify it for an NPC so he is also included if he is in the next room and the player shouts).

Next Quest will see who has the highest `sayPriority`. Whoever is highest gets to respond first, with their `sayResponse` function. If this returns `true`, we are done. Otherwise, we pass the honour on to the next NPC. What this means is that we try each NPC present until we find one who wants to respond to the phrase.

The next issue is responding to a phrase. The player could type _anything_; how do we handle that? We cannot. We can only handle a few basics.

We will look at two simple examples, taken from the example game. In the first the character Lara will respond to "hello" or "hi". We only want this to happen once, so we check `sayState`, and increment it if the response is used.

If the character Kyle is present, he will then ask a question. To ensure he gets first chance to respond, we boost his `sayPriority` by setting `setBonus` to 8 (`sayBonus` drops by 1 a turn back to 0). His `sayState` is also modified to flag that his is waiting for a reply.
```
    sayResponse:function(s, verb) {
      if (/^(hi|hello)$/.test(s) && this.sayState === 0) {
        msg("'Oh, hell there,' replies Lara.");
        if (w.Kyle.isHere()) {
          msg("'Have you two met before?' asks Kyle.");
          w.Kyle.sayBonus = 8;
          w.Kyle.sayState = 1;
        }
        this.sayState = 1;
        return true;
      }
      return false
    },
```

This then is Kyle's `sayResponse` function. He only responds if waiting for a reply (`sayState` is 1), and is looking for "yes" or "no".

```
    sayResponse:function(s, verb) {
      if (this.sayState === 1) {
        if (/^(yes)$/.test(s)) {
          msg("'Oh, cool,' says Kyle.");
          w.Kyle.sayBonus = 0;
          return true;
        }
        if (/^(no)$/.test(s)) {
          msg("'Oh, well, Lara, this is Tester, he or she is testing Quest 6,' says Kyle.");
          w.Kyle.sayBonus = 0;
          return true;
        }
      }
      return false
    },
```

In fact, there is a short cut for when an NPC asks a question, so we will do the above using that. The question has to be created as an item, using the QUESTION template, with each answer given in an array called "responses". Each answer needs a "regex" to match again, and a "response" to run when it matches:

```
createItem("kyle_question", QUESTION(), {
  responses:[
    {
      regex:/^(yes)$/,
      response:function() {
        msg("'Oh, cool,' says Kyle.");
      }
    },
    {
      regex:/^(no)$/,
      response:function() {
        msg("'Oh, well, Lara, this is Tester, he or she is testing Quest 6,' says Kyle.");
      }
    },
  ],
});  
```

The character Kyle needs nothing more than that (all the new attributes we added before can be deleted). To ask the question, which was in the character Lara, we modify her "sayResponse" to this (the difference being we now set Kyle's "sayQuestion" to the name of the question object, instead of changing his "sayState"):

```
    sayResponse:function(s, verb) {
      if (/^(hi|hello)$/.test(s) && this.sayState === 0) {
        msg("'Oh, hell there,' replies Lara.");
        if (w.Kyle.isHere()) {
          msg("'Have you two met before?' asks Kyle.");
          w.Kyle.sayBonus = 8;
          w.Kyle.sayQuestion = "kyle_question";
        }
        this.sayState = 1;
        return true;
      }
      return false
    },
```



### Ask/about

By default, this feature is turned off. To turn it on, go to the setting.js file, and find the NO_ASK_TELL constant. Set it to be false.

```
const NO_ASK_TELL = false;
```

An alternative approach is to allow the player to ask the NPC about each topic, in the form ASK MARY ABOUT THE GARDEN. By default, Quest will just response that the NPC has nothing to say on the subject, but we can give Mary some opinions by giving her an "askoptions" attribute.

```
createItem("Mary",
  NPC(true),
  { loc:"lounge", examine:"An attractive young lady.", properName:true,
    askoptions:[
      {regex:/house/, response:"'I like it,' says Mary.", },
      {regex:/garden/, response:"'Needs some work,' Mary says with a sign.", },
    ],
  }
);
```
The response can be a function rather than a string. It would be possible to add new topics as the game progresses, but currently they would not be saved with the game when the player does SAVE.

You can also do Tell/about in just the same way.

If you choose to do this you should give the player some big hints about what an NPC should be asked about to complete the game AND try to cover all reasonable options. This makes this perhaps the most work, but it is properly open-ended, in the spirit of a parser game (unlike dynamic conversations, which are more in the spirit of a game book).

### Dynamic conversations

By default, this feature is turned off. To turn it on, go to the setting.js file, and find the NO_TALK_TO constant. Set it to be false.

```
const NO_TALK_TO = false;
```

A dynamic conversation uses items as conversation topics, with the topics getting displayed and hidden as the game progresses. We do not have to do anything to Mary except ensure she has no "talkto" attribute.

What we need is some topics...
```
createItem("Mary_The_Garden",
  TOPIC(true),
  { loc:"Mary", alias:"What's the deal with the garden?", nowShow:["Mary_The_Garden_Again"],
    script:function() {
      msg("You ask May about the garden, but she's not talking.");
    },
  }
);

createItem("Mary_The_Garden_Again",
  TOPIC(false),
  { loc:"Mary", alias:"Seriously, what's the deal with the garden?",
    script:function() {
      msg("You ask May about the garden, but she's STILL not talking.");
    },
  }
);

createItem("Mary_The_Weather",
  TOPIC(true),
  { loc:"Mary", alias:"The weather",
    script:function() {
      msg("You talk to Mary about the weather.");
    },
  }
);
```
Each topic is an item, with the TOPIC template, which should be sent `true` if it is visible from the start. Its "loc" attribution has to be start to the name of the NPC, and the "alias" attribute to what the player will see in the menu of conversation choices. The script function will be run if the player chooses that option (an extra option will be added allowing the player to choose none of the above).

The "nowShow" attribute is an array of topic names that should be available after this topic has been used. Conversely, "nowHide" can be used to hide other topics (this is not limited to the NPC; topics for other NPCs can also be shown and hidden). By default a topic is hidden after use, set "hideAfter"to `false` to stop that.

A topic will only be offered to the player if its location is the NPC, and the `isTopicVisible` function is used to determine that. By default this is whether the `loc` attribute is equal to the NPC name, `showTopic` is `true` and `hideTopic` is `false`, but you can add further conditions to determine exactly when a topic is available by giving it a custom `isTopicVisible` function.

In the example below, the second line has four conditions, the first three are the defaults just described; the fourth further checks if the NPC is at s specific locations; the topic will only be displayed if she is.
```
    isTopicVisible:function(char) {
      return this.showTopic && !this.hideTopic && char === this.loc && char.isAtLoc("kitchen");
    },
```
Note that dynamic conversations can use either hyperlinks or drop-down menus, depending on the setting of USE_DROPDOWN_FOR_CONV in settings.js.

```
const USE_DROPDOWN_FOR_CONV = true;
```
While hyperlinks might look better, a dropdown can be used without a mouse, and may be better for the visually impaired (though that needs to be confirmed).


### Notes

If you are using TALK TO, but not ASK/TELL ABOUT, it is a good idea to change the NO_ASK_TELL constant to make that clear. Conversely, if you are using ASK/TELL ABOUT, but not TALK TO, update NO_TALK_TO. For example:

```
const NO_TALK_TO = "Use ASK &lt;character&gt; ABOUT &lt;subject&gt; to talk to people."
```

This will mean the player will get a message telling her this feature is not part of your game, and so will not waste time trying different combinations on different characters to get them to talk.
