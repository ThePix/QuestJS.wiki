RPG Tutorial

Let us create a simple RPG, to see what can be done and how. I would advise you first to go though the basic tutorial, so you have some familiarity with Quest 6. However, you _must_ read the first page, which describes how to set up the files.

https://github.com/ThePix/QuestJS/wiki/Tutorial-1:-First-steps

So now you have a settings.js file, you can add this line, which will tell Quest to include the RPG library file.

```
settings.libraries.push('image-map')
```

Now go to the data.js file. We need to change the player because there are all sorts of extra bits required for a player in an RPG, so the player needs to look something like this:

```
createItem("me", RPG_PLAYER(), {
  loc:"practice_room",
  regex:/^(me|myself|player)$/,
  health:100,
  maxHealth:100,
  pp:40,
  maxPP:40,
  maxArmour:20,
  armour:3,
  spellCasting:5,
  offensiveBonus:3,
  examine:'Just some guy.',
})
```

The important points to note are that we have to use the RPG_PLAYER template rather than PLAYER, and there are various initial values set.

Let us give the plater a weapon, shield and some armour. The WEAPON template needs to be given the damage the weapon does as a parameter (in standard RPG format), while the SHIELD template needs a number, the bonus it gives. Armour is just any WEARABLE item with an "armour" attribute.

```
createItem("knife", WEAPON("d4+2"), {
  loc:"me",
})

createItem("target shield", SHIELD(2), {
  loc:"me",
})

createItem("helmet", WEARABLE(2, ['head']), {
  loc:"me",
  armour:10,
})
```

### Monsters

Now we need something to fight. We need to use the RPG_NPC template, which is based on the standard NPC template, but extends it somewhat. It takes a Boolean as a parameter, `true` if female.

```
createItem("goblin", RPG_NPC(false), {
  loc:"practice_room",
  damage:"d8",
  health:40,
})
```

RPG_NPCs can either use weapons or can be considered weapons themselves - generally the latter is easier. This RPG_NPC therefore has a "damage" attribute.

By default, RPG_NPCs are automatically hostile, but you can add a "isHostile" function to modify that. This example simply returns `false`, unless the player has a flag, "hasStolenCarrot" set to true.

```
createItem("rabbit", RPG_NPC(false), {
  loc:"practice_room",
  damage:"2d4",
  health:20,
  isHostile:function() { return game.player.hasStolenCarrot },
})
```


### Attacks

Before we get to spells it is worth discussing attacks. When a character makes an attack, an `Attack` object is created, with certain attributes, depending on the attack. The `Attack` object is passed around allowing various things to modify it - if the player is cursed, the curse will get a chance, if the weapon is magicm, that will get a chance, the location also will have a chance.

The `Attack` object will then be cloned, with a clone assigned to each target. Now the target gets the chance to modify the attack, because he has a shield or blessing or whatever.

Finally the attack is actually resolved, and damage applied if applicable.


### Spells

Spells are stored in SPELLBOOKs. The SPELLBOOK template should be given a list of spells as a parameter.

```
createItem("spellbook", SPELLBOOK(["Fireball", "Stoneskin", "Steelskin", "Lightning bolt", "Ice shard"]), {
  loc:"practice_room",
});
```

Now we need some spells. This is rather more complicated, basically because there is so much a spell can potentially do.

All spells (and skills, which we will look at later) belong to the `skills` object, so when we create a spell, we add it to that. Note that the skills object will not be saved when the player saves the game, so you should consider a spell to be set in stone once created; never change any of its attributes.

The basic format for adding a spell is to create a new `Spell` object, and add it using `skills.add`.

```
skills.add(new Spell(spellName, spellAttributes))
```

However, there are a lot of options with your spell attributes, as these four examples will illustrate. The first is _Fireball_.

```
skills.add(new Spell("Fireball", {
  noTarget:true,
  damage:'2d6',
  tooltip:"A fireball that fills the room (but does not affect you!)",
  primarySuccess:"{nv:target:reel:true} from the explosion.",
  primaryFailure:"{nv:target:ignore:true} it.",
  getPrimaryTargets:getAll,
  modifyOutgoingAttack:function(attack) {
    attack.element = "fire";
    attack.msg("The room is momentarily filled with fire.", 1)
  },
}))
```

_Fireball_ affects all in the room, so has "getPrimaryTargets" set to the built in function `getAll`. Also, "noTarget" is set to `true` - the player types CAST FIREBALL, rather than CAST FIREBALL AT GOBLIN.

The spell has a "modifyOutgoingAttack" function that will modify the attack object. This will set the attack to be of the element of fire, and will also give some text.


The next spell targets a specific RPG_NPC. The "targetEffect" function is used to modify the target, setting a flag that notes the target can now talk. Tere is also a "terminatingScript" function to end the effect, which will fire after "duration" turns. Note that is is flagged as an "ongoing" spell.

```
skills.add(new Spell("Commune with animal", {
  icon:'commune',
  targetEffect:function(attack) {
    if (attack.target.canTalkFlag) {
      attack.msg("{nv:attacker:can:true} talk to {nm:target:the} for a short time (like before the spell...).", 1)
    }
    else {
      attack.target.canTalkFlag = true
      attack.target.canTalkFlagIsTemporary = true
      attack.msg("{nv:attacker:can:true} now talk to {nm:target:the} for a short time.", 1)
    }
  },
  regex:/commune/,
  ongoing:true,
  duration:5,
  automaticSuccess:true,
  terminatingScript:function(target) {
    if (target.canTalkFlagIsTemporary) {
      target.canTalkFlag = false
      delete target.canTalkFlagIsTemporary
      return "The {i:Commune with animal} spell on " + lang.getName(target, {article:DEFINITE}) + " expires."
    }
    return ''
  },
}))
```

The _StoneSkin_ similar has targetEffect:function

```
skills.add(new SpellSelf("Stoneskin", {
  targetEffect:function(attack) {
    attack.msg("Your skin becomes as hard as stone - and yet still just as flexible.", 1)
  },
  ongoing:true,
  incompatible:[/skin$/],
  modifyIncomingAttack:function(attack) {
    attack.armourModifier += 2
  },
}))

skills.add(new SpellSelf("Unlock", {
  targetEffect:function(attack) {
    const room = w[attack.attacker.loc]
    let flag = false
    for (let el of util.exitList(attack.attacker)) {
      if (room[el].locked) {
        attack.msg("The door to " + util.niceDirection(el) + " unlocks.", 1)
        room[el].locked = false
        flag = true
      }
    }
    if (!flag) attack.msg("There are no locked doors.", 1)
  },
}))
```

Note that the third and four actually create new `SpellSelf` objects, for spells that affect the caster. That may not seem intuitive for an _Unlock_ spell, but spell targets have to be RPG_NPCs, and locked chests and doors are not.

