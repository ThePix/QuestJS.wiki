If the player attacks one goblin, we would expect the others in the location to join the battle. To make this happen, QuestJS has a broadcast feature. It looks like this:

```javascript
rpg.broadcast('guards', 'attack', 'guard1')
```

This sends an "attack" message to all NPCs in the "guard" group, from "guard1".

Here is how you would use it for an NPC. The important attributes are "signalGroups" and "afterAttack". The former is a list of groups this  NPC belongs to; he will receive signals sent to any of these groups. The latter attribute, "afterAttack", is a function that will fire when he is attacked; if that happens he will broadcast an "attack" message to everyone in the "guards" group.

```javascript
createItem("goblin", RPG_NPC(false), {
  loc:"practice_room",
  damage:"d8",
  health:40,
  signalGroups:['guards'],
  afterAttack:function() { rpg.broadcast('guards', 'attack', this.name) },
  examine:"An example of a simple monster.",
})
```

There are four built-in messages, "test", "alert" (sets "alert" to true), "wake" (sets "asleep" to false) and "attack" (sets "attitude" to `rpg.BELLIGERENT_HOSTILE`). These are universal. You can add your own messages by adding them to `rpg.signalResponses`.

```javascript
  rpg.signalResponses.explode = function() {
    msg("It explodes.")
    rpg.destroy(this)
  }
```

You can also set responses on a local basis, specific to an NPC.

```javascript
createItem("goblin", RPG_NPC(false), {
  loc:"practice_room",
  damage:"d8",
  health:40,
  signalGroups:['guards'],
  afterAttack:function() { rpg.broadcast('guards', 'attack', this.name) },
  signalResponses:{
    wake:function() {
      msg("He rolls over and goes back to sleep.")
    },
  },  
  examine:"An example of a simple monster.",
})
```