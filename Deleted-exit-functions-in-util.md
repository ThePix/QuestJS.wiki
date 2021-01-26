I realised a better way to do these is from the exit itself, so have deleted all these. However, I appreciate that could mess up some existing code, so will keep the code here. You can add it to your code.js file, and it will work as before.

```
util.niceDirection = function(dir) {
  const dirObj = lang.exit_list.find(function(el) { return el.name === dir })
  return dirObj.niceDir ? dirObj.niceDir : dirObj.name
}

util.reverseDirection = function(dir) {
  const dirObj = lang.exit_list.find(function(el) { return el.name === dir })
  return dirObj.opp
}
    
util.reverseDirectionObj = function(dir) {
  return lang.exit_list.find(function(el) { return el.name === util.reverseDirection(dir) })
}

util.exitList = function(char = game.player) {
  const list = []
  const room = w[char.loc]
  for (let exit of lang.exit_list) {
    if (room.hasExit(exit.name)) {
      list.push(exit.name);
    }
  }
  return list;
}
```