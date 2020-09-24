This is a collection of features that are present in Quest 5, but are not currently or not properly implemented in Quest 6. I consider the world model to be done to sufficient standard.


### Editor

This is the big omission currently. It is definitely required in the long term.

It is [underway](https://github.com/ThePix/QEdit/wiki), but no idea how log it will take.


### File convertor

It would be nice to be able to convert files from Quest 5. Initial thoughts were that this would be rudimentary at best, but the editor now uses XML again, as Blockly does, the same as Quest 5, and producing a JavaScript file for playing and publishing. The XML file format is pretty close to Quest 5.

Changing from ASL to JavaScript will be quite a challenge, and I doubt will ever be perfect.

There is a convertor in Ruby that does some of the work, but the output still needs a lot of work.


### Change scripts

These are very useful in Quest 5, but I do not know if they can be implemented in Quest 6. It may be we do not need them (as much?) if we use function attributes. If you have a torch, rather than have the "light" attribute change when the "switchedon" state changes, have a light function that returns a value depending on "switchedon".

Having played around with Quest 6 somewhat, I am increasingly of the opinion that these are unnecessary.


### OOPS

Ideally would have, but players can scroll back through previous commands, so not that important. I think the only reason for wanting it is that Inform supports it, and the only reason Inform supports it is that it is based on technology from an era when going back though the input buffer and editing that did not exist.


### Images, videos, sounds

As they are supported by JavaScript, should be easy. Images can be added by the text processor.


### Hyperlinks

I know a lot of people like them, but I cannot work up much enthusiasm. They can be added via the text processor, but the items with dropdown lists in the text is a long way off.


### Map

This is done with JavaScript in Quest 5, using a library, so could be imported. Alternatively, use SVG, allowing rooms to be custom shapes, with each room having its own drawing function. See board for how that could be done.


### Walkthrough

Mostly done, but no idea how we might record them. May not be possible, given the disconnect from the editor to the player (unless done as part of the transcript).


### Gamebook

There will be no gamebook mode, as there are good alternatives, such as Squiffy, already. Note that Alex took the same view.