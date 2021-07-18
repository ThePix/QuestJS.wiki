If your game has puzzles of any sort, there is a chance the user will get stuck and might appreciate a hint. How might you create a HINT command?

There are all sorts of ways to do this. The command might note where the player is, and give an appropriate hint. You could have an attribute on the player that gets increments at each stage, and give a hint appropriate to the current stage. Both strategies are good because they only give the player a hint about the current situation, without spoilers for the future.

I am going to describe an alternative approach, which we could call "InvisiClues" - a page with all the clues on it, but hidden unless the player wants to see them.

The hints will go on another web page, which you must remember to include with your game when you package it in a ZIP file.

### HINT command

The command is very easy. There is already a HINT command (it just says none are available by default), so we need to find it and give it our custom "script" attribute.

```
findCmd('MetaHint').script = function() {
  metamsg("Hints can be found on {link:this page:hints.html}, in the form of InvisiClues, so you can avoid seeing spoilers you do want to see. The page will open in a new tab, so will not affect your playing of the game.")
  return world.SUCCESS_NO_TURNSCRIPTS
},
```

This just prints a message, with a link to the file, hints.html. You can name it whatever you like, but it must end .html.


### The file

Clearly you need a file with the same name as you just used; in this case hints.html. It must be in the same folder as the index.html file.

```
<!DOCTYPE html>
<html lang="en">



<head>
  <meta charset="utf-8">
  <title>Hints for My Game</title>
  <meta http-equiv="Content-Security-Policy" content="
    default-src 'self';
    style-src 'unsafe-inline' 'self' https://fonts.googleapis.com https://ajax.googleapis.com https://cdnjs.cloudflare.com;
    font-src 'self' https://fonts.gstatic.com https://cdnjs.cloudflare.com;
    script-src 'unsafe-inline' 'self' https://ajax.googleapis.com https://html5shiv.googlecode.com;
    img-src 'self' https://ajax.googleapis.com;">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
  <link rel="stylesheet" href="https://ajax.googleapis.com/ajax/libs/jqueryui/1.12.1/themes/smoothness/jquery-ui.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.1/css/all.min.css" integrity="sha512-+4zCK9k+qNFUR5X+cKL9EIR+ZOhtIloNl9GIKS57V1MyNsYpYcUrUeQc9vNfzsWfV28IaLL3i96P9sdNyeRssA==" crossorigin="anonymous">
  <script src="https://ajax.googleapis.com/ajax/libs/jqueryui/1.12.1/jquery-ui.min.js"></script>
  
<link rel="stylesheet" href="assets/css/default.css">
<link rel="stylesheet" href="assets/css/serif.css">
<link rel="stylesheet" href="game-yhouse/style.css">
</head>

<body>
<div id="main">
<div id="inner">
<div id="output">

<h2 class="default-h default-h2">Hints for My Game</h2>


Each section has a number of clues, getting more explicit down the list. Hopefully you can identify the section you are interested in from the title - without the title being too spoilery. Click on it to reveal the clue.
<hr/>

<!-- DATA HERE -->

</div>
</div>
</div>
</body>
</html>
```
