There are a lot of functions in the parser that are probably left there unless you know what you are doing, in which case, go read _parser.js. However, a few may be usefully called from elsewhere.

### parser.parse(string)

This is the main function. Hand it a string containing a command, and it will try to parse it and execute the command. This is used by both text input and commands from clicking the side pane.

### parser.overrideWith(function)

You can use this to temporarily subvert the parser. The command string sent to `parser.parse` will get passed to the given function, and no other action will be taken. This is used when asking the player a question, as you want to capture the response to handle it, rather than have the parser deal with it.

Once it has been used the function is automatically discarded and normal service resumes. You can force that to happen by calling `parser.overrideWith()` (i.e., with no parameters). This may be useful if the player does a mouse click instead of text input, and you need to clear it ready for the next command.

### parser.quickCmd(cmd, item)

Runs the given command with the given item. This bypasses some of the standard tests. It was originally used to handle clicks in the side pane, though that is not the case now.

### parser.currentCommand

A dictionary with the data for the current command, including `objects`, `matches`, `cmd` and `cmdString`.

### parser.pronouns

What object does "it" "her" etc. currently point to?
