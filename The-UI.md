You can customise the UI in two places. The first is "styles.css", which has the CSS styles for the game. That is the colours, the fonts and stuff like that.

The "styles.css" file is discussed [here](Styling).

The second is the "settings.js" file, which controls whether the various elements are displayed and the actual text that will appear there (and other things unrelated to the interface..

The "settings.js" file is discussed [here](Settings).





### Further UI Options

You can add a function called `settings.customUI` to add additional features to the page. This example adds another `div` that shows the player's health graphically. This could be positioned using CSS in the styles.css file (you cannot position using JavaScript in this function as it is called before the page has been fully created). This needs to go in setting.js so it is set up before the UI is created (in io.js).


```
settings.customUI = function() {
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

What it does is use `document.writeln` to add additional HTML to the page. It adds a new DIV element containing all the things we want. It uses the existing CSS classes "sidepanes" and "sidepanesRight", the latter styles it like the standard side panes, the latter positions it on the right.

You can add a function, `settings.updateCustomUI`, to have Quest update you UI each turn, for example, to set the value of the player's health in the indicator.

```
settings.updateCustomUI = function() {
  $('#hits-indicator').css('padding-right', 120 * game.player.health / game.player.maxHealth);
};
```


### Other Miscellaneous Options

You can use `settings.afterLoad` to have something happen after a game is saved or loaded. This can be useful if your custom UI needs updating.