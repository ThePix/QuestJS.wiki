_By default, this feature is turned off. To turn it on, go to the setting.js file, and find the NO_ASK_TELL constant. Set it to be false._

```
const NO_ASK_TELL = false;
```

One approach to conversations is to allow the player to ask the NPC about each topic, in the form ASK MARY ABOUT THE GARDEN. By default, Quest will just response that the NPC has nothing to say on the subject, but we can give Mary some opinions by giving her an "askoptions" attribute.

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

You can also do TELL/ABOUT in just the same way.

If you choose to do this you should give the player some big hints about what an NPC should be asked about to complete the game AND try to cover all reasonable options. This makes this perhaps the most work, but it is properly open-ended, in the spirit of a parser game (unlike dynamic conversations, which are more in the spirit of a game book).