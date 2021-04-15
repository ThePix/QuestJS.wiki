More on Commands

There are a lot of options available to you when you create a command - so many that it may be over-whelming at first. This page presents some of the more obscure points.

# Regular Expressions

### Alternative regular expressions

Generally you will have one regular expression (regex) per command. That is easy and straightforward. If there are variations, just build them into your regex.

Sometimes that does not work. One way around that is multiple commands, each with their own regex, but we can actually have more than one regex per command. You need to use a different attribute - "regexes", rather than "regex", and give it an array. Here is an example (which would have been easy to do with a single regex):

```
commands.unshift(new Cmd('Slice', {
  regexes:[
    /^use (.+) to slice (.+)$/,
    /^use (.+) slice (.+)$/,
  ],
...
```

Your alternatives can be very different. Instead of a regex, use a dictionary with "regex" and "mod" attributes. Now we can tell Quest we want to reverse the order of the nouns.

```
commands.unshift(new Cmd('SliceCarrot', {
  rules:[cmdRules.isHeld],
  regexes:[
    /^use (.+) to slice (.+)$/, 
    /^use (.+) slice (.+)$/, 
    {regex:/slice (.+) with (.+)/, mod:{reverse:true}}
  ],
...
```

You can also put a "func" attribute inside the "mod" dictionary. The list of matched words will be passed to that function, which can then do what it wants to the list, to return a new list.


### A Note About Non-greedy

The `+` is "greedy" - that means it will gobble up as many characters as it can. Occasionally you are better using `+?` which is "non-greedy", it will try to use as few characters as possible. Suppose the command is USE CROWBAR TO SMASH WINDOW, and our regular expression is:

```javascript
^(use|using) (.+) (to |)(smash|break|destroy) (.+)$
```

As the TO is optional, the first greedy `.+` will grab "CROWBAR TO". The regular expression matches, so javaScript is happy. But there is no CROWBAR TO object, so Quest reported just that. Instead we need:

```javascript
^(use|using) (.+?) (to |)(smash|break|destroy) (.+)$
```

Now the `.+?` is non-greedy, so only grabs "APPLE". This still gives a regular expression match, but now quest has CROWBAR to match to an object. If your wildcard is before an optional word, always use the non-greedy form.

So when do I need the greedy form? To be honest, I am not sure you ever do!
