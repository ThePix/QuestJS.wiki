### Cascading Style Sheets (CSS)

A Quest 6 game is essentially just a web page, and like all web pages you can use Cascading Style Sheets (CSS) to add styling. CSS is a vast topic - think of all the fancy web pages you have ever seen, most of that was done with CSS. There are plenty of resources on the internet about CSS, this page is only going to give an overview, and then look specifically at how Quest 6 relates to CSS.

CSS tells the browser how to display an element of a web page. That information can put in various places, but for our game it will all be one file, called "styles.css" in your game folder.

CSS information consists of a select, followed by a set of name-value pairs inside curly braces, each terminated by a semi-colon. Here is an example:

```
body {
  color: blue;
  font: serif 14pt;
}
```

In this example, "body" is the selector; this will be applied to every "body" element (in fact there will only ever be one, but other elements can appear multiple times). The first name value says the text colour will be blue. The second sets two values for the font; the family will be serif and the size 14 point.

Styles _cascade_ so all the elements that are inside the "body" element will also get these setting, unless there is an explicit setting otherwise.

"body" is the name of an element


### Quest 6

The best way to use CSS with Quest 6 is to start with the "game/styles.css" file, and modify that to your liking. Make a few changes, then view it in your game (click reload/refresh to see changes). If you open the "developer tools" window with F12 and go to the "Elements" tab, you can get a better idea of what is happening if it does not look as you expected.


### The "body" selector

We have already seen an example of the body selector in use, but we will look again to discuss dark mode. Users with some visual impairment may find it easier to see light text on a dark background, and Quest 6 offers the DARK command to handle that. However we do need to setup the CSS accordingly.

The way dark mode works is that an additional set of CSS instructions gets added, called ".dark-body", so the full CSS for body might look like this:

```
body {
  color: black;
  font-family: sans-serif;
}
.dark-body {
  background-color: #111;
  color: #eee;
}
```








### The side panes

You can control the position of the side panes in "settings.js" with the `PANES` value.

You can then set up `.paneDiv` in style.css, setting the style for each pane, giving it a fancy border.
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









### A Note About Fonts

As with Quest 5, you can use Google fonts. You can add as many as you like. Go [here](https://fonts.google.com/) to select the fonts. Select the ones you want by clicking the plus sign at the top right of the font. The web site will remember each selection. When you have all that you want, click the bar at the bottom, to see the list.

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

