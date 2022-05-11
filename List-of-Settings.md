There are a lot of settings for Quest 6. This page collects most of them together. Note that you can add you own attributes too, just bear in mind that they will not get saved when the user saves her game.

There is an explanation of many of these [here](https://github.com/ThePix/QuestJS/wiki/Settings), but it is not as comprehensive.


<table>
<tr><th>Name</th><th>Type</th><th>Default</th><th>Description</th></tr>
<tr><th colspan="4">Set in game/settings.js</th></tr>
<tr><td>title</td><td>string</td><td>'Your new game'</td><td>The title</td></tr>
<tr><td>author</td><td>string</td><td>'Your name here'</td><td>The author</td></tr>
<tr><td>version</td><td>string</td><td>0.1</td><td>The version</td></tr>
<tr><td>thanks</td><td>array of strings</td><td>[]</td><td>Credits</td></tr>
<tr><td>warnings</td><td>string</td><td>"No warnings have been set for this game."</td><td>Any applicable warnings</td></tr>
<tr><td>playMode</td><td>string</td><td>'play'</td><td>Set to 'play', 'dev' or 'beta'</td></tr>
<tr><th colspan="4">Other meta-data</th></tr>
<tr><td>subtitle</td><td>string</td><td>-</td><td>The sub-title - not used if absent</td></tr>
<tr><td>questVersion</td><td>string</td><td>Current version</td><td>The version of Quest</td></tr>
<tr><td>additionalAbout</td><td>dictionary</td><td>-</td><td>Further paragraphs for ABOUT; the key is used as a sub-title and will appear in italics</td></tr>
<tr><td>additionalHelp</td><td>array of strings</td><td>-</td><td>Further paragraphs for HELP</td></tr>
<tr><td>saveLoadExcludedAtts</td><td>array of strings</td><td>*</td><td>These attributes will not get saved. By default it already includes several important values, so only modify this list using "push".</td></tr>
<tr><th colspan="4">Files</th></tr>
<tr><td>lang</td><td>string</td><td>lang-en</td><td>Set to the language file of your choice</td></tr>
<tr><td>customExits</td><td>Boolean or string</td><td>false</td><td>Set to the filename to use otherwise false</td></tr>
<tr><td>files</td><td>array of strings</td><td>["code", "data"]</td><td>Game files to load</td></tr>
<tr><td>libraries</td><td>array of strings</td><td>["_saveload", "_text", "_io", "_command", "_defaults", "_templates", "_world", "_npc", "_parser", "_commands"]</td><td>Use push to include extra library files in case this list is out-of-date</td></tr>
<tr><td>customLibraries</td><td>array of strings</td><td>-</td><td>Custom libraries</td></tr>
<tr><td>imagesFolder</td><td>string</td><td>'assets/images/'</td><td>Folder for images</td></tr>
<tr><td>iconsFolder</td><td>string</td><td>'assets/icons/'</td><td>Folder for icons, set to false to turn icons off</td></tr>
<tr><td>soundsFolder</td><td>string</td><td>'assets/audio/'</td><td>Folder for sounds</td></tr>
<tr><td>videosFolder</td><td>string</td><td>'assets/video/'</td><td>Folder for videos</td></tr>
<tr><td>styleFile</td><td>string</td><td>-</td><td>CSS file to include from game folder</td></tr>
<tr><td>themes</td><td>array of strings</td><td>['sans-serif']</td><td>CSS files to include from assets/css (default set in gamesettings)</td></tr>
<tr><td>favicon</td><td>string</td><td>settings.iconsFolder + 'favicon.png'</td><td>Favicon path, filename and extension</td></tr>
<tr><td>test</td><td>Boolean</td><td>false</td><td>If true, the unit testing library will be added</td></tr>
<tr><td>soundsFileExt</td><td>string</td><td>'.mp3'</td><td>The filename extension (and hence type) for sound files</td></tr>

<tr><th colspan="4">Game play</th></tr>
<tr><td>failCountsAsTurn</td><td>Boolean</td><td>false</td><td>If true, a turn passes even if the player types nonsense</td></tr>
<tr><td>lookCountsAsTurn</td><td>Boolean</td><td>false</td><td>If true, a turn passes even if the player does LOOK</td></tr>
<tr><td>beforeEnter</td><td>function</td><td>{}</td><td>Run before player enters a location, after the location's beforeEnter has run.</td></tr>
<tr><td>afterEnter</td><td>function</td><td>{}</td><td>Run after player enters a location, after the location's afterEnter has run.</td></tr>
<tr><td>saveDisabled</td><td>Boolean</td><td>false</td><td>If true, player cannot save</td></tr>
<tr><td>convertNumbersInParser</td><td>Boolean</td><td>true</td><td>If true, the player can type "two" and the parser will understand it as 2</td></tr>
<tr><td>maxUndo</td><td>number</td><td>10</td><td>Maximum number of times play can do consecutive undo</td></tr>
<tr><td>moneyFormat</td><td>string</td><td>'$!'</td><td>Determines how money is displayed</td></tr>
<tr><td>dateTime</td><td>dictionary</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/Date-and-Time)</td></tr>
<tr><td>setup</td><td>function</td><td>-</td><td>Run just before the game starts</td></tr>
<tr><td>intro</td><td>string</td><td>-</td><td>Printed just before the game starts</td></tr>
<tr><td>afterTurn</td><td>array of functions</td><td>[]</td><td>Functions run after each turn</td></tr>
<tr><td>afterLoad</td><td>function</td><td>-</td><td>Run after a saved game is loaded</td></tr>
<tr><td>oxfordComma</td><td>Boolean</td><td>false</td><td>Include an extra comma in list</td></tr>
<tr><td>fluids</td><td>arrays of strings</td><td>[]</td><td>A list of the liquids and other fluids in the game.</td></tr>
<tr><td>openQuotation</td><td>string</td><td>"'"</td><td>Used by "dialogue" text processor</td></tr>
<tr><td>closeQuotation</td><td>string</td><td>"'"</td><td>Used by "dialogue" text processor</td></tr>
<tr><th colspan="4">NPC related</th></tr>
<tr><td>noAskTell</td><td>Boolean or string</td><td>"TALK TO is not a feature in this game."</td><td>String saying ASK/TELL is disabled, or false otherwise</td></tr>
<tr><td>noTalkTo</td><td>Boolean or string</td><td>"ASK/TELL ABOUT is not a feature in this game."</td><td>String saying TALK TO is disabled, or false otherwise</td></tr>
<tr><td>givePlayerSayMsg</td><td>Boolean</td><td>true</td><td>If true, a standard message is provided with SAY.</td></tr>
<tr><td>givePlayerAskTellMsg</td><td>Boolean</td><td>true</td><td>If true, a standard message is provided before the response for ASK/TELL ABOUT.</td></tr>
<tr><td>npcReactionsAlways</td><td>Boolean</td><td>false</td><td>If true, NPC reactions are checked even when the NPC is not present</td></tr>
<tr><td>dropdownForConv</td><td>Boolean</td><td>true</td><td>If true, dynamic conversations use a dropdown rather than links</td></tr>
<tr><td>turnsQuestionsLast</td><td>number</td><td>5</td><td>If an NPC asks a question, the player has this many turns to SAY an answer</td></tr>
<tr><td>roomCreateFunc</td><td>function</td><td>-</td><td>The is run after each room is created</td></tr>
<tr><td>itemCreateFunc</td><td>function</td><td>-</td><td>The is run after each item is created</td></tr>

<tr><th colspan="4">I/O main pane</th></tr>
<tr><td>textInput</td><td>Boolean</td><td>true</td><td>If true, player can type in commands</td></tr>
<tr><td>cursor</td><td>string</td><td>'>'</td><td>Prompt for the commands</td></tr>
<tr><td>cmdEcho</td><td>Boolean</td><td>true</td><td>Input commands are repeated on screen</td></tr>
<tr><td>textEffectDelay</td><td>number</td><td>25</td><td>Delay in milliseconds between each character</td></tr>
<tr><td>roomTemplate</td><td>*</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)</td></tr>
<tr><td>toolbar</td><td>*</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/Adding-a-toolbar)</td></tr>

<tr><th colspan="4">I/O Side panes</th></tr>
<tr><td>panes</td><td>string</td><td>'left'</td><td>Set to 'left', 'right' or 'none' to control placement of the side panes</td></tr>
<tr><td>compassPane</td><td>Boolean</td><td>true</td><td>If true, show the compass rose</td></tr>
<tr><td>symbolsForCompass</td><td>Boolean</td><td>true</td><td>If true, use symbols rather than letters in the compass rose</td></tr>
<tr><td>inventories</td><td>*</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)</td></tr>
<tr><td>panesCollapseAt</td><td>number</td><td>700</td><td>When screen width is less than this the side panes are not shown</td></tr>
<tr><td>mapAndImageCollapseAt</td><td>number</td><td>1200</td><td>When screen width is less than this the map or image window is not shown</td></tr>
<tr><td>statusPane</td><td>Boolean or string</td><td>'Status'</td><td>Title for the status pane, or false to disable</td></tr>
<tr><td>statusWidthLeft</td><td>number</td><td>120</td><td>Width of the left column for the status table</td></tr>
<tr><td>statusWidthRight</td><td>number</td><td>40</td><td>Width of the right column for the status table</td></tr>
<tr><td>status</td><td>complicated</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)</td></tr>
<tr><th colspan="4">I/O other</th></tr>
<tr><td>customUI</td><td>*</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)</td></tr>
<tr><td>updateCustomUI</td><td>*</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/The-UI)</td></tr>
<tr><td>darkModeActive</td><td>Boolean</td><td>false</td><td>If true, this is dark mode (unlike most settings this can change during play)</td></tr>
<tr><td>onDarkToggle</td><td>function</td><td>-</td><td>Runs were dark mode is toggled</td></tr>
<tr><td>startingDialogXXX</td><td>various</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/Character-Creation)</td></tr>
<tr><td>mapXXX</td><td>various</td><td>*</td><td>See [here](https://github.com/ThePix/QuestJS/wiki/Adding-A-Map)</td></tr>
<tr><td>silent</td><td>Boolean</td><td>false</td><td>If true, sounds are disabled</td></tr>
<tr><td>convertDoubleDash</td><td>Boolean</td><td>false</td><td>If true, a -- in the outut text will get converted to a single long dash</td></tr>
<tr><td>getDefaultRoomHeading</td><td>function</td><td>-</td><td>Function should return a string to use for the room heading; generally based on the alias with the desired capitalisation</td></tr>



<tr><th colspan="4">Development</th></tr>
<tr><td>reportAllSvg</td><td>Boolean</td><td>false</td><td>If true, when an SVG image is displayed, the raw text will go to the console</td></tr>
<tr><td>statsData</td><td>array of dictionaries</td><td>*</td><td>Used by the STATS command, see [here](https://github.com/ThePix/QuestJS/wiki/Debugging#statistics)</td></tr>
<tr><td>disableWaitInDevMode</td><td>Boolean</td><td>false</td><td>If true the game will ignore `wait` and `pause` when in development mode</td></tr>

</table>


* Indicates the value is too complicated to fit in the table, go see the linked page