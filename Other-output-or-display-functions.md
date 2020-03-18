### function printOrRun(char, item, attname, isMultiple)

In general, prints or runs the given attribute, attname, of item. More specifically:

If item[attname] is:

* a string, then it is printed (using `msg`) and `true` returned; if "isMultiple" is true, the object name is prefixed to the message.
* a function, then it is called, with parameters `isMultiple, char`, and the result of the function returned.
* an array, then each element of the array will be printed or called; returns `true` if every element returns `true`, or `false` otherwise.

Otherwise if attname is:

* an array, then each element of the array will be printed or called; returns `true` if every element returns `true`, or `false` otherwise.
* a function, then it is called, with parameters `item, isMultiple, char`, and the result of the function returned.
* a string (that is not an attribute of item), then it is printed as is, and true returned.

This is used by a lot of commands. For example, the EXAMINE command, an author can set the "examine" attribute to be a string, function or array, and this will sort out what to do with it. The return value therefore reflects what a command needs when deciding if it is successful.


### function wait(delay)

Causes the output to be delayed.

Note that the text that is to be printed will still be determined immediately; this will not be a problem unless you are trying to react to something the player does between now and then. That said, the normal inputs are disabled while waiting.

Use wait with no parameters (`wait()`) to have the output paused until the player clicks the word "Continue". Use with a number to have it pause that many seconds.


### function clearScreen()

Clears the screen


### function showMenu(title, options, fn)

Use like this:

```
showMenu('What is your favourite color?', ['Blue', 'Red', 'Yellow', 'Pink'], function(result) {
   msg("You picked " + result + ".");
});
```

### function showDropDown(title, options, fn)

Functionally identical to showMenu, but instead of a list of hyperlinks, you get a dropdown list.


### function cmdLink(command, str)

Returns an HTML string, a hyperlink that has the `str` as text and will run the command when clicked.