... Continued from [rooms and exits](https://github.com/ThePix/QuestJS/wiki/Tutorial-2:-Rooms-and-exits).

Let us create a simple item:

```
createItem("coin",
  TAKABLE,
  { loc:"lounge", examine: "A gold coin."  }
);
```

We have given it a name, "coin", then given it some default values from TAKABLE, which allows the player to pick it, then, in our own dictionary, customised it, specifically giving it a location and description. This is about as asic as it gets!

It is another two items:

```
createItem("glass_cabinet",
  CONTAINER,
  { loc:"lounge", alias:"glass cabinet", transparent:true,
    examine:"A cabinet with a glass front", }
);

createItem("ornate_doll",
  TAKABLE,
  { loc:"glass_cabinet", alias:"ornate doll",
    examine:"A fancy doll, eighteenth century.", }
);
```

> The values in a dictionary or array can be arranged on one line or across multiple - whatever is easiest to see (but a string needs to be on a single line). You do not need a comma after the last name-value pair, but it is good to get in the habit of including it, as there will be times you add an extra value and forget it.

Note that the name cannot include spaces, so we give the proper name in the alias attribute. The doll's location is the name of the cabinet, not the alias.

You can use more than one template. These books useboth TAKABLE and WEARABLE:

```
createItem("boots", 
  TAKABLE,
  WEARABLE,
  { loc:"lounge", pronouns:PRONOUNS.plural, examine:"Some old boots.", }
);
```

They also have the "pronouns" attribute set to the special constant PRONOUNS.plural so Quest will refer to them in the plural.

Here is an NPC item:

```
createItem("Mary",
  NPC_OBJECT(true),
  { loc:"lounge", examine:"An attractive young lady.", properName:true, }
);
```

Note that NPC_OBJECT is actually a function that returns a dictionary, rather than a straight dictionary. It should be sent `true` for a female NPC, `false` for male. Also, "properName" is set to `true`, so Mary never gets "a" or "the" before her name.

Continues in [templates](https://github.com/ThePix/QuestJS/wiki/Tutorial-4:-Templates).