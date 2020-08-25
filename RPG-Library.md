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

_processAttack(attack):_ This function is run when a character performs an attack, before the attack is assigned to a target. For example, you can use it to track magic points (and set `attack.abort = true` if out).

_modifyAttack(attack):_ This function is run when a character receives an attack; it could be used t make the character immune to fire, for example.



### WEAPON

Use this template for weapons, obviously. The important attributes are:

_loc:_ The name of the location as usual.

_image:_ The name of a file to use for its image. The file should be 120 by 30 pixels, and have a name of the form `icon-[name].png`; only the actual name should be given.

_damage:_ The damage should be a strng in the usual RPG format, eg "d4+2".

_offensiveBonus:_ A bonus (or penalty) to the hit roll (defaults to zero).

_element:_ A weapon can be associated with an element gives increased or decreased damage against some foes (defaults to none).

_activeSpell:_ A weapon can have a single spell or enchantment on it by setting this attribute to the name of the spell.



# Skills

This is a general term to cover skills, spells, powers, effects and things like that. These are not Quest 6 objects, so are handled a little differently. Note that this means they do not get saved, so do not change their attributes during play.

Skills and spells are added to the game using the `skills.add` function, which takes a `Skill` or `Spell` object. To display properly in the GUI, they need an icon attribute and a tooltip (but if there are only for monsters and NPCs that is not necessary). Here is a simple example of a skill that causes the player to make two attacks on a foe in one turn.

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
// Example of a spell that targets one person
skills.add(new Spell("Ice shard", {
  damage:'3d6',
  icon:'lightning',
  tooltip:"A shard of ice pierces your foe!",
  primarySuccess:"A shard of ice jumps from your finger to your target!",
  processAttack:function(attack) {
    attack.element = "frost";
  },
}))

// Example of a spell that affects everyone in the room other than the cast
skills.add(new Spell("Fireball", {
  noTarget:true,
  damage:'2d6',
  tooltip:"A fireball that fills the room (but does not affect you!)",
  primarySuccess:"{nv:target:reel:true} from the explosion.",
  primaryFailure:"{nv:target:ignore:true} it.",
  getPrimaryTargets:getAll,
  processAttack:function(attack) {
    attack.element = "fire";
    attack.report.push({t:"The room is momentarily filled with fire.", level:1})
  },
}))

// Example of a spell that has one primary target, if that is a hit all other foes in the room are secondary targets
skills.add(new Spell("Lightning bolt", {
  damage:'3d6',
  secondaryDamage:'2d6',
  icon:'lightning',
  tooltip:"A lightning bolt jumps from your out-reached hand to you foe!",
  primarySuccess:"A lightning bolt jumps from your out-reached hand to your target!",
  secondarySuccess:"A smaller bolt jumps your target to {nm:target:the}!",
  primaryFailure:"A lightning bolt jumps from your out-reached hand to your target, fizzling out before it can actually do anything.",
  secondaryFailure:"A smaller bolt jumps your target, but entirely misses {nm:target:the}!",
  getSecondaryTargets:getFoesBut,
  processAttack:function(attack) {
    attack.element = "storm";
  },
  onPrimaryFailure:function(attack) {
    attack.secondaryTargets = []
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

### Attributes

icon and tooltip: Used in the UI.



processAttack(attack): This function is run when a character performs an attack, before the attack is assigned to a target. For example, a skill might give a bonus to damage dealt. You can use it to add output text by appending comments to `attack.report`.

modifyAttack(attack): This function is run when a character receives an attack, and this effect is on-going. For example, a spell might give a reduction to damage received. You can use it to add output text by appending comments to `attack.report`.

targetEffect(attack, isPrimary, count): This function is run when a character performs an attack, the attack is assigned to a specific target, has been determined to be successful and any reduction in hits applied (so the target could already be dead at this point!). `isPrimary` note if this is a primary target, while `count` indicates which one it is (the first primary target is 0, the first secondary target is likewise 0).

getPrimaryTargets(target): This function should return an array of all the primary targets. The default just returns the given target. You can use a built in function, `getAll` or `getFoes`, or your own.

getSecondTargets(target): This function should return an array of all the primary targets. The default returns an empty array. You can use a built-in function, `getAll`, `getFoes`, getAllBut` or `getFoesBut` (latter do exclude the main target), or your own.

onPrimaryFailure(attack): This function will be called for every primary target that is missed. It is used in _Lightning bolt_ above to stop secondary targets if the attack misses.

terminatingScript(item): This function will be called when an on-going spell terminates. It can return a string if it has anything to report.

noTarget: If `true`, the parser will not object if the player does not specify a target.

noWeapon: If `true`, then the skill does not use a weapon. This is automatically set to true for spells.

damage: The damage the skill does on a successful hit against primary targets, a string in the usual RPG format (eg "2d6+1"). This is only used if "noWeapon" is `true` (otherwise the damage is taken from the weapon). If "noWeapon" is true, and this is absent, no damage is done (though you could have it done in a function).

secondaryDamage: The damage the skill does on a successful hit against secondary targets, a string in the usual RPG format. If present, this is used regardless of "noWeapon". If absent, no damage is done (though you could have it done in a function).

automaticSuccess: A Boolean; if true the effect is automatically applied, otherwise it only applies if the attack roll is successful.

ongoing: This Boolean indicates if the effect is on-going, lasting a number of rounds, rather than instant.

duration: An integer indicating how many rounds an on-going effect will last.

incompatibile: An array of regular expressions. Any activeEffects on the target that match one of these will be terminated if they match (and the effect is successful). In the above examples, casting _Stoneskin_ will cancel _Steelskin_.

primarySuccess, secondarySuccess, primaryFailure, secondaryFailure: Responses to give in the respective situation. You can use "target" as a text processor parameter.

statForOffensiveBonus: What statistic to use for the offensive bonus. Skills default to "offensiveBonus" and spells to "spellCasting".


# Attacks

When an attack is made (or any spell cast) an Attack object is created. Some of the function attributes of a skill can modify an attack, so you need to know what the attributes of an Attack object are.

It should also be noted that there are two distinct stages to an attack. In the first stage, no target is assigned; changes here will affect them all. In the second stage the attack has been cloned and assigned to one target; changes to the attack object will apply to that target only.

Some attributes are noted as not editable. In fact you are able to do so, but bad things may happen (or nothing at all) so you should not.

name|first|second|comment
---|---|---|---
report|special|An array of output. More on this later.
attacker|no|no|The attacker.
skill|no|no|The skill (or spell). Do not use it to modify the skill, changes will not be saved.
weapon|no|no|The weapon used (may be `undefined`).
attackNumber|yes|no|The number of attacks per target
armourModifier|yes|yes|This number is added to the armour of all targets.
armourMultiplier|yes|yes|This number is multiplied with the armour of all targets (before armourModifier is added). Set to zero have a skill ignore armour.
offensiveBonus|yes|yes|Bonus t the attack roll.
abort|yes|no|If true, the second stage will not be run (use if, for example, the attacker is out of magic points)
primaryTargets|yes|no|An array of targets. I suggest not changing.
secondaryTargets|yes|special|An array of targets. I suggest not changing except that you might want to empty the list if the primary attack fails. Only try to change in second stage in "onPrimaryFailure", which is designed for that purpose.
element|yes|yes|The magical element the attack uses (fore, frost, etc.).
damageBonus|yes|yes|See below.
damageNumber|yes|yes|See below.
damageSides|yes|yes|See below.
damageMultiplier|yes|yes|See below.
secondaryDamageBonus|yes|yes|See below.
secondaryDamageNumber|yes|yes|See below.
secondaryDamageSides|yes|yes|See below.
secondaryDamageMultiplier|yes|yes|See below.

Damage and secondary damage is calculated:

```
{damageBonus + damageNumber * [random.int(damageSides) - armour] } * damageMultiplier
```

Note that "damageMultiplier" and "secondaryDamageMultiplier" get modified when determining elemental effects, but you can apply your own affects too.

It is generally better to adjust rather than set values. That is, rather than set damageMultiplier to 2, set it to be twice its current value:

```
damageMultiplier *= 2
```

This allows other things to have their own effect too. An amulet might double damage, a spell double it again and a weakness to that element double it again. Multipiers should always be modified by multiplying or dividing. Other attributes should be modified by adding or subtracting.

### The "report" attribute

One of the big problems with combat is what gets reported to the player. How can we make the attacks read like prose? Or do we just give the hard facts?

Well, you can decide for yourself! Just add an "output" function to settings.


```
settings.attackOutputLevel = 2
settings.output = function(report) {
  for (let el of report) {
    if (el.level <= settings.attackOutputLevel) {
      if (el.level === 1) {
        msg(el.t)
      }
      else {
        metamsg(el.t)
      }
    }
  }
}
```

For this to work, all the output from your combat scripts need to go into the report, and in a certain manner. The "report" attribute of the Attack object is an array of dictionaries, and each dictionary has a "t" attribute - the text - and a "level" attribute.
