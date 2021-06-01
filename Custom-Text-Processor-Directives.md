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

Custom directives offer a way to keep location and item descriptions as strings, but still dynamic. The "examine" attribute could then be as simple as:

```
  examine:"The hourglass has two connected glass bulbs.{hourglass}"
```

All the complicated stuff, in this case how much time has passed in effect, is done in the text processor directive.

```
tp.addDirective("hourglass", function(arr, params) {
  return "The upper bulb is about " + Math.round(this.state) + "% full."
}
```

Whether this is actually easier is debatable...

### The parameters

In addition to any parameters you send, params will also contain:

* tpOriginalString: The original string
* tpFirstTime: Will be true the first time this string has been done.
