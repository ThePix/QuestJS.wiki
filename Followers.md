Sometimes we want an NPC to follow either another NPC, or more often the player.

NOTE: If you want to do this in an agenda, see that [page](https://github.com/ThePix/QuestJS/wiki/NPCs:-Following-an-agenda#agenda-functions). It uses the same attributes, but the commands are different.

To have an NPC follow someone, use the `setLeader` function. In this example, Lara wil follow Kyle.

```
  w.Lara.setLeader(w.Kyle)
```

Behind the scenes, Lara will get her "leaderName" attribute set to "Kyle", and Kyle will have "Lara" added to his "followrs attribute (which is an array of strings).

You can use `getFollowers` on the leader to get a list of followers (the objects, rather than the names).

Use the `unsetLeader` function to stop an NPC following. You _must_ unset a leader before setting a new leader. However, unsetting a leader when there is no leader set will have no effect, so can be used if you are unsure.

```
  w.Lara.unsetLeader()
```
