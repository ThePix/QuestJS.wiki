The best way to use CSS with Quest 6 is to start with the "game/styles.css" file, and modify that to your liking. Make a few changes, then view it in your game (click reload/refresh to see changes). If you open the "developer tools" window with F12 and go to the "Elements" tab, you can get a better idea of what is happening if it does not look as you expected.

### Cascading Style Sheets (CSS)

A Quest 6 game is essentially just a web page, and like all web pages you can use Cascading Style Sheets (CSS) to add styling. CSS is a vast topic - think of all the fancy web pages you have ever seen, most of that was done with CSS. There are plenty of resources on the internet about CSS, this page is only going to give an overview, and then look specifically at how Quest 6 relates to CSS.

CSS tells the browser how to display an element of a web page. That information can put in various places, but for our game it will all be one file, called "styles.css" in your game folder.

CSS information consists of a selector, followed by a set of name-value pairs inside curly braces, each terminated by a semi-colon. Here is an example:

```
body {
  color: blue;
  font: serif 14pt;
}
```

In this example, the styling will be applied to the "body" element; this is the selector. The first name-value says the text colour will be blue. The second sets two values for the font; the family will be serif and the size 14 point.

Styles _cascade_ so all the elements that are inside the "body" element will also get these setting, unless there is an explicit setting otherwise.

### Selectors

CSS selectors can be quite complicated, so this is just a quick overview of the important points.

In the example above, "body" is the selector; this will be applied to every "body" element on the page (in fact there will only ever be one, but other elements can appear multiple times). A selector with a `.` at the start will be applied to elements of that _class_, whilst a `#` at the start will select the element with that _id_ (of which there should be only the one).

Here is another example. The first of these will be applied to the one element with an _id_ equal to "main" (which is the main page, rather than the side panel). The second will apply to any element with _class_ equal to "default-p" (which is every paragraph of standard output text). The third actually has two selectors, separated by a comma. It will get applied to any element with the tags "h2" and "h4" (the heading for the title, and the headings for the room names).

```
#main {
  background-color: #d0d0d0;
}
.default-p {
  text-align: justify;
  text-justify: inter-word;
}
h2, h4 {
  font-family: 'Orbitron', serif;
}
```

One final selector type to be aware of is `>` which indicates an element containing another. Here is an example of that in use. It is best read from right to left. It will select the element with the _id_ "textbox" that is inside an element with the tag "div" that is itself inside an element with the tag "div" that is inside an element with the _class_ set to "dark-body".

```
.dark-body > div > div > #textbox {
  background-color: #111;
  color: white;
}
```

This is important when supporting dark mode, which we will get onto next.

### Supporting Dark Mode

We have already seen an example of the body selector in use, but we will look again to discuss dark mode. Users with some visual impairment may find it easier to see light text on a dark background, and Quest 6 offers the DARK command to handle that. However we do need to setup the CSS accordingly.

The way dark mode works is that an additional set of CSS instructions gets added, called ".dark-body", so the full CSS for body might look like this:

```
body {
  color: black;
  font-family: sans-serif;
}
.dark-body {
  background-color: black;
  color: white;
}
```

In normal mode the text is black, when the ".dark-body" is added, that overrides the default, and the text is white.

That is pretty straightforward, but you may also need to change any number of other elements. The trick is to use selectors to refer back to ".dark-body". Here is the example from before, with more context.

```
#textbox {
  border:none;
  outline: none;
  width:95%;
}
.dark-body > div > div > #textbox {
  background-color: black;
  color: white;
}
```

The "#textbox" element is the widget the player types into, and widgets need to have the style set individually (that is, it does not cascade from elements that contain it).

When dark mode is applied to the body element, the second bit comes into play. Suddenly there is an element that matches the selector, so now the "#textbox" element gets the colours from the second part, white text on black.

There are potentially quite a few elements that you need to do this for to properly support dark mode (less so if you do not use a side panel). That said, they are all there in the default file, so hopefully this will get you going. Of course, if your game defaults to light on dark, you do not need to worry about dark mode.


### Quest 6 Elements

For reference:
```
body: Everything on the page is inside the body element
#main: The main page, i.e., everything but the side panel
h2: Heading, the game title
h3: Heading, the game sub-title
h4: Heading, the location name
.input-text: Text the player has typed will be echoed back to the screen with this
#textbox: The widget the player types into

.default-p: Standard output from the game
.meta: Output that is about the game, rather than of the game (used by HELP and ABOUT).
.parser: Messages from the parser saying it does not understand
.error: Errors in the code will be reported with this
.debug: A message for debugging only

.side-panes: The side panel
.side-panes-left, .side-panes-right, .side-panes-none: One of these will be added to the above to control where the side panel goes
.pane-div: Each panel in the side panel
.pane-div-finished: A single panel in the side panel that appears when the game ends
.side-pane-heading: The titles for the panes
#compass-table: The compass (which uses a table to lay out the buttons)
td.compass-button: The compass button
span.compass-button: The text on the compass button
#status-pane: The status pane
.item: The item entry
.sub-item: An item in a container
.item-action: The verb the player can click on.

.cmdlink: Links in the text that run parser command
.menu-title, .menu-option: For menu text in showMenu()
.continue: Text telling the player to click to continue
#dialog: The character creation dialog
```


### A Note About Colours

CSS can understand over a hundred different colour names, you can see the full list [here](https://en.wikipedia.org/wiki/Web_colors#Extended_colors).

In addition you can define a colour as a string starting with a #, either 3 or 6 hexadecimal digits, or as an RGB value. Here is red is the four different systems:

```
red
#f00
#ff0000
rgb(255,0,0)
```

And white:

```
white
#fff
#ffffff
rgb(255,255,255)
```



### A Note About Fonts

As with Quest 5, you can use Google fonts. You can add as many as you like. Go [here](https://fonts.google.com/) to select the fonts. Select the ones you want by clicking the plus sign at the top right of the font. The web site will remember each selection. When you have all that you want, click the bar at the bottom, to see the list.

About half way down the box you should see "@IMPORT", click on that and something like this should appear:

```
<style>
@import url('https://fonts.googleapis.com/css?family=Charm|Lato');
</style>
```

You just need that middle line (which should include all the fonts you picked). Copy that one line to the top of the "style.css" file.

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
  font-family: 'Lato', sans-serif;;
}
```

The important elements are probably `#main` for the main text and `.sidepanes` for the sine panes, if used.

Ensure you select fonts that are easy to read, and, for the side panes, reasonably compact.

