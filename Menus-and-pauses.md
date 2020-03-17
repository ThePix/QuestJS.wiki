These are related as the text flow stops and waits for the player to click something before continuing.

Note that they are currently incompatible. If you use wait in a script, you cannot use a menu in the same script (but you can use `wait` in one script and a menu in another).

# Pausing output

If you have a lot of text to display, or you just want to add a dramatic pause, you can use the `wait` function. This needs to be sent a function; that function will run when the player clicks a link (i.e., the function needs to print all the text that appears). 

Here is an example in the `settings.setup` function which runs at the start of a game. The first line runs as normal, but the second line, inside the inner function, will be seen when the player clicks. The third line appears after a second click.

```
settings.setup = function() {
  msg("{i:The \"Star Pixie\" left Earth orbit in 2843, on a centuries-long mission to boldly go, etc.}");
  wait(function() {
    msg("&nbsp;");
    msg("'Good morning,' says a female voice. ...");
    wait(function() {
      msg("&nbsp;");
      msg("'Okay...'");
      world.enterRoom();
    });
  });
  return true;
};
```

Note that like Quest 5, subsequent `wait` calls need to be nested.

Note also that the last one has `world.enterRoom()`. This code normally happens automatically, and displays the room title and description at the start of the game. However, if you have `wait` in your `intro`, you need to suppress it happening at first (which is done by havbing the function return `true`), and tell Quest where you want it to happen.

For the `beforeEnter` and `beforeFirstEnter` scripts, if you add a `wait` to either one, you should also include a call to world.enterRoomAfterScripts, as here:
```
  beforeFirstEnter:function() {
    msg("There is an odd smell.");
    wait (function() {
      world.enterRoomAfterScripts();
    } );
  }
```
Again, this will ensure that the room name and description are displayed afterwards. However, note that any script on the exit will run immediately, without waiting.

For `afterEnter` and `afterFirstEnter`, this should not be an issue. Having `wait` in an Exit's script or in `onExit` is probably a bad idea, as things will get out of sequence, but hopefully there will not be much call to do that!


### Customising

You can customise the link by adding your `clickToContinueLink` function to `io` in code.js. Here is an example:

```
io.clickToContinueLink = function() {
  msg('<a class="continue" onclick="io.waitContinue()">Click...</a>');
  io.continuePrintId = io.nextid - 1;
}
```

To change its style, change ".continue" in style.css.


### Using pageDisplay

An approach you may find easier is using `pageDisplay`, which takes an array of strings, each string being a page of text (you can use `|` to divide the text into paragraphs).

```
settings.setup = function() {
  displayPages([
    "{i:The \"Star Pixie\" left Earth orbit in 2843, on a centuries-long mission to boldly go, etc.}",
    "'Good morning,' says a female voice. ...",
    "'Okay...'",
    '',
  ], {clearScreen:true, startUp:true})*/
  return true;
}
```

# Menus

Quest 6 offers two menus. Use `showMenu` to display a list of hyperlinks, one per menu option. The player can click on a hyperlink to select it. The `showDropDown` displays the options in a dropdown list. This may work better for long lists, and does allow the player to use the keyboard to make a selection, but perhaps does not look as good.

We will continue to look at `showMenu`, but everything applies also to `showDropDown`; they are fully interchangeable.

The function takes three parameters, the title as a string, the options as an array and the function to run when a selection is made.

```
showMenu('What is your favourite color?', ['Blue', 'Red', 'Yellow', 'Pink'], function(result) {
   msg("You picked " + result + ".");
});
```

In the example, each option in the array is a string, but objects can also be included (in fact it can be any JavaScript object or dictionary that has an "alias" attribute).

Note that the function has a parameter, result. This is the string or object the player selected.

Note that, unlike `wait`, menus cannot be used sequentially. You can probably nest them?

Note that the player cannot ignore a menu. Quest 5 allowed the player to just do something else, and the menu would disappear. In Quest 6, if a menu is displayed, one option must be selected. You may want to give the player the option to do nothing therefore.

Note that menus may not work properly in the "intro" or "setup" functions, and are best avoided at the start of your game. If you want to do some sort of character creation you are better served by a dialogue box.