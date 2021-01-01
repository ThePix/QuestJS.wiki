So you want to publish your game...

_If you have renamed the game folder, you will probably need to rename it to "game" in your upload (more [here](https://github.com/ThePix/QuestJS/wiki/Authoring-several-games-at-once))._

# Uploading to textadventures.co.uk

Having you game hosted on textadventures.co.uk is great because you do not need your own website, but it has other advantages. It is one of the biggest repositories of interactive fiction on the internet, which means people go there to find games. Furthermore, it has a comment and review system built-in.

Open to the game directory, and select all the JavaScript files, as well as `index.html` and `styles.css`, and also the directories, `images` and `lib`. Zip them all into one file (how you do that depends on your PC, I use [7-Zip](https://www.7-zip.org/)); make sure it is a .zip file that is produced. You might want to rename it at this point.

Now go to the textadventures.co.uk web site, and click on "Create", then "Upload game". Follow the instructions on the screen, and away you go!

When you upload a new game, it should then be available immediately. If you are updating an existing game, it can take quite a while for the changes to manifest (I think somewhere your old game will be cached, and it takes a while for the cache to expire). If the new version is not there after 24 hours, though, something has gone wrong.


# Uploading to your own web site

_Some systems use the word "folder", others the word "directory"; they mean the same thing._

If you have your own web site you will presumably already have a way to upload web pages (FileZilla and WinSCP are popular tools). The best way to proceed is to create a new folder named after your game (I suggest all lowercase, no spaces or special characters). Then simply upload index.html, together with the folders, to a single location in your web site.


Some web site platforms are designed such that the author edits the pages directly (this web site is an example). That makes things a little more difficult, but it should nevertheless have a way to upload media and it should be possible to upload your game using that. You may encounter two issues. The first it that it might consider JavaScript files a security risk, and just not allow them. If that is the case, the best you can do is find another platform, unfortunately.

The other issue is that you need to be able to use folders. How that works will depend on the platform. For example, in WordPress, media by default gets put in a folder depending on the month it is uploaded. That is not going to work!  It does, however, have a "Media Library Folders" extension that gives the author full control.

Whatever system you are using, you need to upload the index.html page first, then upload the other folders into the same place, making sure that you end up with index.html and all the other folders in the same folder. You should check the contents of each game folder to ensure the platform has not tried to do something "clever" and extract its contents.