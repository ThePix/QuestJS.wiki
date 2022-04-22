_You need to use a special template for the player object and all your NPCs._

Go [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Introduction) for the introduction to RPG.

### RPG_PLAYER

This should be used for the player rather than the normal PLAYER template. It combines PLAYER and RPG_TEMPLATE.

```javascript
createItem("me", RPG_PLAYER(), {
  loc:"practice_room",
  regex:/^(me|myself|player)$/,
  health:100,
  offensiveBonus:3,
  spellCasting:2,
  examine:"Just a regular spell-slinging guy.",
})
```


### RPG_NPC

This (or one of the several templates that are derived from it) should be used for all NPCs - including any monsters -  rather than the normal NPC template. It combines NPC and RPG_TEMPLATE, and can be sent a Boolean, `true` if female, `false` if male (but as with NPC you can override that).

Here is a very simple example. Note that it sets the NPC's health and the damage it does.

```javascript
createItem("goblin", RPG_NPC(false), {
  loc:"practice_room",
  damage:"d8",
  health:40,
  offensiveBonus:1,
  defensiveBonus:2,
  ex:"A rather small green humanoid; hairless and dressed in rags.",
})
```

The RPG module uses "ex" rather than "examine" for NPC descriptions; this allows it to add more information relating to the state of the NPC. For example, if `settings.includeHitsInExamine` is `true`, the user will see the current hits and maximum hits for the NPC.

Note that if this is a function, it must return a string, rather than display it itself (like location descriptions).

If the NPC is dead or asleep, Quest will append a comment. Alternatively you can give an NPC an "exDead" or "exAsleep" description.

There are specialised templates described [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Systema-Naturae).



### Setting A Guard On An Exit

Use the "setGuard" function of an NPC to have it guard an exit from a location. It takes three arguments - the location, the direction and an optional string that describes the NPC reacting to the player trying to use the exit.

```javascript
w.orc.setGuard(w.practice_room, "east", "The orc looks at {nm:char:the} suspiciously.")
```

The player will be unable to use the exit while the NPC is in place. If the NPC moves to another location or is dead, the player will be able to use it. Note that there is nothing to stop the player coming the other way, as that uses a different exit.

You can give an NPC a "guardingReaction" function attribute. This will fire when the player tries to use the exit, and will be sent the player object (or character, if another character moving), and the exit.


### Setting A Guard On An Item

To have the NPC guard an item, a rather different approach works best. In this case, you are better giving the NPC an agenda.

```javascript
w.orc.agenda = ['guardScenery:tapestry:The orc draws his sword.', 'basicAttack']
```

This relies on the item being flagged as scenery. The guard will attack when the item in question no longer has the scenery tag - that is to say, when it gets picked up.


### Looting the Dead

An important part of any RPG seems to be looting the dead. The RPG library adds a SEARCH command to handle that. If the NPC is alive and awake, the `lang.searchAlive` response is given and the command fails. If the NPC has a "search" attribute, the command will use that, otherwise, if there is default action is set in `settings.defaultSearch` it will use that, otherwise it will just report that nothing is found. Repeatedly searching the same NPC will just give a message saying nothing more is set.

There are, therefore, two approaches you can take to handling searching, and you can use both in the same game. You can  set `settings.defaultSearch` function to handle it across all your NPCs, and you can also override the "search" function attribute on a specific NPC.

You could set up the "search" attribute like this. This simple example just adds 9 to the money of the character doing the searching (it could be another NPC), and then tells the player.

```
  search:function(options) {
    player.money += 9
    msg("You find 9 gold coins on the body.")
  },
```

This version allows for NPCsto search bodies too.

```
  search:function(options) {
    options.char.money += 9
    msg("{nv:char:find:true} 9 gold coins on the body.", options)
  },
```

Your `settings.defaultSearch` might look like this. I am adding the amount of gold found to the `options` so it can be access by the text processor, and making the amount at least 2 so I do not have to worry about coin/coins.

```
  settings.defaultSearch = function(npc, options) {
    options.gp = random.int(2,10)
    options.char.money += options.gp
    log(options)
    msg("{nv:char:find:true} {number:gp} gold coins on the body.", options)
  }
```

You could have this vary depending on the "level" or "maxHealth" of the npc, have a small chance of a magic item, or any amount of other clutter.

Note that you can check the "searched" attribute of an NPC to see if he has already been searched.



### Useful Attributes

Name|Type|Comments
---|---|---
ex|string or function|Use this for the NPCs descripotion instead of examine, to allow Quest to append tactical data. If a function, it should return the description as a string, rather than printing it itself.
exDead|string|Description to use when dead.
exAsleep|string|Description to use when asleep.
damage|string|For an NPC, the damage done on a successful attack. This is a string in standard RPG dice notation, such as "36d+2".
modifyIncomingAttack|function|This function is run when a character receives an attack; it could be used to make the character immune to fire, for example. Takes the attack as the parameter.
modifyOutgoingAttack|function|This function is run when a character makes an attack; it could be used to make the character super strong, for example. The default version sets the offensiveBonus in the attack; if you add your own, remember to do that yourself. Takes the attack as the parameter.
getEquippedWeapon|function|Returns the currently equipped weapon. By default it returns the NPC itself, as it is usually more convenient to put the weapon stats on the creature (and if that is done, there is no need to give the NPC the WEAPON template). For the player, if she is unarmed, it will return the special object `w.weapon_unarmed` for an unarmed attack. It should always return _something_ that has the right set of attributes.
getEquippedShield|function|Returns the currently equipped shield, or `null` if there is none.
isHostile|function|Returns whether the NPC is currently hostile. The default function just returns `true`, so all NPCs are hostile all of the time.
getArmour|function|Returns the value of the "armour" attribute by default, but RPG_PLAYER does it by totally armour worn and dividing by 10. Generally you will not want to set this, but you might need to use it.
attackPattern|array of strings|When attacked, a skill will usually be randomly selected from this list of skill names. 
activeEffects|array of strings|As with items, you can give the player and NPC special effects that modify incoming and outgoing attacks.
health|number|The number of hits the character has. At zero, the character is dead.
maxHealth|number|The character's maximum health. Defaults to the same value as "health" if not set.
offensiveBonus|number|Attacks made by this character will usually get this added to the "to hit" roll; represents how skilled the character can make an incoming attack.
defensiveBonus|number|Attacks targeting this character will usually get this taken off the "to hit" roll; represents how readily the character can dodge an incoming attack.
pursueToAttack|function|Used by the agenda item "ongoingAttack"; if set, the NPC will potentially chase the player to adjacent locations to continue the fight (you can set it to `rpg.pursueToAttack` to do that).
aggressive|Boolean|
allegiance|string|Defaults tyo "foe". Set to "friend" to have the NPC fight with the player. You could potentially split enemies into different teams too.
element|string|You can give an element, such as fire or earth, to an NPC.
beast|Boolean|Flag this as a beast.
fey|Boolean|Flag this as fey, such as a pixie.
msgDeath|string|Used when the thing dies.
poisonImmunity|Boolean|
msgPoisonImmunity|string|Used when a poisoned weapon is used and the poison is ignored.
unillusionable|Boolean|
unillusion|function|
noCorpse|Boolean|When the thing dies, there are no remains.
