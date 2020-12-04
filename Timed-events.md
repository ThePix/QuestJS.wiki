Timed events happen at a certain time in the real world, as opposed to the game world. You should think carefully about whether they are a good idea. A useful discussion can be found [here](https://intfiction.org/t/in-which-one-of-the-systems-can-events-happen-by-themselves/47095/17).

The system in Quest 6 maintains a ticker that fires every second. Events can be registered to fire at a specific second.

There are two parts to creating a timed event. We have to do this in two stages to ensure the event state is saved when the player saves the game. Functions do not get saved, so the the first stage is to register a function that is the event, and so this must be done when the game is setting up, and so should be done in code.js. Here are a couple of trivial examples that just print a message, then scroll the page (scrolling is not usually required in Quest 6, it just happens when the player takes a turn; it is required here because the player is not taking a turn).
```
game.registerEvent("sayNow", function() {
  msg("Now!");
  setTimeout(io.scrollToEnd,1);
});

game.registerEvent("sayThen", function() {
  msg("Then!");
  setTimeout(io.scrollToEnd,1);
});
```
In each case we call the `game.registerEvent` function, passing it two parameters. First is a string, the name of the event (which can only include letters, digits and underscore and cannot start with a digit). Then there is the function that does the work.

To get an event to actually fire, we also need to register it with the ticker. This is what will get saved as part of the game. This can be done anywhere and any time, so you can start a timer in response to what the player has done, for example.

Creating a timed event uses the `game.registerTimedEvent`, which takes three parameters. The first parameter is the name of the function, as we just set up. The second is the number of second to wait until calling the function. The third is the number of seconds to wait until repeating the event, and can be omitted for a one off event.

Here are a couple of examples that use the above functions (note tat a function can be used numerous times). The first waits 7 seconds, then repeats every 4 seconds. The second waits 10 seconds, and does not repeat.

```
game.registerTimedEvent("sayNow", 7, 4);

game.registerTimedEvent("sayThen", 10);

```

This example adds a count to the event, and when it gets to a certain value, it returns `true`, telling Quest to stop it repeating. Note that if you reuse this function, `this.count` will remember its old value, as it is connected to the function, rather than the timer.

```
game.registerEvent("sayOften", function() {
  msg("Often! " + this.count);
  if (!this.count) this.count = 0;
  this.count++;
  if (this.count > 3) return true;
});
```

NOTE: Currently events, once created, last forever; even if they are not repeating, they are still in memory. If you only create a few dozen events, that should be no problem. If you have thousands, you might want to look at purging `game.timerEvents` occasionally.



