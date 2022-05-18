[A work in progress]

QuestJS gives you access to everything, so there is no limit to what can happen in your game as long as it can happen inside a browser. For the purposes of this article, I am thinking more specifically about what is happening in the game world. How do you go about coding that bizarre, complex and wonderful feature of your game?

The first step is to define exactly how it will play out. Write out some transcripts then show what the user will type and how the game will respond. I would suggest at least three, one being a perfect run through, and a couple when the user gets it wrong in different ways.

This is vital because it will tell you if your feature can be translated into interactive fiction. If you cannot think what the user might type, or how the game might respond, then your feature is not going to work.

Once you have a transcript, you can build the environment - create the relevant location and items. You might want to create a [CHEAT command](https://github.com/ThePix/QuestJS/wiki/Debugging#custom-debugging-commands) so you can quickly get to the location to try it out.

Now create the custom commands. Think about synonyms. For the script, whether on the command itself, or the verb on the item, go through all the conditions that mean the command fails.