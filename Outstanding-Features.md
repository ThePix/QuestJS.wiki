This is a collection of features that are present in Quest 5, but are not currently or not properly implemented in Quest 6.

### Language support

Hopefully it will readily support languages other than English. This is being done via constant strings and functions in lang-en.js, but it is patchy to say the least.

### TextProcessor

This has "mostly" been done. I want to avoid using `eval` because of the security issues. Some of it is the same as Quest, but to keep the code simple, some is a bit different.

See [here](The-Text-Processor).

### Save/load game

This is vital. We can use "local storage" to save in the browser. It is not as simple as Quest 5, as we cannot just save everything - I do not think scripts can be saved. I think you would have to start a fresh game and then over-write the attributes of each item. What do we do about items created on the fly? Will it be necessary to give every function a name? I think this is the big omission at the moment; once it is resolved, a full game will be possible (I just need a game concept).

See [here](Save-Load).

### Change scripts

These are very useful, but I do not know if they can be implemented. It may be we do not need them (as much?) if we use function attributes. If you have a torch, rather than have the "light" attribute change when the "switchedon" state changes, have a light function that returns a value depending on "switchedon".

### UNDO

Again would love to have, but no idea how. I think this will be more doable.

### OOPS

Ideally would have, but players can scroll back through previous commands, so not that important. I think the only reason for wanting it is the Inform supports it.

### Timers

Built in to JavaScript, so not sure if there is anything for me to do. I guess you can just use them as is.

### Images, videos, sounds

Again, as they are supported by JavaScript, should be easy. Images can be added by the text processor.

### Hyperlinks

I know a lot of people like them, but I cannot work up much enthusiasm. They can be added via the text processor, but the items with dropdown lists is a long way off.

### Map

This is JavaScript in Quest 5, using a library, so could be imported. Alternatively, use SVG, allowing rooms to be custom shapes, with each room having its own drawing function.

### Walkthrough

It is possible to run a command using `parser.parse`; running a list from file would be easy, as long as you can read from file. Handling choosing an option from showmenu would be tricky.

No idea how we might record them.

### Gamebook

There will be no gamebook mode, as there are good alternatives, such as Squiffy, already. Note that Alex took the same view.