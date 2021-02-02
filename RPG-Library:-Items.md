### All items

Any item can have an "activeEffects" attribute that is a list of strings. Each entry should be the name of an effect. Thus, an item can have any number of effects at one time, and more can be added or removed as the game progresses.

An active effect will apply as long as an item is held, however you can modify the effect to make it selective. For example, for an effect for a weapon, you might want to have the "modifyOutgoingAttack" function check that the item is equipped; for armour, you might want to have the "modifyIncomingAttack" function check that the item is worn.


### WEAPON

Use this template for weapons, obviously; it needs the damage as a string. For example: 

```
createItem("knife", WEAPON("d4+2"), {
  loc:"me",
  image:"knife",
  offensiveBonus:1,
});
```

The important attributes are:

_loc:_ The name of the location as usual.

_image:_ The name of a file to use for its image. The file should be 120 by 30 pixels, and have a name of the form `icon-[name].png`; only the actual name should be given.

_offensiveBonus:_ A bonus (or penalty) to the hit roll (defaults to zero).

_element:_ A weapon can be associated with an element gives increased or decreased damage against some foes (defaults to none).

_modifyOutgoingAttack:_ A weapon can change any of the parameters of the attack though this function. Unlike the "activeEffects", this will only apply if the weapon is equipped.

For weapons that take ammo, use the LIMITED_USE_WEAPON template instead, which also requires the initial ammo.

```
createItem("shotgun", LIMITED_USE_WEAPON("4d4", 1), {
  loc:"practice_room",
  image:"shortgun",
});
```


### SHIELD

A template for shields. Like weapons, shields have to be equipped. Has a built-in "modifyIncomingAttack" attribute. You could modify it for special effects, but it is probably better to add special effective using "activeEffects" (have the effect check if te shield is equipped).

```
createItem("target shield", SHIELD(2), {
  loc:"me",
});
```


### SPELLBOOK

Makes a spell book from a list of spell names.

```
createItem("spellbook", SPELLBOOK(["Fireball", "Stoneskin"]), {
  loc:"practice_room",
});
```

### Armour

There is no template for armour; armour is any WEARABLE with an "armour" attribute.

```
createItem("helmet", WEARABLE(2, ['head']), {
  loc:"practice_room",
  armour:10,
});
```

The armour of the player is the total armour of all she is wearing divided by 10 (modify `settings.armourScaling` to change). This means the helmet in the example gives +1 to the player's armour, which is quite significant undr the default rules. I would suggest ensuring the player does not get as much as 50 armour total (i.e., +5 armour bonus) as that will stop so much damage, so it needs to be rationed out. That said, chest and head armour should be proportionally more as these are more vital areas. Armour that covers more of the body should also have a higher armour value.

You really need to set armour to have a layer and slots to prevent the player wearing, say, fourteen helmets.