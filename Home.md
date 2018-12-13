Welcome to the QuestJS wiki!

This is an experiment in moving Quest, an interactive fiction app, to pure JavaScript.

Quest 5 is written in C#, with some Visual Basic, has its own scripting language, ASL, and also uses JavaScript for the UI. For anyone playing on the web version, the game runs on the textadventures.co.uk server. An app that is entirely JavaScript would run in the player's browser. This would mean:

* No lag between turns
* No need to support legacy games in the app
* Authors can upload games to their own web site
* Updates are far easier to publish without legacy support

Alex had some experiments into this before he quit. QuestJS was hoped to convert a Quest .quest file to pure JavaScript. QuestKit was supposed to do pretty much the same as this. Arguably Squiffy is another attempt, being entirely JavaScript, though without a parser.

Whether this will get anywhere I do not know, but I am learning about JavaScript a lot!

A further advantage is that there is a lot of JavaScript code out there that we can add to a project. For example, for rolling dice:

https://github.com/GreenImp/rpg-dice-roller

### Will it be possible to convert existing games?

Short answer: No!

It should be possible to create an additional program that will extract data from the .aslx file to a new game file, but not scripts.

### Is there an editor?

No. This is something that will be required at some point, but I will not be addressing for a while. It could be written in a cross-platform language such as Java or Python (if there is a decent UI for Python). It would not be designed to run games, you would do that in your browser, which should make it much easier.

How far it will support scripting is questionable. Writing code should be fine, writing in a GUI as in Quest 5 may or may not happen.

### Language support?

Hopefully it will readily support languages other than English, though I am unsure how that will be done. The current Quest way will probably not work. Currently it is being done via constants in settings.js

### Other features?

Things that I intend to support

- TextProcessor
- Advanced world model

Things I want but as yet have no idea how

- Save/load game
- Change scripts
- UNDO and OOPS

Things that are currently low priority, but probably relatively easy to do yourself

- Timers
- Images, videos, sounds

Things that are currently low priority

- Hyperlinks
- Map
- Walkthrough

There will be no gamebook mode, as there are good alternatives, such as Squiffy, already.


