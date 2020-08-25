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

Supporting the classic interface is important for visually-impaired users; this is an area where text adventurers excel, so we should make the most of it.

It is also easy to unit test.


### Graphical User Interface

In this mode the player will do everything with the mouse. The current weapon is displayed at the top right, and clicking on it allows another weapon to be selected. Click an enemy on the left, then select "Attack" to attack it with that weapon.

Skills and spells can also be selected on the right.