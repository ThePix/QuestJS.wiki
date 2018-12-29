... Continued from [here](https://github.com/ThePix/QuestJS/wiki/Tutorial-5:-Items-and-rooms-again).

The player has a problem that if the basement is dark, she cannot see the light switch to turn it on. We will give her a torch. This illustrates that we can combine templates; the torch is both TAKABLE and SWITCHABLE.

```
createItem("torch",
  TAKABLE(),
  SWITCHABLE(false),
  { loc:"lounge", examine:"A small black torch.", alt:["flashlight"], 
    byname:function(def, modified){
      var res = this.alias;
      if (def) { res = def + " " + this.alias; }
      if (this.switchedon && modified) { res += " (providing light)"; }
      return res;
    },
    lightSource:function() {
      return this.switchedon ? LIGHT_FULL : LIGHT_NONE;
    }
  },
);
```
We have a couple of functions here. The "lightSource" function we saw in the basement. Items by default return LIGHT_NONE; we want the torch to return LIGHT_FULL when it is turned on.

The "byname" is what Quest 6 uses to decide what to call an item. It takes two parameters, the first, `def`, can be "the", "a", or "", and indicates how we want the name prefixed (if it is a proper name, for example, you would not want either of them). The second parameter in "modified", and if true it means Quest wants any modifier added to the name. In this case we want "providing light" added.

You should now be able to grab the torch, open the trapdoor, go down to the basement and turn on the light.


