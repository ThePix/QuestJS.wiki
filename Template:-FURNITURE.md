Furniture is anything the player can sit, lie or stand on.

The template need to be sent a dictionary, with one or more of "sit", "recline", "stand". This example allows the player (or any NPCs) to sit on it or lie on it.

```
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