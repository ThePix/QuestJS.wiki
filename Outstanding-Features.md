This is a collection of features that are present in Quest 5, but are not currently or not properly implemented in Quest 6. I consider the world model to be done to sufficient standard.


### Editor

This is the big omission currently. It is definitely required in the long term.

Alex' idea was to have just a web editor, also in JavaScript. I doubt my knowledge of JavaScript is up to that, but also I do not have access to the textadventures.co.uk server, so it may not even be practical for me (and to be honest, I am not sure I want that responsibility if something goes wrong). I would prefer to build a desktop version in a cross-platform language such as Java. This would mean the impact on textadventures.co.uk would be minimal.

Currently I am looking at Electron and JavaScript, possibly with Blockly for coding.

### File convertor

It would be nice to be able to convert files from Quest 5. Initial thoughts were that this would be rudimentary at best, but the editor now uses XML again, as Blockly does, the same as Quest 5, and producing a JavaScript file for playing and publishing. The XML file format is pretty close to Quest 5.

Changing from ASL to JavaScript will be quite a challenge, and I diubt will ever be perfect.

### Language support

Hopefully it will readily support languages other than English. This is being done via a dictionary called "lang" in lang-en.js. The big outstanding issue is the regular expressions of the commands, and I am concerned changes in word order wil mess things up badly. Presumably that would depend on the language and command.

Because I am building this from the ground up, the constants can be designed from the start to accept the player or an NPC as a second parameter, making it much easier to tell NPCs what to do.

I have no intention of making error messages translatable (Quest 5 is the same).

### Change scripts

These are very useful in Quest 5, but I do not know if they can be implemented in Quest 6. It may be we do not need them (as much?) if we use function attributes. If you have a torch, rather than have the "light" attribute change when the "switchedon" state changes, have a light function that returns a value depending on "switchedon".

Having played around with Quest 6 somewhat, I am increasingly of the opinion that these are unnecessary.

### OOPS

Ideally would have, but players can scroll back through previous commands, so not that important. I think the only reason for wanting it is the Inform supports it, and the only reason Inform supports it is that it is based on technology from an era when going back though the input buffer and editing that did not exist.

### Images, videos, sounds

As they are supported by JavaScript, should be easy. Images can be added by the text processor.

### Hyperlinks

I know a lot of people like them, but I cannot work up much enthusiasm. They can be added via the text processor, but the items with dropdown lists in the text is a long way off.

### Map

This is done with JavaScript in Quest 5, using a library, so could be imported. Alternatively, use SVG, allowing rooms to be custom shapes, with each room having its own drawing function. Nothing so far, however.

### Walkthrough

Handling choosing an option from showmenu is not yet supported.

No idea how we might record them.

### Gamebook

There will be no gamebook mode, as there are good alternatives, such as Squiffy, already. Note that Alex took the same view.