This is a collection of general notes to be aware of while creating your game.

### The `w` object

In Quest 6 all items and locations belong to the `w` object. This means you need to prefix the object's name with `w.` when you want to refer to it specifically - but not if you have a reference to it.

In this example, the ball is an item in the game world. To run its "doStuffWithIt" function, we need to access the ball through the `w` object. The variable `obj`  is set to contain a reference to `w.ball`; it is then used without `w`.

```
w.ball.doStuffWithIt()
let obj = w.ball
obj.doOtherStuffWithIt()
```

You can also access objects with square brackets. This requires a string, which could be the actual name, or a variable containing the name.

```
w['ball'].doStuffWithIt()
let name = 'ball'
w[name].doStuffWithIt()

```


### What gets saved

This is about what happens when the player saves her progress though your game.

The way data is saved has some important implications. Full details are [here](https://github.com/ThePix/QuestJS/wiki/Save-Load), but the important points to be aware of are:

* Only objects in `w` are saved, no other data will be saved
* Objects in `w` can only be _created_ at set up, not during play - if you want to generate objects during play, use clone (see [here](https://github.com/ThePix/QuestJS/wiki/Creating-objects-on-the-fly))
* Only "simple" attributes are saved, that is numbers, string, Booleans, arrays of numbers, arrays of strings
* Attributes on exits are not saved
* Most attributes that are not saved will get deleted on reload (but not all, for example exits and functions)

