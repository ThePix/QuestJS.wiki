We definitely need a save/load mechanism. For security reasons JavaScript cannot save a file to the local drive, but can to a special area called "LocalStorage". The alternative is to save to the server, but that then ties it to textadventures.co.uk, and would I guess require some effort on the server.

# LocalStorage

Data is stored in LocalStorage in the form of name-value pairs. That could be a name-value pair for every item in the game, but I think is better as one per save game. The player gives a "filename" which is added to the game title to give the name, with everything else as the value.

The value has two parts, the head and the body. The head contains the game name and version and the timestamp and an optional comment. The body has the save game, and could be encrypted.

The player can use the DIR command to see a list of save games.

# Saving data

The actual data saved is the attributes of each item, excluding functions and objects (in fact, currently only strings, Booleans and integers). If "examine" and "desc" are changed (and are strings), this must be flagged so these attributes get saved by setting mutableDesc or mutableExamine to true for that object (you may find it more convenient to do that in data.js for any object where it can potentially happen).

If an object has a "customSave" function, this will be called before hand, and you could use that to create a new string attribute encoding another data type. The "customLoad" function, called after loading, can be used to go the other way.

Data for each object is separated by a vertical bar. Each object is stored as the object name, followed by an equals, followed by the data. The data should be encoded by the item's "getSaveString". By default each name-value pair is stored separated by a semi-colon, with a colon between the name and the value, and values that are strings in double quotes.

Note that symbols used for formatting are escaped using multiple @ symbols, for example double quotes is escaped as `@@@dq@@@`.

# Loading data

To load data, it would be necessary to load the game first, and then over-write all values (including "examine" and "desc" if saved). Each item should have a "setLoadString" function attribute that can take the data saved and over-write the attributes.

# New items

This means you cannot create new items during play, as they will not have any functions. However, you can clone objects, and hopefully they can be re-cloned and then the attributes set. This has yet to be implemented, however.

# Interface

How do we ask the player if she wants to save/load if no command bar?