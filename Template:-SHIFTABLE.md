An item that is shiftable can be pushed or pulled from one room to another, in any direction where there is an exit, other than up.

You can give the item its own `shift` attribute for more control over the process. This should return a Boolean indicating success or failure, and take three parameters, the character doing the pushing, the direction and the verb (in case you want PUSH to do something different to PULL).

You can set an exit to stop items being pushed though it by giving it a `noShiftingMsg`, which can either be a string, or a function that returns a string, and takes the character and item as parameters.

That is all there is to it!

