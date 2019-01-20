... Continued from [Items](https://github.com/ThePix/QuestJS/wiki/Tutorial-3:-Items).

Templates are how we give items a set of attributes. They work like types in Quest 5. And are nothing like templates in Quest 5!

_Technical note:_ JavaScript is an object-orientated language (though its use of prototypes is very unusual and many say the way it is object-orientated sucks big time), so we could create a class for each type, and have sub-classes, etc. This turns out to be a bit clumsy when it comes to setting attributes. We would send out custom attributes to the constructor, which would then pass them to the super constructor. And then it would overwrite the attributes itself. That is by no means insurmountable, but templates seems to offer a simpler way forward.

A template can either by a dictionary or a function that returns a dictionary. The advantage of a function is that it can extend an existing templates and can take parameters.


### DEFAULT_ROOM

This is added automatically when you use `createRoom`.

### DEFAULT_ITEM

This is added automatically when you use `createItem`.

### TAKEABLE()

Add this to an item to allow it to be picked up.

### WEARABLE(layer, slots)

Add this to have an item takable and wearable. Quest 6 uses the same concept of layers and slots as Quest 5. The layer should be a number, and might be 1 for underwear, 2 for shirt and trousers and 3 for a coat. Slots should be an array of body locations that the item covers. A character can only where one item is a slot in each layer, and cannot wear or remove items in lower layers in a slot if wearing a garment at a higher layer in the same slot (so could not take off a shirt whilst wearing a coat).

You can alternatively just use `WEARABLE()` to ignore the system altogether.

### COUNTABLE(locations/counts)

Add this to make a type of item that can have multiple instances in several locations. More [here](https://github.com/ThePix/QuestJS/wiki/Tutorial-11:-Countables).

### CONTAINER(openable)

Add this to make a container. The parameter will determine if the container can be opened and closed. If it is openable, then by default the container will be closed (set `closed:false` in the attributes otherwise). If the item can be taken, include TAKEABLE _before_ this.

### SWITCHABLE(alreadyOn)

Add this to make a switchable item. The parameter will determine if the item is on at the start of the game. If the item can be taken, include TAKEABLE _before_ this.

### FURNITURE(options)

Use this to create an item the player can sit, stand or lie down on. Set the value of "sit", "stand" or "recline" to `true` in options:

```
createItem("chair",
  FURNITURE({sit:true}),
  {
    loc:"dining_room", examine:"A wooden chair.",
  }
);
```

Add a `testForPosture(char, posture)` function; Quest will consult this to see if the furniture is available, for example it could check if someone is sat there already. You can add `onsitting(char)`, etc. functions which will be triggered when a character does sit on it.

### COMPONENT(nameOfWhole)

Use this to create a component of something bigger (the name of which should be provided).

### PLAYER()

For the player object.

### TURNSCRIPT(enabled, function)

For a turnscript. Note that any object can be a turn script; only use this if the item is a turnscript and nothing else.

### NPC(female)

Use this for NPCs, flagged true for female or false for male.

For an NPC that is not male or female, just set the "pronouns" attribute. For example:

```
createItem("robot",
  NPC(false),
  { loc:"lounge", examine:"A big, shiny robot.", pronouns:PRONOUNS.thirdperson, }
);
```


### TOPIC(alreadyVisible).

Add this to make a conversation topic. The parameter will determine if it is available at the start of the game.

Continues in [Items and rooms again](https://github.com/ThePix/QuestJS/wiki/Tutorial-5:-Items-and-rooms-again)...