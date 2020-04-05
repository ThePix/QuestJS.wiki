There are two big issues with saving and loading...

_Where to save_ For security reasons JavaScript cannot save a file to the local drive, but can to a special area called "LocalStorage". The alternative is to save to the server, but that then ties it to textadventures.co.uk, and would I guess require some effort on the server.

_What to save_ Quest 5 saves _everything_. When the player loads a saved game, she is really loading a modified version of the original game. If the author has changed or even deleted his game, it does not matter; the player has everything in the save game. That works great most of the time. Where it fails is if the author updates his game, correcting bugs or extending it. When the player loads up her saved game, the bugs are still there, and the new areas inaccessible.

Quest 6 uses a different approach; just saving certain attributes as required, and then loading them on top of the existing game. If an author modifies his game, that modified game will be used as the basis and the attributes of objects in the new game modified. This is, please note, something of a compromise and there are disadvantages, discussed below.


# LocalStorage

Data is stored in LocalStorage in the form of name-value pairs. That could be a name-value pair for every item in the game, but I think is better as one per save game. The player gives a "filename" which is added to the game title to give the name, with everything else as the value.

The player can use the DIR command to see a list of save games, and DEL command to delete.


# Save File Format

The value is the game state, with each segment separated by an exclamation mark. The first four segments are the header, the rest are the body. The header consists of the title, version, comment and timestamp. Each segment of the body is an object in the game.

An object is saved as its name followed by an equals sign followed by either "Object" or by "Clone:" and the name of the clone's prototype, followed by an equals sign, and then the data. Each datam is separated by a semi-colon. Each datum consists of the name, the type and the value, separated by colons.

If a datum is an object, and has a name attribute, the name is saved as type qobject.

If the datam is an array and the first element is a string, it is assumed that all the elements are strings, and it is saved as an array. Other arrays are not saved.

If the datam is a number, a string or true it is saved as such.

Any other objects or values will not be saved.

The body has the save game, and could be encrypted.


# Saving data

Note that symbols used for formatting are escaped using multiple @ symbols, for example a colon is escaped as `@@@cln
@@@`.

# Loading data

When loading data, the system over-writes the values on existing objects. This means that if you have deleted an object in your game during play, and the player then loads a game, that object will still be deleted (and in fact you will get an error). If you have created an object during play, the object will still be there after loading (in fact an error message will be displayed when the object is created if done via the create functions).

You can create clones, as discussed later.

# Customising for other attributes

If an object has a "preSave" function, this will be called before hand, and you could use that to create a new string attribute encoding another data type. The "postLoad" function, called after loading, can be used to go the other way. For templates, use "templatePreSave" and "templatePostLoad". This should call preSave and postLoad respectively. This means that a template can be customised but still allow authors to add their own customisation. Note that we need to be carefully that templates with "templatePreSave" are not combined in one item - if they are, only one "templatePreSave" will apply. Currently ROOM, COUNTABLE and NPC are the only templates that do this.

# New items

This means you cannot _create_ new items during play, as they will not have any functions. However, you can _clone_ objects. When the player does LOAD, all existing clones are deleted before hand. Once the original objects are re-loaded, the clones can be re-created (clones have a "clonePrototype" attribute that points to the original, and gets saved as the name).

# What is saved?

As mentioned, by default only strings, integers, Booleans and string arrays get saved. It should also be noted that only objects directly in `w` will be saved. That does include the `game` object, and obviously items, NPCs, rooms and events are all in `w`. It does not include, for example, exits.

However, rooms are set up to save the "locked" and "hidden" attribute of each exit.

# Possible issues...

How do we ask the player if she wants to save/load if no command bar?

Can custom save attributes hang around from a previous save? For example, if we save an NPC with an agenda, then later the agenda is deleted, if we save again the old agenda will be saved.