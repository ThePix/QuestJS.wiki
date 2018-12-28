We definitely need a save/load mechanism. For security reasons JavaScript cannot save a file to the local drive, but can to a special area called "LocalStorage". The alternative is to save to the server, but that then ties it to textadventures.co.uk, and would I guess require some effort on the server.

# LocalStorage

Data is stored in LocalStorage in the form of name-vale pairs. That could be a name-value pair for every item in the game, but I think is better as one per save game. The player can be asked for a save name, and the game is added as the value.

The value would gave two parts, the head and the body. The head would contain the game name and version and the timestamp (and a summary or comment?). The body has the save game, and could be encrypted. In theory, the player could look through a list of save games.

# Saving data

The actual data saved would be the attributes of each item, excluding functions. If "examine" and "desc" are changed, this must be flagged so these attributes get saved.

# Loading data

To load data, it would be necessary to load the game first, and then over-write all values (including "examine" and "desc" if saved). This means function attributes.

# New items

This means you cannot create new items during play, as they will not have any functions. However, you can clone objects, and hopefully they can be re-cloned and then the attributes set.

# Interface

How do we ask the player if she wanys to save/load? Esp. if no command bar.