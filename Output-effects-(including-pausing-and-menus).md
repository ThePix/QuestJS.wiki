These are related as the text flow stops and waits for the player to click something before continuing.

### Adding a blank line

There are different ways to do this, but the simplest is to use the `blankLine` function.

```javascript
blankLine()
```

### Adding a horizontal rule

The simplest way to add a horizontal line is to use the `hr` function.

```javascript
hr()
```

### Clearing the screen

The function `clearScreen` clears the screen.

```javascript
clearScreen()
```

### Pausing output

If you have a lot of text to display, or you just want to add a dramatic pause, you can use the `wait` function.

```javascript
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

The `wait` function can be given a number, in which case it will wait for that many second before continuing, rather than require the player to click a button.

### The `trigger` function

If you want something to happen after a pause, use the trigger function. This should be given a function parameter; the function will fire when the output gets to this point. In the example low, the function will be triggered by the player clicking for the `wait`1 function.

```
  msg("'So these are all the facts I have. it is not much to go on, I know, but I hope one of you will be able to help me.'")
  wait()
  blankLine()
  trigger(function() {
    settings.setUpDialog()
    return true
  })
```


# Player Input

### Pre-amble

_Menus and other input functions work rather differently to `wait`. This is necessary because they have to react to what the input is and that is likely to impact on subsequent output text. With `wait` we know in advance what is going to be displayed, all we are doing is delaying it. If a game asks the player her name, it is likely to use that in the next text, so we need a different system, and unfortunately it is not as straightforward._

### Menus

Quest 6 offers three menus (a fourth is discussed [here](https://github.com/ThePix/QuestJS/wiki/NPCs:-Conversations:-Dynamic-conversations#-or-something-else)). Use `showMenu` to display a list of hyperlinks, one per menu option; the player can click on a hyperlink to select it. Or use `showMenuWithNumbers` for hyperlinks but also allow the player to type a response. Alternatively, the `showDropDown` function displays the options in a dropdown list. This may work better for long lists, but perhaps does not look as good.

We will continue to look at `showMenu`, but everything applies also to `showMenuWithNumbers` and `showDropDown`; they are fully interchangeable.

The function takes three parameters, the title as a string, the options as an array and the function to run when a selection is made.

```javascript
showMenu('What is your favourite color?', ['Blue', 'Red', 'Yellow', 'Pink'], function(result) {
   msg("You picked " + result + ".");
});
```

The function has a parameter, result. This is the string the player selected.

In the example, each option in the array is a string, but objects can also be included. In this example, three objects and a string are available to be chosen. The function checks the type of `result` to decide how to handle it.

```javascript
    showMenu("What object?", [w.book, w.coin, w.Kyle, 'None of them'], function(result) {
      if (typeof result === 'string') {
        msg("You picked " + result + ".");
      }
      else {
        msg("You picked " + result.byname({article:DEFINITE}) + ".");
      }
    })
```

Here is a more advanced use, which separates out the options into an attribute of the object. Note that the function called cannot use `this` so has to access the "useOptions" attribute with `w.phone.useOptions`. Also, as Quest 6 only saves certain types of attributes, the useOptions attribute will not be saved, and as we want the list of options to vary through the course of the game, these needs to be saved in a separate string array. It is vital that the names in that array match the ones in "useOptions".

```javascript
createItem("phone", TAKEABLE(), {
  examine:'The phone is the elite version, with a polished silver finish.',
  useOptions:[
    {name:'Phone Mike', func:function() {
      msg("You try to phone Mike, but there is no reply.")
    }},
    {name:'Search for "delores mining"', func:function() {
      msg('You Google "delores mining" on your phone, and find an interesting article.')
    }},
    {name:'Nothing', func:function() {
    }},
  ],
  activeOptions:['Phone Mike', 'Nothing'],
  use:function() {
    showDropDown("Use your phone to..?", this.activeOptions, function(result) {
      const option = w.phone.useOptions.find(el => el.name === result)
      option.func()
    })
  },
  loc:"me",
})
```

Note that the player cannot ignore a menu. Quest 5 allowed the player to just do something else, and the menu would disappear. In Quest 6, if a menu is displayed, one option must be selected. You may want to give the player the option to do nothing therefore, as in the example above.

Note also that menus may not work properly in the "intro" or "setup" functions, and are best avoided at the start of your game. If you want to do some sort of character creation you are better served by a dialogue box.

### Yes or No?

There are two functions, `showYesNoMenu` and `showYesNoDropDown` that are really just short-cuts to the above functions using built in arrays.

```javascript
showYesNoMenu("Are you sure?", function(result) {
  msg("You said " + result + ".")
})
```

### Text input

You may also want to ask an open ended question. Quest 6 has the `askQuestion` function. This simply prints the question, then passes a function to the parser. When the player next types something, the text goes to the function, and the parser ignores it.

This means that text input only works if the game is set up for text input.

```javascript
askQuestion("What colour?", function(result) {
  msg("You picked " + result + ".");
})
```

