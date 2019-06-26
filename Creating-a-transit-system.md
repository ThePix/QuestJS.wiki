This is applicable to any transport systems that has a specific set of destinations, such as a bus or a ferry. You could even apply it to a magic portal. In this first example, we will build a lift that can go from ground floor to the second floor (in the US, you would have an elevator going from first to third, but please bear with us...). This will use buttons, but we will look at alternatives later.

### Destination from buttons

This is a simple system. It is assumed the lift is always on the same floor as the player. It could be extended to force the player to press the "call lift" button, and then wait for the lift to arrive, but, while that would be more realist, it is unlikely to make the game more fun, so we will not bother here.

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
    transitDest:"dining_room",
    transitAlreadyHere:"You press the button; nothing happens.",
    transitGoToDest:"You press the button; the door closes ...",
    
  }
);
```

The three important attributes are:
- "transitDest", pressing the button will set the exit to go to the named location.
- "transitAlreadyHere", pressing the button when the lift is already on this floor will give this message (can be a function too).
- "transitGoToDest", pressing the button when the lift is going to this floor will give this message (can be a function too).

That is it. You can have as many buttons as you like. You can set a button to be hidden, and have it appear later in the game. You can also set a button to be locked (`locked:true`), and when the player tries to use it the "transitLocked" attribute gets displayed.

### Destination from options

Let us suppose the lift is old-fashioned, and has a guy in it to operate it. As the player steps in, he asks her where she wants to go. We still want the buttons, as they tell the system where the lift can go (though if you are building this from scratch you would probably do it another way!).

The menu will appear after the player enters the room, so this needs to be in the `afterEnter` script. There is a helper function that does all that for us, `transitOfferMenu`. We also need to set the "transitMenuPrompt" attribute.

```
createRoom("lift",
  TRANSIT("east"),
  {
    desc:'A curious lift.',
    east:new Exit('dining_room'),
    transitAutoMove:true,
    transitMenuPrompt:'Where do you want to go?',
    afterEnter:transitOfferMenu,
  }
);
```

We also have "transitAutoMove" set to true, which will move the player straight out of the lift again. If it is `false` (or missing), the player will end up still in the lift, but at the destination floor.

For the buttons, we have one new attribute, "transitDestAlias", which is how the destination will appear in the menu. The button is now hidden as the player cannot use them herself (not technically necessary as `transitAutoMove` is `true`, so the player will never actually ever be in the lift). You can set a button to be locked to prevent it appearing in the list of destinations offered to the player.

```
createItem("button_g",
  TRANSIT_BUTTON("lift"),
  {
    hidden:true,
    transitDest:"dining_room",
    transitDestAlias:"Ground floor",
    transitAlreadyHere:"You press the button; nothing happens.",
    transitGoToDest:"You press the button; the door closes and the lift heads to the ground floor. The door opens again.",
  }
);
```

