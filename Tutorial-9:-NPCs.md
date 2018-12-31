... Continued from [Commands](https://github.com/ThePix/QuestJS/wiki/Tutorial-8:-Commands).


NPCs are characters in your story. Getting NPCs to act in a realistic way is very difficult, an we are just going to skim the surface here.

# Conversations

Quest 6 has four conversation mechanisms built-in.

### A Simple String

The first is very simple, just give the character a "speakto" attribute. For example:

```
createItem("Mary",
  NPC(true),
  { loc:"lounge", examine:"An attractive young lady.", properName:true,
    speakto:"You say 'Hello,' to Mary, and she replies in kind.",
  }
);
```

Note that "properName" is set to `true`, so Quest knows know to put "the" or "a" before her name.

This is a bit dull, if the player repeated does TALK TO MARY, they will just be saying hello to each other all the time.

### A Fairly Simple Function

We can make the "speakto" attribute a function, and have it print something different every time (at least, as many as the author is willing to write). Quest will automatically do the counting in the "speaktoCount" attribute, so the function can just that with a `switch`. Here is an example:

```
createItem("Mary",
  NPC(true),
  { loc:"lounge", examine:"An attractive young lady.", properName:true,
    speakto:function() {
      switch (this.speaktoCount) {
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

### Ask/about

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

### Dynamic menus

