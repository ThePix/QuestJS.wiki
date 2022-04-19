NPCs are characters in your story. Getting NPCs to act in a realistic way is very difficult, and we are just going to skim the surface here. This page looks at conversations. Quest 6 has four conversation mechanisms built-in.

* [Simple TALK TO](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Simple-TALK-TO)
* [SAY](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Say)
* [ASK and TELL](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Ask-Tell)
* [Dynamic conversations with TALK TO](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Dynamic-conversations)

### Notes

By default, TALK TO and ASK/TELL ABOUT are turned off. This is so Quest can tell the user that these are not part of the game, and not to waste time trying different variations. To turn them on, you just have to set the respective attribute in setting to `false`.

If you are using TALK TO, but not ASK/TELL ABOUT, it is a good idea to change `settings.noTalkTo` to make that clear:

```
settings.noAskTell = "Use TALK TO <character> to talk to people."
settings.noTalkTo = false
```

Conversely, if you are using ASK/TELL ABOUT, but not TALK TO, update NO_TALK_TO. For example:

```
settings.noAskTell = false
settings.noTalkTo = "Use ASK/TELL <character> ABOUT/TO <subject> to talk to people."
```

You might like to look at [this page](http://www.tads.org/t3doc/doc/techman/convbkg.htm); although from the TADS documentation, it is platform neutral, and gives another perspective. Another interesting page [here](https://emshort.blog/how-to-play/writing-if/my-articles/conversation/).

Note that you can allow the player to talk to one NPC who is not present by setting her "onPhoneTo" attribute to the name of the NPC. This is useful for phone conversations, etc.