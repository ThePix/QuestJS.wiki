Using parameters is more complicated, but very powerful. If you can get you head around it, there are all sorts of tricks you can use, in particular to make responses that are neutral with respect to the objects involved.

You can send a set of parameters to the `msg` function, as a dictionary. The text processor directive can then access these to modify your text.

_For the basics of using the text processor, see [here](The-Text-Processor)._

_For more on using these for neutral language, see also [here](https://github.com/ThePix/QuestJS/wiki/Using-Neutral-Language)._


### param

The simplest way to use parameters is just to access them via the `param` directive. You can either provide a string, which is used as is; or an object or object name together with an attribute name, to have the attribute inserted.

```javascript
  msg("Here is some {param:my_text}.", {my_text:"interesting text"});
  -> Here is some interesting text.
  msg("Here is a {param:my_item:alias}.", {my_item:"coin"});
  -> Here is a gold coin.
  msg("Here is a {param:my_item:alias}.", {my_item:w.coin});
  -> Here is a gold coin.

```

If the attribute is a function, it will be run, and the value returned will be inserted. Any additional values will be passed (as strings) to the function. Any that match a parameter will first be converted to its value.

This rather contrived example is taken from the unit tests:

```javascript
  w.book.func1 = function() { return "test1" }
  w.book.func2 = function(a, b) { return "test2(" + a + ", " + b + ")" }
  w.book.func3 = function(a) { return "It is " + w[a].alias + " reading the book." }
  msg("Simple text: p2={param:item:func1}", {item:"book"})
  msg("Simple text: p2={param:item:func2:one:two}", {item:"book"})
  msg("Simple text: p2={param:item:func3:char}", {item:"book", char:"Kyle"})

->
Simple text: p2=test1
Simple text: p2=test2(one, two)
Simple text: p2=It is Kyle reading the book.
```

Use `number` or `ordinal` to convert a number to words.



### Other directives

Some of the directives already discussed supports params; "show", "money" and the various conditional directives. If the name of the object is actually the name of a parameter, this will be used instead.

```javascript
msg("{nm:item:the:true} is {$:carrot}", {item:w.carrot})
```


### nm and nms

To print the name of an object (i.e., what it is called, its alias, rather than the "name" attribute), use the `nm` directive. Behind the scenes this uses the `getName` function in lang-en.js (so it is language neutral), and you can specify if "the" or "a" should be prepended as required. You can add `true` as a further parameter to have it capitalised, as in the third and fourth examples.

```javascript
  msg("Here is {nv:my_item:the}.", {my_item:"Kyle"});
  -> Here is Kyle.
  msg("Here is {nv:my_item:the}.", {my_item:"umbrella"});
  -> Here is the umbrella.
  msg("{nv:my_item:a:true}.", {my_item:"Kyle"});
  -> Kyle is here.
  msg("{nv:my_item:a:true}.", {my_item:"umbrella"});
  -> An umbrella is here.
```

To get the possessive form, use `nms`. This will append `'s` to the name, or replace it with "your" or "my" if appropriate.

```javascript
  msg("It is {nms:chr:the} book.", {chr:game.player})
  -> It is your book.
  msg("It is {nms:chr:the} book.", {chr:w.Kyle})
  -> It is Kyle's book.
```

### cj, nv and pv

To conjugate a verb, use cj (conjugate; which just gives the correct form of the verb), nv (noun-verb; prepends the name of the object to the verb) or pv (pronoun-verb; prepends the correct pronoun to the verb). Add a third parameter, `true`, to capitalise.

```javascript
  // Using the name
  msg("{nv:my_item:be:true} here.", {my_item:"Kyle");
  -> Kyle is here.
  msg("{nv:my_item:be:true} here.", {my_item:"shoes");
  -> Shoes are here.
  msg("{nv:my_item:be:true} here.", {my_item:game.player);
  -> You are here.

  // Using the pronoun
  msg("{pv:my_item:be:true} here.", {my_item:"Kyle");
  -> He is here.
  msg("{pv:my_item:be:true} here.", {my_item:"shoes");
  -> They are here.
  msg("{pv:my_item:be:true} here.", {my_item:game.player);
  -> You are here.
```

### ob, sb, ps, pa, rf

These will produce the pronoun for the given item. You can again add "true" as an additional parameter to capitalise.

```javascript
  msg("Kyle is {pa:my_item} bear.", {my_item:game.player);
  -> Kyle is your bear.
  msg("Kyle is {pa:my_item} bear.", {my_item:"Lara");
  -> Kyle is her bear.
```

- ob: The object; I, you, he, she, it or they
- sb: The subject; me, you, him, her, it, them
- ps: The possessive; mine, yours, his, hers, its, theirs
- pa: The possessive adjective; my, your, his, her, its, theirs
- rf: The reflexive; myself, yourself, etc.

### pa2

The "pa2" directive expects to be given two items. It will give the possessive adjective on the first object if they use different pronouns, or the possessive form of the name if they use the same pronouns. If that does not make sense, take a look at the examples, which use the same string, but different characters.

```javascript
msg("'Please stop!' exclaims {nm:chr1:the} when {nv:char:rips} {poss:chr1:chr2} book to shred.", {chr1:w.Kyle, chr2:game.player});
-> 'Please stop!' exclaims Kyle when you rip his book to shred.

msg("'Please stop!' exclaims {nm:chr1:the} when {nv:char:rips} {poss:chr1:chr2} book to shred.", {chr1:w.Kyle, chr2:w.Boris});
-> 'Please stop!' exclaims Kyle when Boris rips Kyle's book to shred.
```

In the first, it is clear "his" refers to Kyle, as the other person is you. In the second it could refer to Kyle or Boris, so we want the name to make it clear.

Are similar directives needed for other pronouns? Let me know!


# Customising

You can add your own text processor directives using the `tp.addDirective` function. This needs a name and a function. The function should take a string array as a parameter (the input text, split on colons) and the parameters you passed to `msg`, and return a string.

Here is an example:

```javascript
  tp.addDirective("fancy", function(arr, params) {
    return '<span style="font-family:Montserrat">' + arr.join(":") + "</span>"; 
  });
```

Note that the parameter `arr` is joined with colons, as this is how it was broken up. You may want to use the first one to set a value, as in this example:

```javascript
  tp.addDirective("fancy2", function(arr, params) {
    const font = arr.shift();
    return '<span style="font-family:' + font + '">' + arr.join(":") + "</span>"; 
  });
```

This example calls a function; if the function returns true, the second section is shown, otherwise the third is.

```javascript
tp.addDirective("cloakHere", function(arr, params) {
  return cloakHere() ? arr[0] : arr[1]
});
```

You can use this to do anything. It could just insert a standard piece of text, similar to a macro. This is currently the way to do the equivalent of "eval" in the Quest 5 text processor (JavaScript can handle `eval` but it is considered insecure, so I am trying to avoid it).

```javascript
  tp.addDirective("title", function(arr, params) {
    return settings.title; 
  });
```

### The parameters

In addition to any parameters you send, params will also contain:

* tpOriginalString: The original string
* tpFirstTime: Will be true the first time this string has been done.
