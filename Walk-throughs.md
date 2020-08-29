Walk-throughs can be very useful when testing your game as they can get you past the bit of your game you have already done very easily. They can also be used for testing, but can lead to you only ever trying one route, so are limited and should be used with care.

You can have several walk-throughs in your game. Create a dictionary called "walkthroughs". Each entry is a walkthrough, i.e., an array of commands to be performed.

Here is a very simple example:

```
const walkthroughs = {
  a:[
    "n", "w", "n",
  ]
}
```

To use the walk-through, go into the game, and type WT <name>. In the above example, that would be WT A (do not use numbers, either digits or words, the parser may get confused).

NOTE 1: _The walk-though command is only available if `DEBUG` is set to `true` in setting.js. Remember to set it to `false` before releasing your game._

NOTE 2: _Currently walk-throughs cannot handle menu choices._