...Continued from [First steps](https://github.com/ThePix/QuestJS/wiki/Tutorial-1:-First-steps).


### Room descriptions

If you look back at the room, you will see it has a "desc" attribute; the description the user sees when entering the room.

> In Quest 6 terminology, the "user" is the person sat at a computer playing the game, whilst the "player" is the person in the game world that you user controls.

As with the "examine" attribute of the player, this can be a string or a function (that returns a string). If it is just a string, we can fake objects in the room. Change it to this:

```javascript
createRoom("lounge", {
  desc:'A smelly room with an [old settee:couch:sofa] and a [tv:telly].',
});
```

Now go back to your browser, refresh/reload the page, and try to look at the TV. You will get a message:

```
It's just scenery.
```

That is much better than being told it does not exist when the user can see it right there in the description, but we do not have to go to the effort of actually creating the object (though it would be better if you _did_ create the object).


### A second room

Add another room to the "data.js" file:

```javascript
createRoom("kitchen", {
  desc:'A clean room.',
  west:new Exit("lounge"),
  afterFirstEnter:function() {
    msg("A fresh smell here!");
  },
});
```

> Quest 6 has a `msg` function for printing, just like Quest 5. The "function" keyword introduces the next bit as code, like a script in Quest 5.

We have an exit, heading to the lounge (which is a `new` object of the type `Exit`). We also need to create an exit going the other way:

```javascript
createRoom("lounge", {
  east:new Exit("kitchen"),
  desc:"A smelly room with an [old settee:couch:sofa] and a [tv:telly].",
});
```

Now if you reload the page, you can move from one room to the other.

### Scripts

You may have noticed that the kitchen has a script (or a function in the usual JavaScript terminology) that fires when the player first enters the room. It was defined like this

```javascript
  afterFirstEnter:function() {
    msg("A fresh smell here!");
  },
```

Again, this is a name-value pair in the dictionary, with the name "afterFirstEnter", followed by a colon, as usual. Then we have the "function" keyword, followed by the parameters in curved brackets. There are no parameters in this case, but we still need the brackets. The code itself goes inside the curly braces, and has a single line in this case, the `msg` function is used to print some text.

There are five attributes for rooms that can be given scripts that will run as the player moves about:

```
  beforeEnter
  beforeFirstEnter
  afterEnter
  afterFirstEnter
  onExit
```

Let us create a third room:

```javascript
createRoom("garage", {
  desc:'An empty garage.',
  south:new Exit('kitchen'),
});
```

We now want an exit from the kitchen to the garage. We will have it locked, to illustrate how that is done. Exits are not saved when the user saves the game, so we do not set the exit itself to be locked, but instead a flag on the room.

```javascript
createRoom("kitchen", {
  desc:'A clean room.',
  west:"lounge",
  north:new Exit("garage"),
  exit_locked_north:true,
  afterEnterFirst:function() {
    msg("A fresh smell here!");
  }
});
```

The exit will sometimes be locked and sometimes unlocked. For now, just try changing the "locked" attribute between `true` and `false` to confirm it works - we will look at unlocking it in the game later.

Continue to [items](https://github.com/ThePix/QuestJS/wiki/Tutorial-3:-Items)...