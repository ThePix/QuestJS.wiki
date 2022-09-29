


Name|Type|Comments
---|---|---
dead|Boolean|True if dead.
asleep|Boolean|True if asleep.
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
skillOptions|array of strings|When attacking, a skill will usually be randomly selected from this list of skill names. 
activeEffects|array of strings|As with items, you can give the player and NPC special effects that modify incoming and outgoing attacks.
health|number|The number of hits the character has. At zero, the character is dead.
maxHealth|number|The character's maximum health. Defaults to the same value as "health" if not set.
offensiveBonus|number|Attacks made by this character will usually get this added to the "to hit" roll; represents how skilled the character can make an attack. But see the next three attributes, as these can override this (and you can use your own types too, it all keys off the skill.type attribute). Defaults to 0.
offensiveBonus_natural|number|Natural attacks made by this character will usually get this added to the "to hit" roll; defaults to offensiveBonus.
offensiveBonus_weapon|number|Weapon attacks made by this character will usually get this added to the "to hit" roll; defaults to offensiveBonus.
offensiveBonus_spell|number|Spell attacks made by this character will usually get this added to the "to hit" roll; defaults to offensiveBonus.
defensiveBonus|number|Attacks targeting this character will usually get this taken off the "to hit" roll; represents how readily the character can dodge an incoming attack.
pursueToAttack|function|If set, an attacking NPC will potentially chase the player to adjacent locations to continue the fight (you can set it to `rpg.pursueToAttack` to do that).
aggressive|Boolean|
allegiance|string|Defaults to "foe". Set to "friend" to have the NPC fight with the player. You could potentially split enemies into different teams too.
element|string|You can give an element, such as fire or earth, to an NPC.
beast|Boolean|Flag this as a beast.
fey|Boolean|Flag this as fey, such as a pixie.
msgDeath|string|Used when the thing dies.
poisonImmunity|Boolean|
msgPoisonImmunity|string|Used when a poisoned weapon is used and the poison is ignored.
unillusionable|Boolean|
unillusion|function|
noCorpse|Boolean|When the thing dies, there are no remains.
afterAttack|function|Runs after this NPC is the target of an attack; sent the attack object.
afterDeath|function|Runs after this NPC dies; sent the attack object.
talkProhibited|string|A string that states why the character cannot talk (or `undefined` if she can). By default, spells cannot be cast.
manipulateProhibited|string|A string that states why the character cannot manipulate item (or `undefined` if she can). By default, skills cannot be used.
castSpellProhibited|string|A string that states why the character cannot cast a spell (or `undefined` if she can)
attackProhibited|string|A string that states why the character cannot attack (or `undefined` if she can). Does not stop spell attacks.

