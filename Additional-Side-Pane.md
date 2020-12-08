Adding an extra pane to those down the side of your game is very easy. However, creating content for it does require some [HTML](https://github.com/ThePix/QuestJS/wiki/HTML) and [CSS](https://github.com/ThePix/QuestJS/wiki/CSS).

You can use this pane for anything you want; in this instance we will use it to add buttons that will execute commands.

Here is a very simple example to get us going.

```
settings.setup = function() {
  createPaneBox(2, "Extra options", '<input type="button" value="Click me" onclick="alert(\'Here!\')" />')
}
```

It uses the `createPaneBox` function to create the pane. It will become the second pane, i.e., below the compass, and it will have a title "Extra options". The rest is the HTML that will get inserted into the pane. In this case just a button that when clicked will bring up an alert box.

If you put that in your game, you will find the button right up to the left; it would look better centred. We will put it in a DIV.

In this second example, the HTML string is being assembled bit by bit (otherwise the line would be _very_ long!). We have everything in a DIV with style set to centre its contents. Then there are two buttons. The `<br/>` is a line break, so the buttons are one on top of the other.

```
settings.setup = function() {
  game.player.hitpoints = 20;
  game.player.status = "You are feeling fine";
  io.updateStatus()
  let html = '<div style="text-align: center">'
  html += '<input type="button" value="Click me" onclick="alert(\'Here!\')" />'
  html += '<br/>'
  html += '<input type="button" value="No, click me" onclick="alert(\'Here too!\')" />'
  html += '</div>'
  createPaneBox(2, "Extra options", html)
}
```

### Executing commands

Of course, what we really want is for the buttons to actually _do_ something. This is done through their "onclick" attribute, into which you can put any JavaScript code. The simplest approach for us is to use the `parser.parse` function. Just pass the text the player would otherwise type.

```
settings.setup = function() {
  let html = '<div style="text-align: center">'
  html += '<input type="button" value="Give parcel to Jim" onclick="parser.parse(\'give parcel to jim\')" />'
  html += '<br/>'
  html += '<input type="button" value="Hint" onclick="parser.parse(\'hint\')" />'
  html += '</div>'
  createPaneBox(2, "Extra options", html)
}
```

Note the back slashes before the quotes in the function call. The function calls are a string ('give parcel to jim') within a string ("parser.parse('give parcel to jim')"). So far so good. However, that string is itself within a string, and that needs a set of quote marks too. I have been using single quotes to denote strings, so the single quotes in the function call need to be "escaped" by prefixing with a back-slash to indicate they are contained within the string, not marking the start or end.

### Recording the command for posterity

When the player clicks the side pane components, they usually display the command executed in the output. It would be nice if this did that too. Instead of using `parser.parse`, modify the above to use the custom function `runCmd`. Here is the function (it can go in code.js)

```
function runCmd(cmd) {
  io.msgInputText(cmd)
  parser.parse(cmd)
}
```

### Dynamic Buttons

It might be cool if the buttons change to reflect the current situation. That first button only really makes sense if the player is carrying the parcel and Jim is here.

Quest 6 has a function `settings.updateCustomUI` that is called (if it exists) after each turn just right for this purpose. We need the function to re-create the HTML each turn with the buttons we want. First, let us change the original code. As well as now using `runCmd` this gives the DIV an id that we can use later.

```
settings.setup = function() {
  let html = '<div style="text-align: center" id="cmdPane">'
  html += '<input type="button" value="Give parcel to Jim" onclick="runCmd(\'give parcel to jim\')" />'
  html += '<br/>'
  html += '<input type="button" value="Hint" onclick="runCmd(\'hint\')" />'
  html += '</div>'
  createPaneBox(2, "Extra options", html)
}
```

Now `settings.updateCustomUI`. Note that you can only have one of these functions in your game, but it can do other things besides this. As before we are going to build up the HTML - but not the DIV, as this will be inserted inside that. Note that the first bit only gets added if certain conditions are met.

```
settings.updateCustomUI = function() {
  let html = ''
  if (w.parcel.isAtLoc(game.player.name) && w.Jim.isHere()) {
    html += '<input type="button" value="Give parcel to Jim" onclick="runCmd(\'give parcel to jim\')" />'
    html += '<br/>'
  }
  html += '<input type="button" value="Hint" onclick="runCmd(\'hint\')" />'
  $('#cmdPane').html(html)
}
```

### Sliders

Let's do something entirely different... How about a mood controller? We can let the player adjust her mood throughout the game. How she speaks to other characters and and how they respond to her can be modified depending on the mood settings. In this case I am going to set up two sliders, one determining how sympathetic or aggressive the player is, the other how cool or eager.

Again this goes into `settings.setup`; I am leaving the previous example to show how you can have as much as you want there. The empty line marks the break between the two.

```
settings.setup = function() {
  let html = '<div style="text-align: center" id="cmdPane">'
  html += '<input type="button" value="Give parcel to Jim" onclick="runCmd(\'give parcel to jim\')" />'
  html += '<br/>'
  html += '<input type="button" value="Hint" onclick="runCmd(\'hint\')" />'
  html += '</div>'
  createPaneBox(2, "Extra options", html)

  html = '<div style="padding:10px;text-align:center;" id="controlPane" class="pane-div">'
  html += '<span style="font-size:8pt">Sympathetic - Aggressive</span><br/>'
  html += '<div id="aggressiveSlider"/><br/>'
  html += '<span style="font-size:8pt">Cool - Eager</span><br/>'
  html += '<div id="eagerSlider"/>'
  html += '</div>'
  console.log(html)
  createPaneBox(3, "Mood control", html)
  $('#aggressiveSlider').slider()
  $('#eagerSlider').slider()
}
```

Sliders are a JQuery addition, so work a little differently to standard HTML controls, specifically, they are set up as DIV elements, and once in place the `slider` function is called to add all the functionality in.

Here are a couple of functionsd that can be used to get the value (which will range from 0 to 100)

```
const getAggression = function() { return $('#aggressiveSlider').slider("option", "value") }
const getEager = function() { return $('#eagerSlider').slider("option", "value") }
```

This could also be used to allow the player to choose how defensively he fights in an RPG-style game.


### And more...

There are a lot of options you can explore here. You might want to arrange buttons in a table, you might want to style them with CSS. You could use other controls, perhaps a checkbox to control dark mode or options.