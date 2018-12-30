...Continued from [First steps](https://github.com/ThePix/QuestJS/wiki/Tutorial-1:-First-steps).


### Room descriptions

If you look back at the room, you will see it has a "desc" attribute; the description the player sees when entering the room. Again, this can be a string, a function or an array of both. If it is just a string, we can fake objects in the room. Change it to this:

```
createRoom("lounge", {
  desc:'A smelly room with an [old settee:couch:sofa] and a [tv:telly].',
});
```

> We better note some features of JavaScript as we go along, and I will flag them like this. Statements, such as the call to `createRoom`, should be terminated by a semi-colon. Quotes can be either single or double quotes, but must match at each end.

Now go back to your browser, refresh/reload the page, and try to look at the TV. You will get a message:

```
It's just scenery.
```

### A second room

Add another room to the "data.js" file:

```
createRoom("kitchen", {
  desc:'A clean room.',
  west:"lounge",
  afterEnterFirst:function() {
    msg("A fresh smell here!");
  },
});
```

> Quest 6 also has a `msg` function for printing. The "function" keyword introduces the next bit as code, like a script in Quest 5.

The first thing to point out is that this has been spread out even more, so each name-value pair gets its own line. JavaScript does not care, just do what makes it clearest for yourself.

We have an exit, heading to the lounge (which is denoted as a string, note). We also need to create an exit going the other way:

```
createRoom("lounge",
  { east:"kitchen", desc:"A smelly room with an [old settee:couch:sofa] and a [tv:telly].", }
);
```

Now if you reload the page, you can move from one room to the other.

### Scripts

You may have noticed that the kitchen has a script (or technically a function) that fires when the player first enters the room. It was defined like this

```
  afterEnterFirst:function() {
    msg("A fresh smell here!");
  },
```

Again, this is a name-value pair in the dictionary, with the name "afterEnterFirst", followed by a colon, as usual. Then we have the "function" keyword, followed by the parameters in curved brackets. There are no parameters, but we still need the brackets. The code itself goes inside the curly braces, and has a single line, the `msg` function is used to print some text.

There are five attributes that can be given scripts:

```
  beforeEnter
  beforeEnterFirst
  afterEnter
  afterEnterFirst
  onExit
```

You can also have a function fire when the player uses an exit. Let us create a third room:

```
createRoom("garage", {
  desc:'An empty garage.',
  south:function(room) {
    msg("You head back inside.");
    setRoom('kitchen');
  },
});
```

In this room the south exit is a function that prints a message before setting the room. But now we need a way into the garage. Edit the kitchen like this, to illustrate the third type of exit, an `Exit` object.

```
createRoom("kitchen", {
  desc:'A clean room.',
  west:"lounge",
  north:new Exit("garage", { locked:true, lockedmsg:"It seems to be locked." }),
  afterEnterFirst:function() {
    msg("A fresh smell here!");
  }
});
```

An `Exit` object should be used whenever you want the exit to change. In this case the exit will sometimes be locked and sometimes unlocked. For now, just true changing the "locked" attribute between `true`and `false` to confirm it works - we will look at unlocking it in the game later.

Continue to [items](https://github.com/ThePix/QuestJS/wiki/Tutorial-3:-Items)...