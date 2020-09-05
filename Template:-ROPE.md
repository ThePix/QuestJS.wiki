A rope is an object that can be attached at one or both end. It can be "tethered", in which case one end is permanently attached to something. The ROPE template includes the TAKEABLE template.

Ropes are tricky things, and it is worth mentioning how they are implemented, if only to ensure it is documented somewhere. A rope has two ends, designated 1 and 2 - but they are assumed to be identical and interchangeable. If a rope is tied to something, then either "tiedTo1" or "tiedTo2" will be set to its name. If both ends are tied to objects, then both "tiedTo1" and "tiedTo2" will be set. In addition, the "locs" is an array of locations the rope passes through, starting at the 1 end and terminating at the 2 end.



By default a rope can be attached to any object that has "attachable" set to `true`, but you can give a rope its own "canAttachTo" to make it more discerning. In the example, the rope is a cable that can only be attached to items where "socket" is `true`.

```
    canAttachTo:function(item) {
      return item.socket
    },
```