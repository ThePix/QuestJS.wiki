A skill here is a special action a character could do, probably in combat. Attacking with a sword would be a simple example, but it could be: evading an attack; attacking two foes at once; making a limited attack to give a bonus next round; making a precise attack, with a higher chance to hit, but lower damage; etc.

In the game world, a skill is very different to a spell, but mechanically they are very similar, and Quest handles them almost the same.

They are added to the game using the `skills.add` function, which takes the appropriate object.

Note that these are not QuestJS objects, so are handled a little differently, and this means they do not get saved, so you should not change their attributes during play.

In fact, there are various types of spells, so we have:

* **Skill:** Used with a weapon to create an attack
* **Spell:** Used without a weapon to create an attack
* **SpellSelf:** A special type of spell that targets the caster, and always works
* **SpellSummon:** A special type of spell that summons a creature
* **SpellInanimate:** A special type of spell that targets items, rather than NPCs


### Skills

Skills tend to be more straightforward, just because they is less a warrior can do with a sword. Here is a simple example of a skill that causes the player to make two attacks on a foe in one turn. This is done via the "modifyOutgoingAttack" function, which takes the current attack, and modifies it accordingly. The various attributes on the attack object can be found [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-The-Attack-Object).

```javascript
new Skill("Double attack", {
  description:"Two attacks is better than one - though admittedky less accurate.",
  tactical:"Attack one foe twice, but at -2 to the attack roll",
  modifyOutgoingAttack:function(attack) {
    attack.offensiveBonus -= 2
    attack.attackNumber = 2
  },
})
```

This example has secondary targets. The built-in function `rpg.getFoesBut` will get all foes in the location except the primary target. The "modifyOutgoingAttack" function does nothing for the primary attack, only the secondary.

```javascript
new Skill("Sweeping attack", {
  description:"You attack you foe with a flourish that may do minor damage to the others who assail you.",
  tactical:"Attack one foe as normal. In addition, attack any other foe -2; on a success do 4 damage.", 
  getSecondaryTargets:rpg.getFoesBut,
  modifyOutgoingAttack:function(attack) {
    if (options.secondary) {
      attack.damageNumber = 0
      attack.damageBonus = 4
    }
    attack.offensiveBonus -= 2
  },
})
```

The third example has a "testUseable" function - if the player tries to do this with a bow, it will fail.

It also has an "afterUse" function, which is here used to add an active effect to the attacker, set to last 1 turn (it also does any default stuff too).

```javascript
new Skill("Defensive attack", {
  description:"Make a cautious attack, careful to maintain your defense, at the expense of your attack.",
  tactical:"Attack one foe with a -2 penalty, but any attacks on you will suffer a -3 penalty until your next turn.",
  testUseable:function(char) {
    if (char.getEquippedWeapon().weaponType === 'bow') return falsemsg("This skill is not useable with a bow.")
    return skills.defaultSkillTestUseable(char)
  },
  modifyOutgoingAttack:function(attack) {
    attack.offensiveBonus -= 2
  },
  afterUse:function(attack, count) {
    const effect = skills.findEffect('Defensive')
    effect.apply(attack, attack.attacker, 1)
    skills.defaultSkillAfterUse(attack, count)
  }
})
```

### Attack Spells

Attack spells - spells that just do damage - are essentially like skills - there is just no weapon.

```javascript
new Spell("Ice shard", {
  description:"A blast of frost power blasts your target.",
  tactical:"On a successful hit, target takes 3d6.",
  damage:'3d6',
  primarySuccess:"A shard of ice jumps from {nms:attacker:the} finger to {nm:target:the}!",
  modifyOutgoingAttack:function(attack) {
    attack.element = "frost";
  },
})
```

This one targets everyone except the caster.

```javascript
new Spell("Fireball", {
  noTarget:true,
  description:"A ball of fire engulfs the room.",
  tactical:"Targets all in the location except you; on a successful hit, target takes 2d6.",
  damage:'2d6',
  primarySuccess:"{nv:target:reel:true} from the explosion.",
  primaryFailure:"{nv:target:ignore:true} it.",
  getPrimaryTargets:rpg.getAll,
  modifyOutgoingAttack:function(attack) {
    attack.element = "fire";
    attack.msg("The room is momentarily filled with fire.", 1)
  },
})
```

This one ignore arnmour

```javascript
new Spell("Psi-blast", {
  description:"A blast of pure mental energy blasts your target.",
  tactical:"On a successful hit, target takes 3d6; ignores armour.",
  damage:'3d6',
  primarySuccess:"A blast of raw psi-energy sends {nm:target:the} reeling.",
  primaryFailure:"A blast of raw psi-energy... is barely noticed by {nm:target:the}.",
  modifyOutgoingAttack:function(attack) {
    attack.armourMultiplier = 0
  },
})
```

This one also targets other foes as secondary targets.

```javascript
new Spell("Lightning bolt", {
  level:5,
  description:"A blast of lightning leaps to your target - and perhaps his comrades too.",
  tactical:"On a successful hit, target takes 3d6 and his allies take 2d6.",
  damage:'3d6',
  element:'storm',
  secondaryDamage:'2d6',
  icon:'lightning',
  tooltip:"A lightning bolt jumps from your out-reached hand to you foe!",
  primarySuccess:"A lightning bolt jumps from {nms:attacker:the} out-reached hand to {nm:target:the}!",
  secondarySuccess:"A smaller bolt jumps {nms:attacker:the} target to {nm:target:the}!",
  primaryFailure:"A lightning bolt jumps from {nms:attacker:the} out-reached hand to {nm:target:the}, fizzling out before it can actually do anything.",
  secondaryFailure:"A smaller bolt jumps {nms:attacker:the} target, but entirely misses {nm:target:the}!",
  getSecondaryTargets:rpg.getFoesBut,
  modifyOutgoingAttack:function(attack) {
    attack.element = "storm";
  },
  afterPrimaryFailure:function(attack) {
    attack.secondaryTargets = []
  },
})
```




```
// Example of a spell that affects the target, lasting 3 turns
// The "incompatible" attribute means that casting it will terminate any other spell with a name that ends "skin"
// The effect is given later
skills.add(new SpellSelf("Steelskin", {
  targetEffect:function(attack, target) {
    attack.msg("Your skin becomes as hard as steel - and yet still just as flexible.", 1)
    skills.limitDuration(target, "Steelskin effect", 3)
  },
  incompatible:[/skin effect$/],
}))
```

### Effects

An _effect_ is a temporary condition on a character. The above skill and spells were all instant, but often a spell has an on-going effect. The spell, in that case, has to add an _effect_ to the target.

There are broadly two approaches to effects. You can either have them do something when applied and undo it when removed, or - if it is purely combat-based - you can have it react whilst there.

Some example effects are below. The first set react whilst there - the RPG system will check for active effects, and give each a chance to modify the attack.

Weapons with limited ammo are handled by giving them an effect:

```
skills.add(new Effect("Limited ammo", {
  modifyOutgoingAttack:function(attack, source) {
    if (!source.equipped) return
    if (attack.weapon.ammo === 0) {
      attack.msg("Out of ammo!")
      attack.abort = true
    }
    else {
      attack.weapon.ammo--
    }
  },
}))

// Adds fire to an attack
skills.add(new Effect("Flaming weapon", {
  modifyOutgoingAttack:function(attack, source) {
    if (!source.equipped) return
    attack.element = 'fire'
  },
}))

// Make the NPC vulnerable to frost
skills.add(new Effect("Frost vulnerability", {
  modifyIncomingAttack:function(attack) {
    if (attack.element === frost) attack.damageMultiplier *= 2
  },
}))
```

This example shows how to combine a spell and an effect. The spell has "targetEffectName" set to `true`, so uses the effect with the same name; you can also set it to the actual name. The "incompatible" attribute means any matching effects will be removed; casting _Stoneskin_ will terminate _Steelskin_.

This spell will terminate after three turns. If "targetEffectDuration" is absent, the spell will last indefinitely.

```
skills.add(new SpellSelf("Stoneskin", {
  level:2,
  primarySuccess:"Your skin becomes as hard as stone - and yet still just as flexible.",
  incompatible:'magic armour',
  effect:{
    modifyIncomingAttack:function(attack) {
      attack.armourModifier += 2
    },
  },
}))
```


### Attributes for Skills And Spells

_modifyOutgoingAttack(attack, source):_ This function is run when a character performs an attack with this skill or spell - for example, a skill might give a bonus to damage dealt. You can use it to add output text by appending comments to `attack.report`.

_getPrimaryTargets(target):_ This function should return an array of all the primary targets. The default just returns the given target. You can use a built-in function, `rpg.getAll` or `rpg.getFoes`, or your own.

_getSecondTargets(target):_ This function should return an array of all the secondary targets. The default returns an empty array. You can use a built-in function, `rpg.getAll`, `rpg.getFoes`, `rpg.getAllBut` or `rpg.getFoesBut` (the third and fourth exclude the main target), or your own.

_onPrimaryFailure(attack):_ This function will be called for every primary target that is missed. For example, it is used in _Lightning bolt_ above to stop secondary targets if the attack misses.

_noTarget:_ If `true`, the parser will not object if the player does not specify a target.

_noWeapon:_ If `true`, then the skill does not use a weapon. This is automatically set to true for spells. The skill/spell must provide the stats for the attack, specifically "damage" and optionally "offensiveBonus" and "element".

_damage:_ The damage the skill does on a successful hit against primary targets, a string in the usual RPG format (eg "2d6+1"). This is only used if "noWeapon" is `true` (otherwise the damage is taken from the weapon). If "noWeapon" is true, and this is absent, no damage is done (though you could have it done in a function).

_secondaryDamage:_ The damage the skill does on a successful hit against secondary targets, a string in the usual RPG format. If present, this is used regardless of "noWeapon". If absent, no damage is done (though you could have it done in a function).

_automaticSuccess:_ A Boolean; if true the effect is automatically applied, otherwise it only applies if the attack roll is successful.

_primarySuccess, secondarySuccess, primaryFailure, secondaryFailure:_ Responses to give in the respective situation. You can use "target" as a text processor parameter.

_targetEffect(attack, target):_ A function that will be called if the attack hits. The default handles on-going effects, but this can be used for other things, such as to unlock all the doors for an _Unlock_ spell.

_statForOffensiveBonus:_ What statistic to use for the offensive bonus. Skills default to "offensiveBonus" and spells to "spellCasting".

_incompatible:_ An array of regular expressions. Any activeEffects on the target that match one of these will be terminated if they match (and the effect is successful). In the above examples, casting _Stoneskin_ will cancel _Steelskin_.

_duration:_ The on-going effect will expire after this many turns (if absent, will last indefinitely).

_targetEffectName:_ Set to `true` if the effect has the same name as the spell, the name as a string for a different name, or omit if not applicable.


### Attributes for Effects

_modifyOutgoingAttack(attack):_ This function is run when this effect is active, before the attack is assigned to a target. For example, an on-going effect might add a bonus to hit. You can use it to add output text by appending comments to `attack.report`. 

_modifyIncomingAttack(attack, target):_ This function is run when a character, target, receives an attack, and this effect is on-going. For example, a spell might give a reduction to damage received. You can use it to add output text by appending comments to `attack.report`.

_start(target):_ Run when the effect starts, this should not print anything, but can return a string.

_finish(target):_ Run when the effect ends, this should not print anything, but can return a string.

