Uploading was briefly covered in the tutorial, but is worth expanding on.

### Pre-releasing Testing

Before you even think about releasing your game, you need to thoroughly check to make sure it works properly, and that it has sensible responses for things that a player might reasonably type while playing it. To create a good game is a lot of hard work, and while it might be tempting to release your first efforts after a minimal amount of testing, your players won’t thank you for it. It will get poor views, and less people will want to try it out.

Here are some things to think about before unleashing your game on an unsuspecting public:

* Think about all the objects a player might refer to – make sure everything you refer to in your descriptions is at least set up as a scenery object.
* Think about all the different things a player might reasonably try to do with an object – set up commands, even if they just tell the player that they can’t do that.
* Think about all the different ways a player might type a command, and make sure you have enough alternatives set up.
* Think about the different ways a player might refer to an object, and set up alternative names.
* Make sure you test your game thoroughly.
* Spell check!


### Prepare your game

This is for uploading to the Text adventures website; if you intend to upload to your own web site, that will be discussed later.

You need to create a ZIP file that contains all your game files. How you do that depends on your operating system and software. If you are using Windows, I recommend 7Zip, which is free and open source. There are versions for Mac and Linux, but it looks like they are unofficial, and I cannot comment on. You might also want to look at FreeArc for Linux or iZip for Mac.

You need to include in the ZIP file:

* page.html
* lib folder
* lang folder
* game folder
* image folder (if you have images)

Obviously, if you are using custom file/folder names adjust accordingly. If you are using a custom library, or separate folders for videos and sounds, add those folders too.

Optionally, you may want to then delete files from the folders you are not using. this will make you game smaller - though not by much, so arguably not worth the bother. Where it may be significant is the images, videos and sounds folder, if there are files in there you are sure are not used.


### Upload as an unlisted game

On the Text Adventurers web site, log in, then click on Create at the top, then Upload game below that. Then just follow the instructions.

For more on the Publish tool, including the size limitations, see below.

### Beta testing

Now get some other people to test it – you’ll be surprised at all the things they pick up that you would never have thought of. This is called beta-testing, and while it can be a pain, especially as you are keen to get your game out there fast, is well worth it in the long run. A couple of bugs in your game will quickly lead to bad reviews.

Have a statement at the start of your game explaining that this is a beta version, what version it is and how testers can send you comments. When you upload a new version, make sure you have changed the text to say it is the new version. Hopefully your testers will tell you which version they were looking at.

Obviously when you release, this text should be modified or deleted!

One way to approach beta-testing is to record a transcript with SCRIPT ON. The tester can add a comment at any point by typing a * at the start of the line, and then typing whatever she wants. At the end of the session SCRIPT SHOW will display the transcript in a new tab (a link will allow the player to do this if the game has finished, and the text input is no longer there). This can be copy-and-pasted to the author, who can then quickly search though for errors and comments.

### Public upload

Once all the bugs are sorted, upload your game again, just as before. Check the game listing text is fine, and set who can access the game to everyone. Congratulations, your game is now live!


### Uploading to Your Own Website

If you want to host the game on your own site, you should upload the game files directly, rather than in a ZIP file. You need to ensure they end up in the correct folders.

If you have your own web site you will presumably already have a way to upload web pages (FileZilla and WinSCP are popular tools). The best way to proceed is to create a new folder named after your game (I suggest all lowercase, no spaces or special characters). Then simply upload page.html, together with the folders, to that location.

Some web site platforms are designed such that the author edits the pages directly (this web site is an example). That makes things a little more difficult, but it should nevertheless have a way to upload media and it should be possible to upload your game using that. You may encounter two issues. The first it that it might consider JavaScript files a security risk, and just not allow them. If that is the case, the best you can do is find another platform, unfortunately.

The other issue is that you need to be able to use folders. How that works will depend on the platform. For example, in WordPress, media by default gets put in a folder depending on the month it is uploaded. That is not going to work! It does, however, have a "Media Library Folders" extension that gives the author full control.

Whatever system you are using, you need to upload the page.html page first, then upload the other folders into the same place, making sure that you end up with page.html and all the other folders in the same folder. You should check the contents of each game folder to ensure the platform has not tried to do something "clever" and extract its contents.


### Announcement

Now all you have to do is tell people about it, so they will play it.

You can announce your game on:

* the textadventures.co.uk [Game Announcements and Feedback forum](http://textadventures.co.uk/forum/games)
* the [intfiction.org forums](https://intfiction.org/c/playing/project-announcements/50)
* [IFDB](https://ifdb.tads.org/)



### Size Limitations

The Text Adventurers web site has a 20 Mb upload limit. This is the size of the ZIP file, and in terms of game, that is a huge amount, and you will be doing well to build a game that is even 1 Mb (the tutorial game is 0.1 Mb). However, images, videos and sounds can seriously inflate the file size.

If you are uploading to your own web site that limitation does not apply, but it may still be worth reducing file sizes anyway, as it will make downloads faster.

You can reduce the size of your game by:

* Removing files that are not used
* Use smaller or lower quality images, videos and sound clips (I have heard Pixillion Image Converter and Switch Sound Converter are useful here)
* Host larger video/image/sound files on another web site

### Cover Image

The Text Adventures web site allows you to add an image to your file listing, in Quest 5 you can add that to your game, in Quest 6 you need to upload it separately. Go to your game listing, click "Edit Image", then upload the file.

I think somewhere there is a recommendation that the image is 512 by 512 pixels, however the front page will stretch and squeeze it to fit the page, so it does not matter that much.