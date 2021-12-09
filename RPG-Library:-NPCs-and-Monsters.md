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

This should be used for all NPCs (including any monsters) rather than the normal NPC template. It combines NPC and RPG_TEMPLATE, and can be sent a Boolean, `true` if female, `false` if male (but as with NPC you can override that).

Here is a very simple example.

```javascript
createItem("goblin", RPG_NPC(false), {
  loc:"practice_room",
  damage:"d8",
  health:40,
  ex:"A rather small green humanoid; hairless and dressed in rags.",
})
```

The RPG module uses "ex" rather than "examine" for NPC descriptions; this allows it to add more information relating to the state of the NPC. For example, if `settings.includeHitsInExamine` is `true`, the user will see the current hits and maximum hits for the NPC.

Note that if this is a function, it must return a string, rather than display it itself (like location descriptions).

If the NPC is dead or asleep, Quest will append a comment. Alternatively you can give an NPC an "exDead" or "exAsleep" description.




### Useful Attributes

_modifyIncomingAttack(attack):_ This function is run when a character receives an attack; it could be used to make the character immune to fire, for example.

_modifyOutgoingAttack(attack):_ This function is run when a character makes an attack; it could be used to make the character super strong, for example. The default version sets the offensiveBonus in the attack; if you add your own, remember to do that yourself.

_getEquippedWeapon():_ A function that returns the currently equipped weapon. By default it returns the NPC itself, as it is usually more convenient to put the weapon stats on the creature (and if that is done, there is no need to give the NPC the WEAPON template). If the player is unarmed, it will return the special object `w.weapon_unarmed` for an unarmed attack.

_getEquippedShield():_ A function that returns the currently equipped shield, or `null` if there is none.

_isHostile():_ A function that returns whether the NPC is currently hostile. The default function just returns `true`, so all NPCs are hostile all of the time.

_getArmour():_ Returns the value of the "armour" attribute by default (but RPG_PLAYER does it by totally armour worn and dividing by 10).

_activeEffects:_ As with items, you can give the player and NPC special effects that modify incoming and outgoing attacks. This is a list of strings.

_health:_ The number of hits the character has. At zero, the character is dead. Quest will set a "maxHealth" attribute automatically with the same value.

_offensiveBonus:_ Attacks made by this character will usually get this added to the "to hit" roll; represents how skilled the character can make an incoming attack.

_defensiveBonus:_ Attacks targeting this character will usually get this taken off the "to hit" roll; represents how readily the character can dodge an incoming attack.

_damage:_ For an NPC, the damage done on a successful 



### Setting A Guard On An Exit

Use the "setGuard" function of an NPC to have it guard an exit from a location. It takes three arguments - the location, the direction and an optional string that describes the NPC reacting to the player trying to use the exit.

```javascript
w.orc.setGuard(w.practice_room, "east", "The orc looks at {nm:char:the} suspiciously.")
```

The player will be unable to use the exit while the NPC is in place. If the NPC moves to another location or is dead, the player will be able to use it. Note that there is nothing to stop the player coming the other way.

You can give an NPC a "guardingReaction" function attribute. This will fire when the player tries to use the exit, and will be sent the player object (or character, if another character moving), and the exit.


### Setting A Guard In An Item

To have the NPC guard an item, a rather different appriach works best. In this case, you are better giving the NPC an agenda.

```javascript
w.orc.agenda = ['guardScenery:tapestry:The orc draws his sword.', 'basicAttack']
```

This relies on the item being flagged as scenery. The guard will attack when the item in question no longer has the scenery tag - that is to say, when it gets picked up.


### Attack options

You can give an NPC attack options using its "attackPattern" attribute, an array of strings. Quest will pick one of these at random for each attack. If an attack sets the NPC's "nextAttack", the named skill or spell will be used instead.

In this example, four spells are set up (none of which do anything!). The orc is set to use one of the first three at random. The third, if used, will make the orc use the fourth in the next turn.

```JavaScript
  new Spell("Test attack 1", {
    primarySuccess:"Test attack one was performed",
  })
  new Spell("Test attack 2", {
    primarySuccess:"Test attack two was performed",
  })  
  new Spell("Test attack 3A", {
    primarySuccess:"Test attack three was prepared",
    afterUse:function(attack) {
      attack.attacker.nextAttack = "Test attack 3B"
    }
  })  
  new Spell("Test attack 3B", {
    primarySuccess:"Test attack three was performed",
  })  
  
  w.orc.attackPattern = ['Test attack 1', 'Test attack 2', "Test attack 3A"]
```

You can further refine how a skill or spell is chosen by overriding the "performAttack" of the NPC. This shows the basics:

```JavaScript
  res.performAttack = function(arr) {
    const target = w[this.target]
    if (target.dead) return true

    let skill
    skill = myCustomSkill  // modify as you please!
    Attack.createAttack(this, player, skill).apply().output()
    return target.dead
  }
```

This could allow the NPC to select an attack based on the situation.