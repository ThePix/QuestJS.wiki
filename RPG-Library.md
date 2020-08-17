This is a work in progress, so very much subject to change and no guarantee it will actually work yet.


# User Interface

Authors can, of course, set this up however they like, but I envisage two modes, with the player able to choose which they prefer.

### Classic Interface

This is the usual text input. Commands that will hopefully be supported include:

```
EQUIP SWORD
ATTACK ORC
CAST DARKNESS
CAST SHOCKBOLT AT GOBLIN

ENCHANT SWORD
BREW POTION OF MIGHT

BANISH DEMON
REPEL ZOMBIE
```

### Graphical User Interface

In this mode the player will do everything with the mouse. Te current weapon is displayed at the top right, and clicking on it allows another weapon to be selected. Click an enemy on the left, then select "Attack" to attack it with that weapon.



# Objects

There are various templates in the library.

### RPG_TEMPLATE

This is used internally for the next two templates, and it probably best not used by authors.

### RPG_PLAYER

The should be used for the player rather than the normal PLAYER template. It combines PLAYER and RPG_TEMPLATE.

_equipped:_ This should be the name of the currently equipped weapon (or `false`).

### RPG_NPC

The should be used for all NPCs (including any monsters) rather than the normal NPC template. It combines NPC and RPG_TEMPLATE, and can be sent a Boolean, `true` iof female, `false` if male (but as with NPC you can override that.

_getEquippedWeapon:_ A function that returns the currently equipped weapon. By default it returns the NPC itself, as it is usually more convenient to put the weapon stats on the creature (and if that is done, there is no need to give the NPC the WEAPON template).

_isHostile:_ A function that returns whether the NPC is currently hostile. The default function just returns `true`, so all NPCs are hostile all of the time.

### WEAPON

Use this template for weapons, obviously. The important attributes are:

_loc:_ The name of the location as usual.

_image:_ The name of a file to use for its image. The file should be 120 by 30 pixels, and have a name of the form `icon-[name].png`; only the actual name should be given.

_damage:_ The damage should be a strng in the usual RPG format, eg "d4+2".

_offensiveBonus:_ A bonus (or penalty) to the hit roll (defaults to zero).

_element:_ A weapon can be associated with an element gives increased or decreased damage against some foes (defaults to none).

_activeSpell:_ A weapon can have a single spell or enchantment on it by setting this attribute to the name of the spell.






