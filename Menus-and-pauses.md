These are related as the text flow stops and waits for the player to click something before continuing.

Note that they are currently incompatible. If you use wait in a script, you cannot use a menu in the same script (but you can use `wait` in one script and a menu in another).

# Pausing output

If you have a lot of text to display, or you just want to add a dramatic pause, you can use the `wait` function.

```
settings.setup = function() {
  msg("{i:The \"Star Pixie\" left Earth orbit in 2843, on a centuries-long mission to boldly go, etc.}");
  wait()
  msg("&nbsp;");
  msg("'Good morning,' says a female voice. ...");
  wait()
  msg("&nbsp;");
  msg("'Okay...'");
};
```

Note that unlike Quest 5, subsequent `wait` calls do need to be nested.

The `wait` function can be given a number, in which case it will wait for that many second before continuing.


# Menus

### Pre-amble

_Menus (and any input functions) work rather differently to `wait`. This is necessary because they have to react to what the input is and that is likely to impact on subsequent output text. With `wait` we know in advance what is going to be displayed, all we are doing is delaying it. If a game asks the player her name, it is likely to use that in the next text, so we need a different system, and unfortunately it is not as straightforward._

_In fact, if you are asking numerous questions at the start of the game, you are likely to be better of following the [Character Creation](Character-Creation) guide._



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