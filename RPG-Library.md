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



# Skills and spells

These are not Quest 6 objects, so are handled a little different. Note that this means they do not get saved, so do not change their attributes during play.

Skills and spells are added to the game using the `skills.add` function, which takes a `Skill` or `Spell` object. To display properly in the GUI, they need an icon attribute and a tooltip. Here is a simple example of a skill that causes the player to make two attacks on a foe in one turn.

```
skills.add(new Skill("Double attack", {
  icon:"sword2",
  tooltip:"Attack one foe twice, but at -2 to the attack roll",
  processAttack:function(attack) {
    attack.offensiveBonus -= 2
    attack.attackNumber = 2
  },
}))
```

Here are three spells:

```
// Example of a spell that affects everyone
skills.add(new Spell("Fireball", {
  castingScript:function() {
    msg("The room is momentarily filled with fire.")
  },
  noTarget:true,
  damage:'2d6',
  tooltip:"A fireball that fills the room (but does not affect you!)", 
  getPrimaryTargets:getAll,
  processAttack:function(attack) {
    attack.element = "fire";
  },
}))

// Example of a spell with a single target
skills.add(new Spell("Lightning bolt", {
  castingScript:function() {
    msg("The room is momentarily filled with fire.")
  },
  damage:'3d6',
  icon:'lightning',
  tooltip:"A lightning bolt jumps from your out-reached hand to you foe!", 
  processAttack:function(attack) {
    attack.element = "storm";
  },
}))

// Example of a spell that affects the target, lasting 3 turns
// The "incompatible" attribute means that casting it will terminate any other spell with a name that ends "skin"
skills.add(new Spell("Stoneskin", {
  castingScript:function() {
    msg("Your skin becomes as hard as stone - and yet still just as flexible.")
  },
  ongoing:true,
  noTarget:true,
  duration:3,
  incompatible:[/skin$/],
  modifyAttack:function(attack) {
    attack.armourModifier += 2
  },
}))
```

The big practical difference between a skill and a spell is that a skill is related to a weapon (or unarmed) attack and a spell is not. 




icon and tooltip: Used in the UI.



processAttack(attack): This function is run when a character performs an attack, before the attack is assigned to a target. For example, a skill might give a bonus to damage dealt. You can use it to add output text by appending comments to `attack.report`.

modifyAttack(attack): This function is run when a character receives an attack, and this effect is on-going. For example, a spell might give a reduction to damage received. You can use it to add output text by appending comments to `attack.report`.

targetEffect(attack, report, isPrimary, count): This function is run when a character performs an attack, and the attack is assigned to a specific target. The attack object given is a clone of the primary attack (a clone is spawned for each target), so comments should be added to the array `report`, not the attack object. `isPrimary` note if this is a primary target, while `count` indicates which one it is (the first primary target is 0, the first secondary target is likewise 0).

getPrimaryTargets(target): This function should return an array of all the primary targets. The default just returns the given target. You can use a built in function, `getAll` or `getFoes`, or your own.

getSecondTargets(target): This function should return an array of all the primary targets. The default returns an empty array. You can use a built in function, `getAll` or `getFoes`, or your own.

noTarget: If `true`, the parser will not object if the player does not specify a target.

automaticSuccess: A Boolean; if true the effect is automatically applied, otherwise it only applies if the attack roll is successful.

ongoing: This Boolean indicates if the effect is on-going, lasting a number of rounds, rather than instant.

duration: An integer indicating how many rounds an on-going effect will last.

incompatibile: An array of regular expressions. Any activeEffects on the target that match one of these will be terminated if they match (and the effect is successful). In the above examples, casting _Stoneskin_ will cancel _Steelskin_.
