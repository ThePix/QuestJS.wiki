_This is still under development to some extent._

In an RPG (Role-Playing Game) the player is generally given the opportunity to customise the protagonist to some degree, and that customisation will then impact how successfully the protagonist can perform tasks in the game, most notably in combat. There will often be opportunities to further upgrade the protagonist as the game continues.

This is not restricted to interactive fiction. Dungeons & Dragons is probably the most example, but computer games like Skyrim and Mass Effect are other examples.

RPGs are complex, and even with this starting point there will be a lot of work. By their nature they tend to be very big - it will take some time for the player to get to level 10, with many long adventures along the way.

### Overview

Use RPG_PLAYER and RPG_NPC for the player and NPCs/monsters, rather than the usual templates. More [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-NPCs-and-Monsters).

Use the WEAPON or SHIELD template. For armour, just use the WEARABLE template. More [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Items).

The protagonist might want to learn new skills and spells. See how [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Skills and-Spells).

Combat is handled by creating an Attack object, that gets processed by various stake-holders before being applied to the target. Details [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-The-Attack-Object).

