There are various types of errors that can occur when playing a text adventure. We can from the start consider bugs. This is an error in the game itself, something that the creator should correct (we can call these type 0 errors). However, this page is about _other_ errors. Errors that result from what the player has typed.

It is useful to consider three components in the process at this point. We have the player, a real human, sat at his or her computer. Then we have the player character (PC), an entity in the game world, who will move and act as directed by the player. Between these two sits the parser, whose role is to try to understand what the player means, and pass that on to the PC.

Type 1 error

In this work, a type 1 error is when the parser cannot understand what the player is trying to do. In this event, the parser just gives up, and reports back to the player. The PC is not involved and there should be no change to the game world.

Type 2 error

A type two error is when the parser understands what the player wants to do, but realises it is impossible. For example, the player types WEST when the only door is to the north, or TALK TO HAT when the hat is just an inanimate object. For a type 2 error, the PC does not do anything, and the game world is not updated.

Type 3 error

A type three error is much like a type two error, except that the PC does act. In the above examples, this would be the player heading west and bumping into the wall, or talking to the hat, despite it not responding. For a type three error, the PC is taking action, but the action fails. The game world may be updated, and turnscripts would run.

You may consider these both type 2 errors. How about this: 

> TALK TO BORIS
>
> You start talking to Boris, but he does not respond. You realise he is dead!

I think that is a more definite type 3 error. For one hing, the PC has now discovered that Boris is dead so the game world is (or should be) different. What if the player does TALK TO BORIS? Type 2 or type 3?

The line between types 2 and 3 is very vague, and to a degree down to choice.