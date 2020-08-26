NPCs are characters in your story. Getting NPCs to act in a realistic way is very difficult, and we are just going to skim the surface here. This page looks at conversations. Quest 6 has four conversation mechanisms built-in.

* [Simple TALK TO](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Simple-TALK-TO)
* [SAY](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Say)
* [ASK and TELL](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Ask-Tell)
* [Dynamic conversations with TALK TO](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Dynamic-conversations)

### Notes

By default, TALK TO and ASK/TELL ABOUT are turned off. This is so Quest can tell the player that these are not part of the game, and not to waste time trying different variations. To turn them on, you just have to set the respective attribute in setting to `false`.

If you are using TALK TO, but not ASK/TELL ABOUT, it is a good idea to change `settings.noTalkTo` to make that clear:

```
settings.noAskTell = "Use TALK TO &lt;character&gt; to talk to people."
settings.noTalkTo = false
```

Conversely, if you are using ASK/TELL ABOUT, but not TALK TO, update NO_TALK_TO. For example:

```
settings.noAskTell = false
settings.noTalkTo = "Use ASK &lt;character&gt; ABOUT &lt;subject&gt; to talk to people."
```

