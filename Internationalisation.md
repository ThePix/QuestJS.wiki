In theory, Quest 6 can be readily converted to another language. That said, I do not speak any other languages anything like fluently enough to test this.


# Selecting a language

Once other languages are available, selecting one is done via a line in settings.js.

```
const LANG_FILENAME = "lang-en.js";
```

# The language file

The language file must be in the "lang" folder. I suggest it is named "lang-" followed by an identifier for the language, followed by ".js".

# Contents of the language file

The language must define a dictionary, "lang", that defines all the setting for the language (it should also define a module export for the editor, which you can copy from lang-en.js without changing at all).

The "lang" dictionary need a lot of data, we will take a quick look. There are broadly four things in there.

### Regular Expressions

Every command has a regular expression, associated with the name of the command.

### Messages

There are numerous messages, most are functions that accept some parameters and return a string (and often use functions defined in this file); a few are simple strings.

### Data

The next section is data used by the functions and parts of messages.

### Language functions

Then there is a set of functions that perform language specific duties. 

`addDefiniteArticle` and `addIndefiniteArticle` both return the item's name, with either "the" or "a" added as appropriate.

The `toWords` function returns a number as a string, so _5_ becomes "five". The `toOrdinal` function does likewise, but would convert _5_ to "fifth". If you are happy with using numerals, a quick solution is this:

```
  toWords:function(number) {
    return number.toString();
  },
  toOrdinal:function(number) {
    return number.toString() + "th";
  },
```

The `convertNumbers` function goes the other way, convert a word for a number in input text into digits. If you set CONVERT_NUMBERS_IN_PARSER to `false` in settings.js, it is not used.

The big function is `conjugate`, which returns a verb is the form modified for the given item (so "go" becomes "goes" for a ball). The best way to do that is very much language dependent. In English we have only one regular verb form, which makes it much easier, but numerous irregular ones, handled via an arrange called "conjugations".

Then there are a number of convenience functions that use `conjugate` to form a pair from a noun or pronoun with the verb, optionally capitalised.


# Notes

I am concerned changes in word order between languages could mess things up badly, as the objects list assumes a specific order. Presumably that would depend on the language and command. The solution would be to add additional commands with the new order.

Because I am building this from the ground up, the values have been designed from the start to accept the player or an NPC as a second parameter, making it much easier to tell NPCs what to do. This will make translation more complicated, however.

I have no intention of making error and debugging messages translatable (Quest 5 is the same). I think it more useful to have very specific error messages, rather than a limited number that are translated. Unless there is a bug in your game, the player should not see either when playing a published game, so this should be fine.

