_This is still under development to some extent._

In an RPG (Role-Playing Game) the player is generally given the opportunity to customise the protagonist to some degree, and that customisation will then impact how successfully the protagonist can perform tasks in the game, most notably in combat. There will often be opportunities to further upgrade the protagonist as the game continues.

This is not restricted to interactive fiction. Dungeons & Dragons is probably the most example, but computer games like Skyrim and Mass Effect are other examples.

RPGs are complex, and even with this starting point there will be a lot of work. By their nature they tend to be very big - it will take some time for the player to get to level 10, with many long adventures along the way.

### Overview

Use RPG_PLAYER and RPG_NPC for the player and NPCs/monsters, rather than the usual templates. More [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-NPCs-and-Monsters).

Use the WEAPON or SHIELD template. For armour, just use the WEARABLE template. More [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Items).

The protagonist might want to learn new skills and spells. See how [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Skills and-Spells).

Combat is handled by creating an Attack object, that gets processed by various stake-holders before being applied to the target. Details [here](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-The-Attack-Object).

### Multi-User Dungeons

Can you use QuestJS to create a multi-user game?

The answer is yes, but you will have to do some significant coding yourself. You will need a server that the game on the user's computer communicates with, and that may cost money, so is worth researching first. You will also need some kind of user authentication.

To my mind, a bigger issue is you need players. Is it worth taking two years to make your game multi-user if there are never more than six people on-line  at one time?

### Further reading

There are a couple of interesting articles on world building [here](http://web.archive.org/web/20160417165034/http://journal.imaginary-realities.com/volume-07/issue-03/a-text-mud-with-a-working-ecology-system/index.html) and [here](http://web.archive.org/web/20160801181543/http://journal.imaginary-realities.com/volume-06/issue-01/the-successful-quest-builder/index.html).