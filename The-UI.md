You can customise the UI in three places. The first is "styles.css", which unsurprisingly has the CSS styles for the game. The second is the "settings.js" file. The third is the files in the "images" folder.

The "settings.js" file is also discussed [here](Settings).

### Fonts

As with Quest 5, you can use Google fonts. You can addas many as you like. Go [here](https://fonts.google.com/) to select the fonts. Select the ones you want by clicking the plus sign at the top right of the font. The web site will remember each selection. When you have all that you want, click the bar at the bottom, to see the list.

About half way down the box you should see "@IMPORT", click on that and something like this should appear:

```
<style>
@import url('https://fonts.googleapis.com/css?family=Charm|Lato');
</style>
```

You just need that middle line. Copy that one line to the top of the "style.css" file.

Go back to the web page, and a bit lower down you will see a number of lines like this (one line for each font you picked):

```
font-family: 'Lato', sans-serif;
font-family: 'Charm', cursive;
```

You need to copy these to the styles you want them to apply to. Here is an example of the first few lines of the "styles.css" file adding two new fonts, and applying "Montserrat" as the default to the body element:

```
@import url('https://fonts.googleapis.com/css?family=Montserrat|ZCOOL+XiaoWei');

body {
  color: black;
  font-family: 'Montserrat', sans-serif;;
}
```

The important elements are probably `#main` for the main text and `.sidepanes` for the sine panes, if used.

Ensure you select fonts that are easy to read, and, for the side panes, reasonably compact.

### The side panes

You can control the position of the side panes in "settings.js" with the `PANES` value. The background is a file called "images\back.png", and the dividers in "images\div.png" (you can change the background image in styles/style.css", and the divider is set with the DIVIDER constant in "settings.js"). Take a look to see how they are designed to fit together. They should both be 160 pixels wide.

Alternatively, remove the DIVIDER constant altogether. You can then set up `.paneDiv` in style.css, setting the style for each pane, giving it a fancy border.
```
.paneDiv {
  background-color: #ffff00;
  width:150px;
  margin-left:5px;
  border: black solid 1px;
  border-radius: 3px;
}
```

[Border images](https://developer.mozilla.org/en-US/docs/Web/CSS/border-image) give a lot of scope for further customisation.


### Further UI Options

You can add a function called "ioCreateCustom" to add features to the page. This example adds another `div` that shows the player's health graphically. This could be positioned using CSS in the styles.css file.

```
const ioCreateCustom = function() {
  document.writeln('<div id="rightpanel" class="sidepanes sidepanesRight">');
  document.writeln('<div id="rightstatus">');
  document.writeln('<table align="center">');
  document.writeln('<tr><td><b>Health</b></td></tr>');
  document.writeln('<tr><td style="border: thin solid black;background:white;text-align:left;\"><span id="hits-indicator" style="background-color:green;padding-right:100px;"></span></td></tr>');
  document.writeln('</table>');
  document.writeln('</div>');
  document.writeln('</div>');
};
```
This needs to go in setting.js so it is set up before the UI is created (in io.js).

You can add a function, ioUpdateCustom, to have Quest update you UI each turn, for example, to set the value of the player's health in the indicator.

```
const ioUpdateCustom = function() {
  $('#hits-indicator').css('padding-right', 120 * game.player.health / game.player.maxHealth);
};
```


### Other Miscellaneous Options

You can use afterSave and afterLoad to have something happen after a game is saved or loaded.

```
settings.afterSave = function(filename) {
  // do stuff
}

settings.afterLoad = function() {
  // do stuff
}
```

