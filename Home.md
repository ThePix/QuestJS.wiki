_Welcome to the Quest 6 wiki!_

Quest 6 is a framework for creating parser-based text adventures. As yet there is no editor (but it is under development), but there is a tutorial to walk you through creating a simple game, and the system is sufficiently complete that you can use that to create games of any complexity. This is still in development, and the files do get updated occasionally, though it is fairly stable now.

# Why Use Quest 6?

The Quest system has been around for twenty years. Quest 6 draws on that experience to offer a mature, full-featured system, capable to handling the most complex game mechanics.

What makes Quest 6 different to earlier versions of Quest is that it is written entirely in JavaScript. This has two very important advantages:

_Games run in the browser._ Everyone has a web browser, which means everyone already has all the software they need to run your game. You can just upload the files to your web site, or zip them and upload them to textadventures.co.uk, and it will just work. Also, because the game runs in the browser, not on a server, there is no lag and no timeout, and players can save their game progress on their own PCs to "localStorage".

_Anything can be customised._ The whole system is written in the same language you create your game in, and the entire framework is part of your game package. Anything you want to change, you can. You can re-write the parser, you can rebuild the interface from scratch, you can slightly tweak how containers work. It is all there for you.

Quest 6 (like Quest 5) is open source.

If you already know JavaScript, you already have a great head-start. If you do not know JavaScript, you are about to start learning one of the most important computer languages of the Internet!

# Tutorial

* [First steps](https://github.com/ThePix/QuestJS/wiki/Tutorial-1:-First-steps)
* [Rooms and Exits](https://github.com/ThePix/QuestJS/wiki/Tutorial-2:-Rooms-and-exits)
* [Items](https://github.com/ThePix/QuestJS/wiki/Tutorial-3:-Items)
* [Templates](https://github.com/ThePix/QuestJS/wiki/Tutorial-4:-Templates)
* [Items and rooms again](https://github.com/ThePix/QuestJS/wiki/Tutorial-5:-Items-and-rooms-again)
* [More items](https://github.com/ThePix/QuestJS/wiki/Tutorial-6:-More-items)
* [Locks](https://github.com/ThePix/QuestJS/wiki/Tutorial-7:-Locks)
* [Commands](https://github.com/ThePix/QuestJS/wiki/Tutorial-8:-Commands)
* [Complex mechanisms](https://github.com/ThePix/QuestJS/wiki/Tutorial-9:-Complex-mechanisms)
* [Uploading to textadventures.co.uk](https://github.com/ThePix/QuestJS/wiki/Tutorial-%CE%A9:-Uploading)

# The game world

* [Attributes for items](Attributes-for-items)
* [Attributes for rooms](Attributes-for-rooms)
* [Functions](Functions)
* [Text processor](The-Text-Processor)
* [Handling events (and turnscripts)](Handling-events-(and-turnscripts))
* [Countables](https://github.com/ThePix/QuestJS/wiki/Template:-COUNTABLE)
* [Transit systems ](https://github.com/ThePix/QuestJS/wiki/Template:-TRANSIT-and-TRANSIT-BUTTON)
* [Custom types](Custom-types)
* [UNDO](The-UNDO-Command)

# Commands

* [Basic commands](https://github.com/ThePix/QuestJS/wiki/Tutorial-8:-Commands) (from the tutorial)
* [Complex commands](Creating-Commands)
* [Note on command results](Command-results)

# The User Experience

* [Settings](Settings)
* [The UI](The-UI)
* [Unit testing](https://github.com/ThePix/QuestJS/wiki/Unit-testing)
* [Menus and pauses](Menus-and-pauses)

# Handing NPCs

* [Attributes](https://github.com/ThePix/QuestJS/wiki/NPCs:-Attributes)
* [Allowing the player to give commands](https://github.com/ThePix/QuestJS/wiki/NPCs:-Allowing-the-player-to-give-commands)
* [Conversations](https://github.com/ThePix/QuestJS/wiki/NPC:-Conversations)
* [Following an agenda](https://github.com/ThePix/QuestJS/wiki/NPC:-Following-an-agenda)

# Notes for Developers

* [Implementation notes](Implementation-notes) (initialisation order, data structures)
* [Files](Files)
* [Outstanding features](Outstanding-Features)
* [Save/load](Save-Load)
* [The parser](The-Parser)
* [The Language File](https://github.com/ThePix/QuestJS/wiki/The-Language-File)
