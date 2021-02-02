### RPG_TEMPLATE

This is used internally for the next two templates, and it probably best not used by authors. The attributes are available, however.

_modifyIncomingAttack(attack):_ This function is run when a character receives an attack; it could be used to make the character immune to fire, for example.

_modifyOutgoingAttack(attack):_ This function is run when a character makes an attack; it could be used to make the character super strong, for example. The default version sets the offensiveBonus in the attack; if you add your own, remember to do that yourself.

_getEquippedWeapon():_ A function that returns the currently equipped weapon. By default it returns the NPC itself, as it is usually more convenient to put the weapon stats on the creature (and if that is done, there is no need to give the NPC the WEAPON template). If the player is unarmed, it will return the special object `w.weapon_unarmed` for an unarmed attack.

_getEquippedShield():_ A function that returns the currently equipped shield, or `null` if there is none.

_isHostile():_ A function that returns whether the NPC is currently hostile. The default function just returns `true`, so all NPCs are hostile all of the time.

_getArmour():_ Returns the value of the "armour" attribute by default (but RPG_PLAYER does it by totally armour worn and dividing by 10).

_acticeEffects_: As with items, you can give the player and NPC special effects that modify incoming and outgoing attacks. This is a list of strings.


### RPG_PLAYER

This should be used for the player rather than the normal PLAYER template. It combines PLAYER and RPG_TEMPLATE.


### RPG_NPC

This should be used for all NPCs (including any monsters) rather than the normal NPC template. It combines NPC and RPG_TEMPLATE, and can be sent a Boolean, `true` if female, `false` if male (but as with NPC you can override that).


