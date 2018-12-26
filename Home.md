Welcome to the QuestJS wiki!

This is an experiment in moving Quest, an interactive fiction app, to pure JavaScript.

Quest 5 is written in C#, with some Visual Basic, has its own scripting language, ASL, and also uses JavaScript for the UI. For anyone playing on the web version, the game runs on the textadventures.co.uk server. An app that is entirely JavaScript would run in the player's browser. This would mean:

_Better for players_
* No lag between turns
* Game does not time-out

_Better for authors_
* Authors can upload games to their own web site

_Better for me_
* No need to support legacy games in the app (Quest 5 and the web player both have to support every version of Quest 5, and Quest 4 (and I think all the way back to Quest 1).
* Updates are far easier to publish without legacy support

Alex had some experiments into this before he quit. QuestJS was hoped to convert a Quest .quest file to pure JavaScript. QuestKit was supposed to do pretty much the same as I am doing here. Arguably Squiffy is another attempt, being entirely JavaScript, though without a parser.

A further advantage is that there is a lot of JavaScript code out there that we can add to a project. For example, for rolling dice:

https://github.com/GreenImp/rpg-dice-roller

How far this will get I do not know, but right now it is possible to write a good, well-featured game (as long as you do not mind the lack of an editor).

### Will it be possible to convert existing games?

Short answer: No!

It should be possible to create an additional program that will extract data from the .aslx file to a new game file, but not scripts. As yet, there has been minimal effort towards this.

### Is there an editor?

No. This is something that will be required at some point, but I will not be addressing for a while. It could be written in a cross-platform language such as Java (though as commercial licenses will very soon require payment that is a concern) or Python (if there is a decent UI for Python). It would not be designed to run games, you would do that in your browser, which should make it much easier.

How far it will support scripting is questionable. Writing code should be fine, writing in a GUI as in Quest 5 may or may not happen.

Alex was planning something quite different, with the editor entirely on-line, and also in javaScript. To be honest, my JavaScript is not up to that.

### Language support?

Hopefully it will readily support languages other than English. Currently it is being done via constant strings and functions in lang-en.js. Some are still hard-coded however.

### Other features?

_Advanced world model:_ This is partly done, and partly up to the creator. I think this is almost done.

_TextProcessor:_ This has "mostly" been done. I want to avoid using `eval` because of the security issues. Some of it is the same as Quest, but to keep the code simple, some is a bit different.

_Save/load game:_ This is vital. We can use "local storage" to save in the browser. It is not as simple as Quest 5, as we cannot just save everything - I do not think scripts can be saved. I think you would have to start a fresh game and then over-write the attributes of each item. What do we do about items created on the fly? Will it be necessary to give every function a name? I think this is the big omission at the moment; once it is resolved, a full game will be possible (I just need a game concept).

_Change scripts:_ These are very useful, but I do not know if they can be implemented. It may be we do not need them (as much?) if we use function attributes. If you have a torch, rather than have the "light" attribute change when the "switchedon" state changes, have a light function that returns a value depending on "switchedon".

_UNDO:_ Again would love to have, but no idea how.

_OOPS:_ Ideally would have, but players can scroll back through previous commands, so not that important.

_Timers:_ Built in to JavaScript, so not sure if there is anything for me to do.

_Images, videos, sounds:_ Again, as they are supported by JavaScript, should be easy.

_Hyperlinks:_ I know a lot of people like them, but I cannot work up much enthusiasm. They can be added via the text processor, but the items with dropdown lists is a long way off.

_Map:_ This is JavaScript in Quest 5, using a library, so could be imported. Alternatively, use SVG, allowing rooms to be custom shapes, with each room having its own drawing function.

_Walkthrough:_ It is possible to run a command using `parser.parse`; running a list from file would be easy. Recording them, not so much.

_Gamebook:_ There will be no gamebook mode, as there are good alternatives, such as Squiffy, already. Note that Alex took the same view.


