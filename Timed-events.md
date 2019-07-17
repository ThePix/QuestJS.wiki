Timed events happen at a certain time in the real world, as opposed to the game world.

The system maintains a ticker that fires every second. Events can be registered to fire at a specific second.

Create a timed event using the `game.registerTimedEvent`, which takes three parameters. The first parameter is the function, what will happen. The second is the number of second to wait until calling the function. The third is the number of seconds to wait until repeating the event, and can be omitted for a one off event.

Here are a couple opf examples that simply print a message. The first waits 7 seconds, then repeats every 4 seconds. The second waits 10 seconds, and does not repeat.

```
game.registerTimedEvent(function() {
  msg("Now!"); 
}, 7, 4);

game.registerTimedEvent(function() {
  msg("Then!"); 
}, 10);
```

Internally each event is a dictionary, and you can use `this` inside the function to access it. This example adds a count to the event, and when it gets to a certain value, it removes the "interval" attribute from the dictionary, preventing the event from repeating.

```
game.registerTimedEvent(function() {
  msg("Now! " + this.triggerTime);
  if (!this.count) this.count = 0;
  this.count++;
  if (this.count > 3) delete this.interval;
}, 7, 4);
```

NOTE: Currently timed events do not get saved. The issue here is that we cannot save functions, so simply saving the array of events is not going to work. Any timers that are going from the start should still be going; others will not.

NOTE: Currently events, once created, last forever; even if they are not repeating, they are still in memory. If you only create a few dozen events, that should be no problem. If you have thousands, you might want to look at purging `game.timerEvents` occasionally.