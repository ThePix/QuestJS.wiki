NPCs are characters in your story. Getting NPCs to act in a realistic way is very difficult, and we are just going to skim the surface here. This page looks gives an overview of conversations.

QuestJS has four conversation mechanisms built-in.

* [Simple TALK TO](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Simple-TALK-TO)
* [Dynamic conversations with TALK TO](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Dynamic-conversations)
* [ASK and TELL](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Ask-Tell)
* [SAY](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Say)

_These are all about the player striking up a conversation with the NPC. If you want the NPC to say something first, you might want to look at [agendas](https://github.com/ThePix/QuestJS/wiki/NPCs:-Following-an-agenda) and [reactions](https://github.com/ThePix/QuestJS/wiki/NPCs:-Reactions). Indeed "action-driven conversation, where NPCs talk as a reaction to what the player does is valid approach, and could be used instead of all the above._

You need to decide what is right for your game. You can have more than one, but my view is that consistency is best - the user will feel more comfortable if, having established how to talk to one character, she knows how to talk to all the rest.

Simple TALK TO is, as you might imagine, the simplest to implement and the simplest for the player too, but it gives the user no choice in what the player character will say. If NPCs are a minor part of your game, this is probably the best choice.

The dynamic conversations system presents the user with a list of options as dictated by the current situation. This is good for games about relationships, when the NPC changes his or her attitude to the player based on choices made. I think this works well with games with no text input; it feels like the same type of input.

ASK and TELL work well with text input but not at all with hyperlinks and buttons/menus. They are open-ended, so help maintain the illusion the user can type anything... but that means more work for the author to ensure all the options are covered. I suggest ASK and TELL work well for games where the player is investigating something or solving puzzles. They fit well with games based on text input as they are all about typing input.

Using SAY is perhaps the most flexible. Effectively the player character is broadcasting to all NPCs in range, and could say literally anything, so this will be most work to get right. A good use of SAY - and a relatively easy one to implement - would be when saying a magic word has a special effect.


### Notes

#### Does a conversation change the world?

An important design decision is whether a conversation will irrevocably change the world. In a sense this is general issue for a game, but it seems more significant here. Suppose we have a dynamic conversation system, with the user choosing from a menu. Perhaps one choice is to accuse the NPC of murder. Does that change how the NPC regards the player, and shut off other options? If this is a gam about relationships, it would perhaps be best to have this cause the NPC not to like the player, preventing the opportunity for love later in the game. If this is a murder mystery, with a specific goal, you would probably not want a wrong accusation to make that goal unachievable.

#### "onPhoneTo" attribute

Note that you can allow the player to talk to one NPC who is not present by setting her "onPhoneTo" attribute to the name of the NPC. This is useful for phone conversations, etc.

#### Turned off by default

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

#### See also

You might like to look at [this page](http://www.tads.org/t3doc/doc/techman/convbkg.htm); although from the TADS documentation, it is platform neutral, and gives another perspective. Another interesting page [here](https://emshort.blog/how-to-play/writing-if/my-articles/conversation/).