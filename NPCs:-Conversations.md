NPCs are characters in your story. Getting NPCs to act in a realistic way is very difficult, and we are just going to skim the surface here. This page looks at conversations. Quest 6 has four conversation mechanisms built-in.

* [Simple TALK TO](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Simple-TALK-TO)
* [SAY](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Say)
* [ASK and TELL](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Ask-Tell)
* [Dynamic conversations with TALK TO](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Dynamic-conversations)

### Notes

If you are using TALK TO, but not ASK/TELL ABOUT, it is a good idea to change the NO_ASK_TELL constant to make that clear. Conversely, if you are using ASK/TELL ABOUT, but not TALK TO, update NO_TALK_TO. For example:

```
const NO_TALK_TO = "Use ASK &lt;character&gt; ABOUT &lt;subject&gt; to talk to people."
```

This will mean the player will get a message telling her this feature is not part of your game, and so will not waste time trying different combinations on different characters to get them to talk.
