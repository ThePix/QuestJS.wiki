So you want a character creation screen...

This is not trivial, and the main complication is that you will need to work with HTML to display all the controls you want. If you are familiar with HTML controls, that will be a big help.

Quest 6 has a built-in dialogue that will appear is `startingDialogEnabled` is set to `true`... It just will not doing anything.

We will do a simple dialog just asking for name, sex and background, but really the sky is the limit here. Just be aware that players may be put off if it is too complicated. Consider whether shoe size really matters...

Everything is done via a bunch of settings, the basics of which are here:

```
settings.startingDialogTitle = "Who are you?"
settings.startingDialogWidth = 500
settings.startingDialogHeight = 480
settings.startingDialogHtml = '<p>Empty</p>'
settings.startingDialogOnClick = function() {
  // do stuff
}
settings.startingDialogInit = function() {
  // do stuff
}
settings.startingDialogAlt = function() {
  // do stuff
}
```

The first three are simple; they set the title and size of the dialogue box.

The fourth, `settings.startingDialogHtml` is the HTML code for all the widgets and everything else seen in the dialogue. Here is the code for our simple example:

```
settings.startingDialogHtml = '<p>Name: <input id="namefield" type="text" value="Zoxx" /></p>';
settings.startingDialogHtml += '<p>Male: <input type="radio" id="male" name="sex" value="male">&nbsp;&nbsp;&nbsp;&nbsp;';
settings.startingDialogHtml += 'Female<input type="radio" id="female" name="sex" value="female" checked></p>';
settings.startingDialogHtml += '<p>Job:<select id="job"><option value="fighter">Fighter</option><option value="wizard">Wizard</option></select></p>';
```

The last three settings are functions that run at certain times. `settings.startingDialogOnClick` will run when the player clicks the okay button, so needs to get the data from the form, and apply it to your game. `settings.startingDialogInit` is optional; if present is will run when the dialogue is set up. `settings.startingDialogAlt` is also optional and is run when `startingDialogEnabled` is `false` (if is useful when testing to disable the dialogue, and use this to set some default values).

Here is an example of `settings.startingDialogOnClick` that wil collect the data from the above HTML.

```
settings.startingDialogOnClick = function() {
  const p = game.player;
  p.class = $("#job").val();
  p.isFemale = $("#female").is(':checked');
  p.alias = $("#namefield").val();
}        
```

One useful thing to do in `settings.startingDialogInit` is to move the focus to the first field.

```
settings.startingDialogInit = function() {
  $('#namefield').focus();
}
```