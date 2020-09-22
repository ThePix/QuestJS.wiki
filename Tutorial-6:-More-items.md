... Continued from [Items and rooms again](https://github.com/ThePix/QuestJS/wiki/Tutorial-5:-Items-and-rooms-again).


### A simple torch

The player has a problem that if the basement is dark, she cannot see the light switch to turn it on. We will give her a torch. This illustrates that we can combine templates; the torch is both TAKEABLE and SWITCHABLE.

```javascript
createItem("torch", TAKEABLE(), SWITCHABLE(false), {
  loc:"lounge",
  examine:"A small black torch.",
  alt:["flashlight"],
  byname:function(options) {
    let res = this.alias
    if (options.article) {
      res = (options.article === DEFINITE ? "the" : "a") + " " + this.alias
    }
    if (this.switchedon && options.modified) {
      res += " (providing light)"
    }
    return res
  },
  lightSource:function() {
    return this.switchedon ? LIGHT_FULL : LIGHT_NONE
  }
},)
```

> The `+=` operator adds the value on the right to that on the left. `x += 4` is actually the same as `x = x + 4`, but less typing.

> Unlike scripts in Quest 5, a JavaScript function can be sent parameters and can return a value, as the "byname" function does here.

We have a couple of functions here. The "lightSource" function we saw in the basement. Items by default return World.LIGHT_NONE; we want the torch to return World.LIGHT_FULL when it is turned on.

The "byname" is what Quest 6 uses to decide what to call an item. It takes one parameter, a dictionary, which can contain any number of options. In this instasnce, the first is "article" and can be "DEFINITE" (to indicate "the"), INDEFINITE (to indicate "a"), or absent (nothing to be added). The second parameter in "modified", and if `true` it means Quest wants any modifier added to the name. In this case we want "providing light" added.

You should now be able to grab the torch, open the trapdoor, go down to the basement and turn on the light.


### A torch that runs down

Let us suppose the torch has limited power, and will die after so many turns. We need a turnscript! A turnscript is something that can exist on its own, but they can also be attached to other things. We will attach ours to the torch. In fact, we add four new attributes: three functions and two numbers.

```javascript
createItem("flashlight", TAKEABLE(), SWITCHABLE(false), {
  loc:"lounge",
  examine:"A small red torch.",
  regex:/^torch$/, 
  byname:function(options) {
    let res = this.alias;
    if (options.article) { res = (options.article === DEFINITE ? "the" : "a") + " " + this.alias; }
    if (this.switchedon && options.modified) { res += " (providing light)"; }
    return res;
  },
  lightSource:function() {
    return this.switchedon ? LIGHT_FULL : LIGHT_none;
  },
  eventPeriod:1,
  eventIsActive:function() {
    return this.switchedon;
  },
  eventScript:function() {
    this.power--;
    if (this.power === 2) {
      msg("The torch flickers.");
    }
    if (this.power < 0) {
      msg("The torch flickers and dies.{once: Perhaps there is a charger in the garage?}");
      this.doSwitchoff();
    }
  },
  checkCanSwitchOn () {
    if (this.power < 0) {
      msg("The torch is dead.");
      return false;
    }
    return true;
  },
  power:2,
  chargeResponse:function(participant) {
    msg(lang.pronounVerb(participant, "push", true) + " the button. There is a brief hum of power, and a flash.");
    w.flashlight.power = 20;
    return true;
  },
});
```

> JavaScript uses `&&` instead of `and` in conditional statments (and `||` instead of `or`, `!` instead or `not`).

> You can use `++` to increase a number by 1 and `--` to decrease it by 1,

The "power" number records how much power is left. I have set that to 5 just so we can test the torch easily.

The "eventIsActive" function is how Quest decides if the turnscript should run. We want it to run if the torch is on, so we just return the value of the "switchedon" attribute.

The "eventScript" function is the actual turnscript. The first line reduces the power by 1. Then we check the value and react accordingly. If the power is getting low, we give a warning. If it gets to zero, a message and turn off the torch.

The "eventPeriod" attribute makes the script run every turn (if it was 3, it would run every three turns).

The "checkCanSwitchOn" function is used by the SWITCHABLE template before turning on an item. If it returns `false`, the item cannot be turned on (broken, out of power, whatever).

It is worth emphasising that the torch has only one attribute that changes, "switchedon". However, it has various functions that return values depending on that one attribute. One cause, with many effects.

Continues in [Locks](https://github.com/ThePix/QuestJS/wiki/Tutorial-7:-Locks)...
