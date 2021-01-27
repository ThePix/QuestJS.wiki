There are a lot of settings for Quest 6. This page collects them together.

Name|Type|Default|Description
---|---|---|---
**Meta-data**| | 
title|string|'My New Game Needs A Title'|The title
author|string|'Anonymous'|The author
subtitle|string|-|The sub-title - not used if absent
version|string|1.0|The version
questVersion|string|Current version|The version of Quest
thanks|array of strings|-|Credits
additionalAbout|array of strings|-|Further paragraphs for ABOUT
additionalHelp|array of strings|-|Further paragraphs for HELP
warnings|string|-|Any applicable warnings
**Game play**| | | 
failCountsAsTurn|Boolean|false|If true, a turn passes even if the player types nonsense
lookCountsAsTurn|Boolean|false|If true, a turn passes even if the player does LOOK
saveDisabled|Boolean|false|If true, player cannot save
convertNumbersInParser|Boolean|true|If true, the player can type "two" and the parser will understand it as 2
maxUndo|number|10|Maximum number of times play can do consecutive undo
moneyFormat|string|'$!'|Determines how money is displayed
dateTime|dictionary|*|See [here](https://github.com/ThePix/QuestJS/wiki/Date-and-Time)
setup|function|-|Run just before the game starts
intro|string|-|Printed just before the game starts
afterLoad|function|-|Run after a saved game is loaded
oxfordComma|Boolean|false|Include an extra comma in list
**NPC related**| | | 
noAskTell|Boolean or string|"TALK TO is not a feature in this game."|String saying ASK/TELL is disabled, or false otherwise
noTalkTo|Boolean or string|"ASK/TELL ABOUT is not a feature in this game."|String saying TALK TO is disabled, or false otherwise
givePlayerSayMsg|Boolean|true|If true, a standard message is provided with SAY.
givePlayerAskTellMsg|Boolean|true|If true, a standard message is provided before the response for ASK/TELL ABOUT.
npcReactionsAlways|Boolean|false|If true, NPC reactions are checked even when the NPC is not present
dropdownForConv|Boolean|true|If true, dynamic conversations use a dropdown rather than links
turnsQuestionsLast|number|5|If an NPC asks a question, the player has this many turns to SAY an answer
**Files**| | | 
lang|string|lang-en|Set to the language file of your choice
customExits|Boolean or string|false|Set to the filename to use otherwise false
libraries|array of strings|["_saveload", "_text", "_io", "_command", "_defaults", "_templates", "_world", "_npc", "_parser", "_commands"]|Use push to include extra library files in case this list is out-of-date
customLibraries|array of strings|-|Custom libraries
themes|array of strings|-|CSS files to include from assets/css
styleFile|string|-|CSS file to include from game folder
files|array of strings|["code", "data"]|Game files to load
imagesFolder|string|'assets/images/'|Folder for images
iconsFolder|string|'assets/icons/'|Folder for icons, set to false to turn icons off
videosFolder|string|'assets/video/'|Folder for videos
soundsFileExt|string|'assets/audio/'|Folder for sounds
favicon|string|settings.iconsFolder + 'favicon.png'|Favicon path, filename and extension
**I/O main pane**| | | 
textInput|Boolean|true|If true, player can type in commands
cursor|string|'>'|Prompt for the commands
cmdEcho|Boolean|true|Input commands are repeated on screen
textEffectDelay|number|25|Delay in milliseconds between each character
roomTemplate|*|*|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
toolbar|*|*|See [here](https://github.com/ThePix/QuestJS/wiki/Adding-a-toolbar)
**I/O Side panes**| | | 
panes|string|'left'|Set to 'left', 'right' or 'none' to control placement of the side panes
compassPane|Boolean|true|If true, show the compass rose
symbolsForCompass|Boolean|false|If true, use symbols rather than letters in the compass rose
inventories|*|*|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
panesCollapseAt|number|700|When screen width is less than this the side panes are not shown
mapAndImageCollapseAt|number|1200|When screen width is less than this the map or image window is not shown
statusPane|Boolean or string|'Status'|Title for the status pane, or false to disable
statusWidthLeft|number|120|Width of the left column for the status table
statusWidthRight|number|40|Width of the right column for the status table
status|complicated|*|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
**I/O other**| | | 
customUI|*|*|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
updateCustomUI|*|*|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
darkModeActive|Boolean|false|If true, this is dark mode (unlike most settings this can change during play)
onDarkToggle|function|-|Runs were dark mode is toggled
startingDialogXXX|various|*|See [here](https://github.com/ThePix/QuestJS/wiki/Character-Creation)
mapXXX|various|*|See [here](https://github.com/ThePix/QuestJS/wiki/Adding-A-Map)
silent|Boolean|false|If true, sounds are disabled
**Development**| | | 
reportAllSvg|Boolean|false|If true, when an SVG image is displayed, the raw text will go to the console
test|Boolean|false|If true, the unit testing library will be added
playMode|string|'play'|Set to 'play', 'dev' or 'beta'

* Indicates the value is too complicated to fit in the table, go see the linked page
