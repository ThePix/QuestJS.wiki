This template allows you to add clothing, jewelry, backpacks, etc. to your game.

Note that using the WEARABLE template automatically includes the TAKEABLE template for your object.

Garments can be assigned to layers and slots. Slots are where the item is worn. Each slot is a string, for example “head”. At this point, we need to make a design decision - how are we going to divide the body up? This is up to you. For simplicity, you might say: feet, lower, upper and head. Trousers cover the lower body, so in the wear slots section, add “lower”.

As well as slots, clothing has layers. Trousers might go in layer 2, whilst underwear obviously worn underneath might go in layer 1.The player will be unable to put underpants on if he is already wearing trousers, but could take the trousers off, then put the underwear on, then put the trousers back on.

```
createItem("underwear", WEARABLE(1, ["lower"]), { 
  loc:"bedroom",
  pronouns:PRONOUNS.massnoun,
  examine:"Clean!",
});

createItem("jeans",  WEARABLE(2, ["lower"]),  {
  loc:"bedroom",
  pronouns:PRONOUNS.plural,
  examine:"Just some old jeans",
});
```

Garments can occupy more than one slot, so overalls could be set to have both “lower” and “upper”.

```
createItem("jumpsuit", WEARABLE(2, ["upper", "lower"]), {
  loc:"bedroom",
  examine:"Bright orange",
});
```

And any garment with no slots can be worn without restrictions (and you may choose to do this for all the garments in your game, and not worry about what what is worn where).

```
createItem("helmet", WEARABLE(), {
  loc:"tower_of_power",
  examine:"This steel helm is clearly magical. Or cursed.",
});
```

Layer zero is special; it is effectively all layers. Say you have a pair of shorts that cannot be worn under trousers or over underpants, you can set its layer to 0.

You can control whether an item can be worn or removed by modifying its "canWearRemove" attribute. This is the default:

```
  canWearRemove:function(char, toWear) {
    const garment = this.getWearRemoveBlocker(char, toWear);
    if (garment) {
      if (toWear) {
        msg(CANNOT_WEAR_OVER(char, this, garment));
      }
      else {
        msg(CANNOT_REMOVE_UNDER(char, this, garment));
      }
      return false;
    }
    return true;
  },
```

You can add "afterWear" and "afterRemove" functions to an object, these trigger after the object is put on or taken off, and take the character involves as an attribute.