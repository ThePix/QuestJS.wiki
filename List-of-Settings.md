There are a lot of settings for Quest 6. this page collects them together.

Name|Type|Description
---|---|---
**Meta-data**| | 
title|string|The title
author|string|The author
subtitle|string|The sub-title 
version|string|The version
thanks|array of strings|Credits
additionalAbout|array of strings|Further paragraphs for ABOUT
additionalAbout|array of strings|Further paragraphs for HELP
warnings|string|Any applicable warnings
**Game play**| | 
failCountsAsTurn|Boolean|If true, a turn passes even if the player types nonsense
lookCountsAsTurn|Boolean|If true, a turn passes even if the player does LOOK
saveDisabled|Boolean|If true, player cannot save
convertNumbersInParser|Boolean|If true, the player can type "two" and the parser will understand it as 2
maxUndo|number|Maximujm number of times play can do consecutive undo
moneyFormat|string|Determines how money is displayed
dateTime|dictionary|See [here](https://github.com/ThePix/QuestJS/wiki/Date-and-Time)
setup|function|Run just before the game starts
intro|string|Printed just before the game starts
afterLoad|function|Run after a saved game is loaded
oxfordComma|Boolean|Include an extra comma in list
**NPC related**| | 
noAskTell|Boolean or string|String saying ASK/TELL is disabled, or false otherwise
noTalkTo|Boolean or string|String saying TALK TO is disabled, or false otherwise
givePlayerAskTellMsg|Boolean|If true, a standard mesage is provided before the response.
npcReactionsAlways|Boolean|If true, NPC reactions are checked even when the NPC is not present
dropdownForConv|Boolean|If true, dynamic conversations use a dropdown rather than links
**Files**| | 
lang|string|Set to the language file of your choice
customExits|Boolean or string|Set to the filename to use otherwise false
libraries|array of strings|Use push to include extra library files
customLibraries|array of strings|Custom libraries
themes|array of strings|CSS files to include from assets/css
styleFile|string|CSS file to include from game folder
files|array of strings|Game files to load
imagesFolder|string|Folder for images
iconsFolder|string|Folder for icons, set to false to turn icons off
videosFolder|string|Folder for videos
soundsFileExt|string|Folder for sounds
favicon|string|Favicon path, filename and extension
**I/O main pane**| | 
textInput|Boolean|If true, player can type in commands
cursor|string|Prompt for the commands
cmdEcho|Boolean|Input commands are repeated on screen
typewriter|Boolean| If true there is a delay between each character when text is printed
typewriterDelay|number|Delay in milliseconds between each character
roomTemplate|complicated|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
toolbar|complicated|See [here](https://github.com/ThePix/QuestJS/wiki/Adding-a-toolbar)
**I/O Side panes**| | 
panes|string|Set to 'left', 'right' or 'none' to control placement of the side panes
compassPane|Boolean|If true, show the compass rose
symbolsForCompass|Boolean|If true, use symbols rather than letters in the compass rose
inventories|complicated|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
panesCollapseAt|number|When screen width is less than this the side panes are not shown
mapAndImageCollapseAt|number|When screen width is less than this the map or image window is not shown
statusPane|Boolean or string|Title for the status pane, or false to disable
statusWidthLeft|number|Width of the left column for the status table
statusWidthRight|number|Width of the right column for the status table
status|complicated|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
**I/O other**| | 
customUI|complicated|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
updateCustomUI|complicated|See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)
darkModeActive|Boolean|If true, this is dark mode (unlike most settings this can change during play)
onDarkToggle|function|Runs were dark mode is toggled
startingDialogXXX|various|See [here](https://github.com/ThePix/QuestJS/wiki/Character-Creation)
mapXXX|various|See [here](https://github.com/ThePix/QuestJS/wiki/Adding-A-Map)
**Development**| | 
reportAllSvg|Boolean|If true, when an SVG image is displayed, the raw text will go to the console
test|Boolean|If true, the unit testing library will be added
playMode|string|Set to 'play', 'dev' or 'beta'


