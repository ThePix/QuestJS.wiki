Quest 6 has a number of built-in templates (what in Quest 5 would be called types), but you may well want to add your own. How do you do that?

A template is actually just either a dictionary or a function that returns a dictionary. Using a function is best if there are options you want to set or if you are extending an existing type. Let us suppose you want a weapon type. You could do it as a dictionary:
```
const WEAPON = {
  isWeapon:true,
  damage:"1d4",
  bonus:0,
}

createItem("great_sword", TAKEABLE(), WEAPON,
  { damage: "2d6", }
);
```
Or as a function, extending the built-in TAKEABLE_DICTIONARY, and requiring the damage as a parameter:
```
const WEAPON = function(damage) {
  const res = $.extend({}, TAKEABLE_DICTIONARY);
  res.isWeapon = true;
  res.damage = damage;
  res.bonus = 0;
  return res;
}

createItem("great_sword", WEAPON("2d6"),
  {  }
);
```
Note that both define a `isWeapon` so we can later check if an item is of this type.