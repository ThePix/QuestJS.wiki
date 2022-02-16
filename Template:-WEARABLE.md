This template allows you to add clothing, jewelry, backpacks, etc. to your game.

Note that using the WEARABLE template automatically includes the TAKEABLE template for your object.

Garments can be assigned to layers and slots. Slots are where the item is worn. Each slot is a string, for example “head”. At this point, we need to make a design decision - how are we going to divide the body up? This is up to you. For simplicity, you might say: feet, lower, upper and head. Trousers cover the lower body, so in the wear slots section, add “lower”.

As well as slots, clothing has layers. Trousers might go in layer 2, whilst underwear obviously worn underneath might go in layer 1. The player will be unable to put underpants on if he is already wearing trousers, but could take the trousers off, then put the underwear on, then put the trousers back on.

```javascript
createItem("underwear", WEARABLE(1, ["lower"]), { 
  loc:"bedroom",
  pronouns:lang.pronouns.massnoun,
  examine:"Clean!",
});

createItem("jeans",  WEARABLE(2, ["lower"]),  {
  loc:"bedroom",
  pronouns:lang.pronouns.plural,
  examine:"Just some old jeans",
});
```

Garments can occupy more than one slot, so overalls could be set to have both “lower” and “upper”.

```javascript
createItem("jumpsuit", WEARABLE(2, ["upper", "lower"]), {
  loc:"bedroom",
  examine:"Bright orange",
});
```

And any garment with no slots can be worn without restrictions (and you may choose to do this for all the garments in your game, and not worry about what what is worn where).

```javascript
createItem("helmet", WEARABLE(), {
  loc:"tower_of_power",
  examine:"This steel helm is clearly magical. Or cursed.",
});
```

Layer zero is special; it is effectively all layers. Say you have a pair of shorts that cannot be worn under trousers or over underpants, you can set its layer to 0.

You can control whether an item can be worn or removed by modifying its "canWearRemove" attribute. This is the default:

```javascript
  canWearRemove:function(char, toWear) {
    const garment = this.getWearRemoveBlocker(char, toWear);
    if (garment) {
      if (toWear) {
        msg(lang.cannot_wear_over(char, this, garment));
      }
      else {
        msg(lang.cannot_remove_under(char, this, garment));
      }
      return false;
    }
    return true;
  },
```

### Restrictions and reactions

You can add "testWear" and "testRemove" functions to an object; these will run before a garment is worn or removed; if they return `false` the action is aborted.

You can add "afterWear" and "afterRemove" functions to an object; these trigger after the object is put on or taken off, and take the character involved as an attribute.

### Other Attributes

Some attributes have getters too; by default they just return the attribute. It is occasionally useful to override the getter to make the item dynamic - perhaps the slots change after a shirt gets ripped.

Attribute|Getter|Comment
---|---|---
wearable| |Always `true`
worn|getWorn()|`true` if worn, obviously
slots|getSlots()|See above
wear_layer| |See above
armour|getArmour()|Defaults to zero
| |canWearRemove(char, Boolean wearing)|See above
| |wearMsg(char, this)|Optional
| |removeMsg(char, this)|Optional


### Other Useful functions

You can call `getWearing` on an NPC to get a list of garments.






