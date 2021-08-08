Beta-testing is getting other people to play your game with the purpose of finding bugs and other issues. It is vital that your game gets beta-tested, as there _will_ be things you miss. Other people play in different ways, so will try different things. They will use different nouns, different verbs, different routes, have different ideas about how to solve a puzzle, different ideas about what is a puzzle.

That said, before beta-testing, be sure the game is as good as possible. Sending a game for beta-testing when you know there are errors wastes your time and your testers.

When you are ready for beta-testing, set `settings.playMode` to "beta" and also set `settings.version` in settings.js - it is important to track what version of your game is being tested.

In "beta" mode, a transcript is started automatically when the game starts, and a message will be displayed saying this is a beta-version, with the version number. You can change the default message by adding a function to code.js, for example:

```
  lang.betaTestIntro = function() {
    metamsg("This beta version " + settings.version + )
    io.scriptStart()
  }
```

When you upload a new version, make sure you have changed the text to say it is the new version. Hopefully your testers will tell you which version they were looking at.

If your tester chooses to use the transcript facility, she can add a comment at any point by typing a * at the start of the line, and then typing whatever she wants. At the end of the session SCRIPT SHOW or Crtl-Enter will display the transcript in a new tab (a link will allow the player to do this if the game has finished, and the text input is no longer there). This can be copy-and-pasted to the author, who can then quickly search through for errors and comments.

Not all testers will want to use a transcript, and ultimately it is up to them, but it is great when they do because you can see everything they tried. Ideally, pretty much every command a tester tries should be implemented, even if it is only a comment to say it did not work.

Obviously when you release your game, you should set `settings.playMode` to "play".
