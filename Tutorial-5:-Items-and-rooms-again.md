... Continued from [here](https://github.com/ThePix/QuestJS/wiki/Tutorial-4:-Templates).

So we will now look at how to create a more complex system. We will add a trapdoor to the kitchen; when it is open the player will be able to go down into the basement. We will say the basement is dark, and the player needs a torch to turn on the light down there.

With a complex system, it is best to work in steps, and get each bit working at each step. And it is often easiest to work in reverse order, making sure the last bit works first. We will start with the light in the basement.

The basement itself looks like this:

```
createRoom("basement", {
  desc:'A dank room.',
  up:'kitchen',
});
```

We also need an exit down from the kitchen to the basement (we will modify this later).

```
  down:"basement",
```

Now create a switch in the basement.

To be continued, once light/dark is established...