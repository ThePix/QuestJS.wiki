Deciding when something should get written to the screen is not trivial. The author might want a pause of so many seconds or have the player click to continue. There are text effects that take time to complete. To handle all this, Quest 6 uses a queue. When the game determines something is to be written it gets added to the end of the queue. Meanwhile, Quest is pulling items from the start of the queue as required to show on the screen.

The `io.addToOutputQueue(data)` function is used to add an item to the queue, while `io.outputFromQueue` takes the next item, and handles it. The queue itself is `io.outputQueue`.

The items are dictionaries with various attributes:

```
action:  What to do, should be one of those listed below
delay:   How long to wait for, in seconds (only used for delay)
name:    Name of the audio element to play (only for sound and ambient)
onclick: Text to give to the element's "onclick" attribute.
tag:     HTML tag name to use for this element
text:    The actual text
volume:  How loud to play the sound (only for ambient)

    Effects use further attributes
```

The actions allowed are:

action|input disabled|output suspended|next|comment
---|---|---|---|---
wait|y|y|n|Print a message, then wait for player click, calling `io.waitContinue()`
delay|y|y|n|Optionally print a message, then wait for `delay` seconds, before calling `io.unpause()`
output|n|n|y|Print the text to screen using `io.print`, with itself as parameter
clear|n|n|y|Empty the `#output` element
ambient|n|n|n|Stop all current sounds, start name, looping
sound|n|n|n|Start name
effect|n|n|n|Calls its own `effect` function attribute, with itself as parameter

Usually after one item is printed, it calls `io.outputFromQueue` (noted under the "next" column in the table). However, if an action sets `io.outputSuspended` this will cause `io.outputFromQueue` to terminate before doing anything. Thus, if the author has some text printed, then a pause, then more text, as each line of text is printed, it calls `io.outputFromQueue`. When it gets to the pause, however, it does not, instead setting up a time out. The timeout then calls `io.outputFromQueue` and the rest of the text is printed.

