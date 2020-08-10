... Continued from [More items](https://github.com/ThePix/QuestJS/wiki/Tutorial-6:-More-items).

So we have that locked door from the kitchen to the garage. Let us say that there is a charger for the torch there, if the player can find the key.

You cannot lock or unlock an exit during the game because the exit is not really a thing. The player is going to type UNLOCK DOOR, so it needs to be the door that gets unlocked. Also, exits are not currently saved, so their state has to be changed in a room or item.

So here is a key and a door:

```
createItem("garage_key",
  TAKABLE(),
  { loc:"lounge", examine: "A big key.", alias: "garage key"  }
);

createItem("garage_door",
  OPENABLE(false),
  LOCKED_WITH("garage_key"),
  { loc:"kitchen", examine: "The door to the garage.", alias: "garage door" }
);
```

You will see that the door has the LOCKED_WITH template, and this is given the name of the key (this must be _after_ OPENABLE or CONTAINER). You can use an array of key names to have multiple keys unlock the door; by default any one will open it, but you can change that in the "testKeys" function.

You should be able to go into the game and unlock the door. You should find you can just open the door if you are carrying the key too.

Now we need to sort of the exit. When the player tries to use an exit, Quest runs its "use" script, and we need to modify that to test what the state of the door is an react accordingly. To make this easier there is a built-in function, so we just need to set the "use" attribute to that. Then we need to say which object the door is in the "door" attribute, and, optionally, how the messages will refer to it in the "doorName" attribute:

```
createRoom("kitchen", {
  desc:'A clean room{if:clock:scenery:, a clock hanging on the wall}. There is a sink in the corner.',
  west:new Exit("lounge"),
  down:new Exit('basement', {isHidden:function() { return w.trapdoor.closed; }, msg:function(isMultiple, char) {
    if (char === game.player) {
      msg("You go through the trapdoor, and down the ladder.");
    } else {
      msg("You watch " + char.byname({article:DEFINITE}) + " disappear through the trapdoor.");
    }
  }}),
  north:new Exit("garage", {use:useWithDoor, door:"garage_door", doorName:"garage door"},),
  afterFirstEnter:function() {
    msg("A fresh smell here!");
  },
});
```

We can do the same going the other way, allowing the player to open,close, lock and unlock the door whilst in the garage. Here is the garage with the exit set up:

```
createRoom("garage", {
  desc:'An empty garage.',
  south:new Exit("kitchen", {use:useWithDoor, door:"garage_door", doorName:"kitchen door"},),
});
```

The remaining issue is that the garage_door object is in the kitchen. We need the garage door to be in two places at once. No problem - just give it an "IsAtLoc" function that returns true for both kitchen and garage.

```
createItem("garage_door", OPENABLE(false), LOCKED_WITH("garage_key"), {
  examine: "The door to the garage.",
  alias: "garage door",
  isAtLoc:function(loc) {
    if (typeof loc !== "string") loc = loc.name
    return (loc == "kitchen" || loc == "garage");
  }
});
```

Continued in [Commands](https://github.com/ThePix/QuestJS/wiki/Tutorial-8:-Commands)...