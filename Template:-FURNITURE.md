Furniture is anything the player can sit, lie (generally refered to as "recline") or stand on.

The template need to be sent a dictionary, with one or more of "sit", "recline", "stand". This example allows the player (or any NPCs) to sit on it or lie on it.

```javascript
createItem("settee", FURNITURE({sit:true, recline:true}), {
  loc:"dining_room",
  examine:"A comfy-looking settee.",
  onSit:function(char) {
    msg("The settee makes a strange noise when " + nounVerb(char, "sit") + " on it.");
  },
  onRecline:function(char) {
    msg("The settee makes a strange noise when " + nounVerb(char, "lie") + " on it.");
  },
});
```

By default, USE with furniture defaults to reclining, then sitting if available. Use "useCmd" to modify; for example we might want our settee to default to sitting:

```javascript
createItem("settee", FURNITURE({sit:true, recline:true, useCmd:"SitOn"}), {
  loc:"dining_room",
...
```

Furniture does not record who is on it; it is done with the characters. The character's "posture" attribute notes his posture, while "postureFurniture" has the furniture he is on. Note that the latter may be `undefined` if, say, the player is sitting on the floor. If the player is standing on the floor (i.e., the default state) posture will be `undefined`.


### Restrictions and reactions

Before furniture is used, its "testPostureOn" will be called; if successful "afterPostureOn" is called. More [here](https://github.com/ThePix/QuestJS/wiki/Restrictions,-Messages-and-Reactions#restrictions-when-an-item-is-manipulated).


### Other postures

If you want to add further postures, that should be possible, but you would probably be best creating your own template, and extending FURNITURE.

```javascript
const EXTENDED_FURNITURE = function(options) {
  const res = $.extend({}, FURNITURE(options))
  if (options.sit) {
    res.siton = function(isMultiple, char) {
      return this.assumePosture(isMultiple, char, "sitting", 'sit');
    };
  }
  return res
}
```

You would need to add to the language data (in code.js I suggest), as Quest will try to use lang.sit_on_successful.

```
lang.sit_on_successful = "{nv:char:sit:true} on {nm:item:the}.",
```