This is applicable to many transport systems that has a specific set of destinations, such as a bus or a ferry. You could even apply it to a magic portal. In this example, we will build a lift that can go from ground floor to the second floor (in the US, you would have an elevator going from first to third, but please bear with us...).

This is a simple system. It is assumed the lift is always on the same floor as the player. It could be extended to force the player to press the "call lift" button, and then wait for the lift to arrive, but, while that would be more realist, it is unlikely to make the game more fun, so is not recommended.

A limitation of this system is that the lift can have only one way out. You cannot have a lift where you can enter it from the west, go to another floor, then exit to the east (but you can have other rooms within the lift, and the player can move between them).

So the first thing we need is the lift itself. This is unusual for a room as it has a template, TRANSIT. The template needs to be given the direction of the lift door. Besides that, the room needs an exit, obviously in that direction. Here is an example:

```
createRoom("lift",
  TRANSIT("east"),
  {
    desc:'A curious lift.',
    east:new Exit('dining_room'),
  }
);
```

Now we need some buttons to move the lift. These use the TRANSIT_BUTTON template, with the name of the lift object.

```
createItem("button_g",
  TRANSIT_BUTTON("lift"),
  {
    alias:"Button: G",
    examine:"A button with the letter G on it.",
    dest:"dining_room",
    alreadyHereMsg:"You press the button; nothing happens.",
    goToDestMsg:"You press the button; the door closes and the lift heads to the ground floor. The door opens again.",
    
  }
);
```

The three important attributes are:
- "dest", pressing the button will set the exit to go to the named location.
- "alreadyHereMsg", pressing the button when the lift is already on this floor will give this message (can be a function too).
- "goToDestMsg", pressing the button when the lift is going to this floor will give this message (can be a function too).

That is it. You can have as many buttons as you like. You can set a button to be hidden, and have it appear later in the game. You can also set a button to be locked (`locked:true`), and when the player tries to use it the "lockedMsg" attribute gets displayed.