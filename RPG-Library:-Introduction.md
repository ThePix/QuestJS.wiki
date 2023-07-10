_This is still under development to some extent._

In an RPG (Role-Playing Game) the user is generally given the opportunity to customise the protagonist to some degree, and that customisation will then impact how successfully the protagonist can perform tasks in the game, most notably in combat. There will often be opportunities to further upgrade the protagonist as the game continues.

This is not restricted to interactive fiction. Dungeons & Dragons is probably the most example, but computer games like Skyrim and Mass Effect are other examples.

RPGs are complex, and even with this starting point there will be a lot of work. By their nature they tend to be very big - it will take some time for the player to get to level 10, with many long adventures along the way. On the other hand there may be a low expectation in the level of detail required for each room and less need to implement everything, and you may be able to generate some areas procedurally.

### Including in your game

Due to its size, the RPG module is split across several files, and it is convenient to keep it separate to the rest. It is therefore in its own folder. 
This works a little differently to the other optional library files; you need to tell Quest the folder, and then the files in there.

```JavaScript
settings.customLibraries.push({
  folder:'rpg',
  files:["lang-en", "rpg", "skill", "attack", "item_templates", "npc_templates", "commands",],
})
```

If you are using a different language, you will need to include your own language file (and indeed create your own language file). There are other files in the folder you might also want to add.


### Contents

[_Getting Started_](https://github.com/ThePix/QuestJS/wiki/RPG:-Getting-started) How to add the libraries to your game, set up the player and create a few of the basics.

[_Items_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Items) Use the WEAPON or SHIELD template. For armour, just use the WEARABLE template. You can also create amulets, scrolls, potions and spellbooks.

[_NPCs and Monsters_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-NPCs-and-Monsters) Use RPG_PLAYER and RPG_NPC for the player and NPCs (that includes any monsters), rather than the usual templates.

[_Templates for monsters_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Systema-Naturae) Various templates are available (with a fantasy bias!).

[_Spawning_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Spawning-monsters-and-items) How to spawn monsters and items

[_NPC Behavior_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-NPC-Behaviour): Attacking and guarding.

[_NPC Attributes_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-List-of-Attributes)

[_Skills and spells_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Skills-and-Spells) Special skills for warriors are handled much like spells, and there is a lot of scope!

[_Limiting Magic_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Limiting-Magic) Adding power points/mana, Vancian magic, cooldown, etc.

[_Effects_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Effects) Spells can put special conditions - _effects_ - on a character or item.

[_Attack_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-The-Attack-Object) Combat is handled by creating an Attack object, which gets processed by various stake-holders before being applied to the target. It all happens in the background, but an idea of how that works is useful.

[_Communication_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Communicating-NPCs) If the player attacks one guard, the rest should join the battle!

[_User Interface_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-User-Interface) Under construction...

[_Extra functions_](https://github.com/ThePix/QuestJS/wiki/RPG-Library:-Extra-Functions) Functions you may find useful.

[_Character Creation Dialog_](https://github.com/ThePix/QuestJS/wiki/Character-Creation) Let the user create their custom character.

### A Note About Genre

This is geared towards a classic fantasy world. I think the world model used by parser-games lends itself to hand-to-hand combat, rather than ranged combat where the user might expect to shoot a target several locations away. However, the library can be readily adapted to any system.

If you are wondering how this would work for your preferred genre, I would suggest you start by writing out a couple of transcripts of how a possible combat might go. That will force you to think about what commands the user will type, and what sort of responses will be appropriate. If the transcripts work, then your game should work.

### A Note about Multi-User Dungeons

Can you use QuestJS to create a multi-user game?

The answer is yes, but you will have to do some significant coding yourself. You will need a server that the game on the user's computer communicates with, and that may cost money, so is worth researching first. You will also need some kind of user authentication.

To my mind, a bigger issue is you need _players_. Is it worth taking two years to make your game multi-user if there are never more than six people on-line at one time and they rarely meet one another?

### Further reading

See [here](https://github.com/ThePix/QuestJS/wiki/Date-and-Time#custom-calendars) for how to create a custom calendar.

One way to create a large game is to break it into parts, and actually create several games, each a part of the whole. You could add additional parts at a later date. See [here](https://github.com/ThePix/QuestJS/wiki/Chaining-Several-Games-Together).

There are a couple of interesting off-site articles on world building [here](http://web.archive.org/web/20160417165034/http://journal.imaginary-realities.com/volume-07/issue-03/a-text-mud-with-a-working-ecology-system/index.html) and [here](http://web.archive.org/web/20160801181543/http://journal.imaginary-realities.com/volume-06/issue-01/the-successful-quest-builder/index.html).