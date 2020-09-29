Furniture is anything the player can sit, lie or stand on.

The template need to be sent a dictionary, with one or more of "sit", "recline", "stand". This example allows the player (or any NPCs) to sit on it or lie on it.

```javascript
createItem("settee", FURNITURE({sit:true, recline:true}), {
  loc:"dining_room",
  examine:"A comfy-looking settee.",
  onsitting:function(char) {
    msg("The settee makes a strange noise when " + nounVerb(char, "sit") + " on it.");
  },
  onreclining:function(char) {
    msg("The settee makes a strange noise when " + nounVerb(char, "lie") + " on it.");
  },
});
```

When it is used, a function can be triggered, "onsitting", "onstanding" or "onreclining" as appropriate, as seen above.

By default, USE with furniture defaults to reclining, then sitting if available. Use "useCmd" to modify; for example we might want our settee to default to sitting:

```javascript
createItem("settee", FURNITURE({sit:true, recline:true, useCmd:"SitOn"}), {
  loc:"dining_room",
...
```
