Sometimes we want an NPC to follow either another NPC, or more often the player.

NOTE: If you want to do this in an agenda, see that [page](https://github.com/ThePix/QuestJS/wiki/NPCs:-Following-an-agenda#agenda-functions). It uses the same attributes, so is fully compatible, but the commands are in the agenda so are different.


### Following with a command

The player can ask an NPC to follow her with [NPC], FOLLOW ME or TELL [NPC] TO FOLLOW ME. To stop the NPC following, use [NPC], STOP FOLLOWING ME or TELL [NPC] TO WAIT HERE, etc.

You can use "getAgreement" or "getAgreementFollow" to have the NPC decide whether or not to follow the player; this is discussed more [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Allowing-the-player-to-give-commands).


### Handling in code

_Behind the scenes, the commands use these functions too._

To have an NPC follow someone, use the `setLeader` function. In this example, Lara will follow Kyle.

```javascript
  w.Lara.setLeader(w.Kyle)
```

Lara will get her "leaderName" attribute set to "Kyle", and Kyle will have "Lara" added to his "followers" attribute (which is an array of strings).

You can use "getFollowers" on the leader to get a list of follower objects, rather than the names.

Use the "setLeader" function without a paramter to stop an NPC following. Unsetting a leader when there is no leader set will have no effect, so can be used if you are unsure. It is also safe to set a new leader when there is already one set.

```javascript
  w.Lara.setLeader()
```

You can give an NPC a "testFollowTo" function attribute, which can be used to stop the NPC going in certain rooms. There is an example [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Allowing-the-player-to-give-commands#note-on-following).