You need to use a special template for the player object and all your NPCs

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




### Useful Attributes

_modifyIncomingAttack(attack):_ This function is run when a character receives an attack; it could be used to make the character immune to fire, for example.

_modifyOutgoingAttack(attack):_ This function is run when a character makes an attack; it could be used to make the character super strong, for example. The default version sets the offensiveBonus in the attack; if you add your own, remember to do that yourself.

_getEquippedWeapon():_ A function that returns the currently equipped weapon. By default it returns the NPC itself, as it is usually more convenient to put the weapon stats on the creature (and if that is done, there is no need to give the NPC the WEAPON template). For the player, if she is unarmed, it will return the special object `w.weapon_unarmed` for an unarmed attack. It should always return _something_ that has the right set of attributes.

_getEquippedShield():_ A function that returns the currently equipped shield, or `null` if there is none.

_isHostile():_ A function that returns whether the NPC is currently hostile. The default function just returns `true`, so all NPCs are hostile all of the time.

_getArmour():_ Returns the value of the "armour" attribute by default, but RPG_PLAYER does it by totally armour worn and dividing by 10. Generally you will not want to set this, but you might need to use it.

_activeEffects:_ As with items, you can give the player and NPC special effects that modify incoming and outgoing attacks. This is a list of strings.

_health:_ The number of hits the character has. At zero, the character is dead.

_maxHealth:_ The character's maximum health. Defaults to the same value as "health" if not set.

_offensiveBonus:_ Attacks made by this character will usually get this added to the "to hit" roll; represents how skilled the character can make an incoming attack.

_defensiveBonus:_ Attacks targeting this character will usually get this taken off the "to hit" roll; represents how readily the character can dodge an incoming attack.

_damage:_ For an NPC, the damage done on a successful attack. This is a string in standard RPG dice notation, such as "36d+2".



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


