This is one approach to giving users hints. We give the user a page with all the clues on it, but encoded; the user can decode the one she wants to see.

This style of hinting is credited to Scott Adams, and you can see it in use [here](https://colorcomputerarchive.com/repo/Documents/Books/Book%20of%20Hints%20for%20Adventure%20(Scott%20Adams).pdf).


### HINT command

The command is very easy. There is already a HINT command (it just says none are available by default), so we need to find it and give it our custom "script" attribute.

```javascript
findCmd('MetaHint').script = function() {
  io.showHintSheet(hintData)
  return world.SUCCESS_NO_TURNSCRIPTS
},
```

We just need a `io.showHintSheet` function and the data.

### The function

The function assembles an HTML string, and passes it to the built-in function `io.showInTab`. Along the way it breaks the clues into words to assemble a dictionary, then uses the dictionary to encode the clue in `io.encodeWords`.

```javascript
io.showHintSheet = function(data) { 
  let html = '<div id="main"><div id="inner"><div id="output"><h2 class="default-h default-h2">Hint Sheet</h2>'
  html += "<p class=\"default-p\">To use this hint sheet, start to read through the list of questions to see if there is one dealing with the place where you're stuck in the game. To decode a hint, substitute the numbers in the hint for the numbered words in the 'dictionary' at the bottom of the hint sheet.</p>"

  const words = []
  for (const el of data) words.push(...el.a.split(' '))
  const uniqueWords = [...new Set(words)].sort()
    
  for (const el of data) {
    html += "<p class=\"default-p\"><i>" + el.q + '</i>&nbsp;&nbsp;&nbsp; ' + io.encodeWords(el.a, uniqueWords) + "</p>"
  }

  html += "<hr/><table><tr>"

  for (let i = 0; i < uniqueWords.length; i++) {
    html += "<td>" + i + " - " + uniqueWords[i] + "</td>"

    if (i % 6 === 5) html += "</tr><tr>"
  }

  html += '</tr><table></div></div></div>'
  io.showInTab(html, 'Hint Sheet')
}

io.encodeWords = function(s, words) {
  const numbers = []
  for (const word of s.split(' ')) numbers.push(words.indexOf(word))
  return numbers.map(el => '' + el).join(' ')
}
```

### The Data

Now we need some data. This is an array of questions and answers, each entry being a dictionary, with entries "q" and "a". The answers should all be brief - what the player would type - and lower case.

Here is an example. I think this works best if you have at least a dozen of them.

```javascript
hintData = [
  {q:'Stuck in the library?', a:'kill goblin'},
  {q:'Stuck at the dorm courtyard?', a:'pull the torch'},
  {q:'Bothered by the witch?', a:'wear the pearl necklace'},
  {q:'Unable to open the trapdoor?', a:'burn the rag then get the spider'},
]
```