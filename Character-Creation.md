So you want a character creation screen...

This is not trivial, and the main complication is that you will need to work with HTML to display all the controls you want. If you are familiar with HTML controls, that will be a big help.

Quest 6 has a built-in dialogue that will appear if `settings.startingDialogEnabled` is set to `true`... It just will not doing anything.

We will do a simple dialog just asking for name, sex and background, but really the sky is the limit here. Just be aware that players may be put off if it is too complicated. Consider whether shoe size really matters...

Everything is done via a bunch of settings, the basics of which are here:

```javascript
settings.startingDialogTitle = "Who are you?"
settings.startingDialogWidth = 500
settings.startingDialogHeight = 480
settings.startingDialogButton = 'OK'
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

The first four are simple; they set the title and size of the dialogue box, plus the text on the button.

The fourth, `settings.startingDialogHtml` is the HTML code for all the widgets and everything else seen in the dialogue. Here is the code for our simple example. I find it easier to build up long strings in steps, but you could do this in one very long line.

```javascript
settings.startingDialogHtml = '<p>Name: <input id="namefield" type="text" value="Zoxx" /></p>'
settings.startingDialogHtml += '<p>Male: <input type="radio" id="male" name="sex" value="male">&nbsp;&nbsp;&nbsp;&nbsp;'
settings.startingDialogHtml += 'Female<input type="radio" id="female" name="sex" value="female" checked></p>'
settings.startingDialogHtml += '<p>Job:<select id="job"><option value="fighter">Fighter</option><option value="wizard">Wizard</option></select></p>'
```

The last three settings are functions that run at certain times. `settings.startingDialogOnClick` will run when the player clicks the okay button, so needs to get the data from the form, and apply it to your game. `settings.startingDialogInit` is optional; if present is will run when the dialogue is set up.

The `settings.startingDialogAlt` is also optional and is run when `startingDialogEnabled` is `false`. It is useful to disable the dialogue when you are developing your game; you can use this to set some default values.

Here is an example of `settings.startingDialogOnClick` that will collect the data from the above HTML.

```javascript
settings.startingDialogOnClick = function() {
  const p = game.player
  p.class = document.querySelector("#job").value
  p.isFemale = document.querySelector("#female").checked
  p.alias = document.querySelector("#namefield").value
}        
```

One useful thing to do in `settings.startingDialogInit` is to move the focus to the first field.

```javascript
settings.startingDialogInit = function() {
  document.querySelector('#namefield').focus();
}
```

### Add a slider

_NOTE: This does not work. Looking for a non-jQuery solution_

There is no built-in slider in HTML, but there is in JQuery, and Quest 6 has a function to sort out most of it for you. You need to put in a DIV element in the HTML where the slider is to be, with an id. This example two are added, "magic" and "job".

```
<div id="magic"/>
<div id="job"/>
```

Then in `settings.startingDialogInit` call `io.addSlider` to add the actual slider. The "magic" slider is for a number, from 0 to 100. The "job" slider is for set values, as listed in the array. The first parameter is the ID you gave the DIV.

```javascript
settings.startingDialogInit = function() {
  io.addSlider('magic', 100)
  io.addSlider('job', ['Alchemist', 'Ranger', 'Bard', 'Spirit warrior', 'Shaman'])
  $('#namefield').focus()
}
```

Your `settings.startingDialogOnClick` might look like this. Note that "magic" is set to the number, whilst "job" is set to the associated string.

```javascript
settings.startingDialogOnClick = function() {
  const p = game.player
  p.alias = $("#namefield").val()
  p.magic = $('#magic-slider').slider('value')
  p.job = settings.sliders.job.values[$('#job-slider').slider('value')]
}
```

The default is for the slider to have the name and value above the widget, and the value will update as the player moves the control. However, you can change the text yourself by adding a function to `io.addSlider`.

In this example, the "magic" slider above is modified so as "magic" is raised, "combat" is lowered, making the player decide which will be sacrificed.

```javascript
  io.addSlider('magic', 100, function(value) {
    $('#magic-text').html('Magic: ' + value + ', Combat: ' + (100 - value))
  })
```

What if we want several sliders that interact? Well that will get complicated, but here is a starting point. The player can set "magic" and "combat" from sliders; "wealth" is derived from that. First, we need an extra bit of HTML where the "wealth" will get displayed.

```javascript
settings.startingDialogHtml += '<div id="magic"/>'
settings.startingDialogHtml += '<div id="combat"/>'
settings.startingDialogHtml += '<div id="wealth"><p id="wealth-text"/></div>'
```

Then we set up the sliders (none for wealth). The values need to be saved somewhere, so "magic" can get the value of "combat" and vice versa, and the easiest way is to set the values on the player object.

```javascript
  io.addSlider('magic', 100, function(value) {
    game.player.magic = value
    const wealth = 200 - game.player.magic - game.player.combat
    $('#magic-text').html('Magic: ' + value)
    $('#wealth-text').html('Wealth: ' + wealth)
  })
  io.addSlider('combat', 100, function(value) {
    game.player.combat = value
    const wealth = 200 - game.player.magic - game.player.combat
    $('#combat-text').html('Combat: ' + value)
    $('#wealth-text').html('Wealth: ' + wealth)
  })
```


# Delayed Dialogue

By default, the dialogue will display immediately. You might want to delay it until you have set the scene. This is handled a little differently.

The first difference is that `settings.startingDialogEnabled` must be false (or not set), as we do not want the dialogue at the start. However, we do need to set it true later, specifically in `settings.startingDialogOnClick`, to prevent the set-up functions running a second time (it has to be in `settings.startingDialogOnClick`, and if you have several dialogues, it needs to be done every time, as the code the calls `settings.startingDialogOnClick` sets it to `false` just before hand, and you need to over-ride that).

You will need to call `settings.setUpDialog()` when you want the dialogue to appear. This example uses the `trigger` function so the dialogue is shown after the `wait` has ended.

```javascript
settings.setup = function() {
  msg("So here is the situation...")
  wait()
  trigger(function() {
    settings.setUpDialog()
    return true
  })
}
```

