In your settings file, set DEBUG to `true`, and some extra commands will be available (set it to `false` before you release the game).

# Walk-through

Type `WT <name>` to run a walk-though.

```
const walkthroughs = {
  one:[
    "n", "w", "n",
  ]
}
```

# Inspect

Type `INSPECT <objectname>` to see all the details about the given object (in the console window).

# Test

Type `TEST` to run until tests (or press the `0` on the number pad with Num Lock off). unit testing is discussed elsewhere.

# Parser debugging

Type `PARSER` to turn parser debugging on and off. When on, you will see additional messages that will indicate how Quest is parsing a command, and may tell you why it is not doing so in the way you feel it should.