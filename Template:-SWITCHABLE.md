A switchable item can be turned on and off. It is very easy to set up, the template takes a Boolean indicating if it is already turned on.

```
createItem("light_switch", SWITCHABLE(false), {
  loc:"basement",
  examine:"A switch, presumably for the light.",
});
```

You can test the "switchedon" attribute to determine its state. This is different to Quest 5, where you would have the switch make changes in your game world when it changes state. In Quest 6, only the switch changes, but other objects can refer to that.

Lewt us suppose the switch above is in the basement. By default all rooms are light sources, but we can make that conditional on the switch (the exit has been set up so it can still be used if the room is in darkness):

```
createRoom("basement", {
  desc:"A dank room, with piles of crates everywhere.",
  darkDesc:"It is dark, but you can just see the outline of the trapdoor above you.",
  up:new Exit('kitchen', {isHidden:function() { return false; } }),
  lightSource:function() {
    return w.light_switch.switchedon ? LIGHT_FULL : LIGHT_NONE;
  },
});
```

You can control whether the switch can be turned on with the "checkCanSwitchOn" function. It should either return `true`, or give a message saying why it fails and return `false`.

```
createItem("light_switch", SWITCHABLE(false), {
  loc:"basement",
  examine:"A switch, presumably for the light.",
  checkCanSwitchOn:function() {
    if (!w.crates.moved) {
      msg("You cannot reach the light switch, without first moving the crates.");
      return false;
    }
    else {
      return true;
    }
  }
});
```