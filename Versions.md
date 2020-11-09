Github tracks changes, and sometimes these are made more than once a day. For the most up-to-date version, your best bet is to clone the repository, and delete all the extraneous files. Usually - but not always - changes are uploaded only once the unit tests all pass.

This version history logs the version of the zipped file, which is updated rather less regularly, and only when I am reasonably confident that it works.

QuestJS is also version 6 of Quest, however it is also vital that the version is tracked within that. I have taken the decision to track versions from 0.1, as this better reflects the pre-release state than version 6.0. The first release is therefore _Quest 6 version 0.1_.

Version|Date|Comments
---|---|---
0.1|09/Oct/20|First version of the .zip file
0.2|09/Nov/20|Second version, prompted by Windows corrupting the 0.1, and Github uploading that. Added support for both node maps and image maps, changing the POV, sounds.

As of 0.2, `settings.questVersion` records the version and the ABOUT command reports it.

It is possible the editor will have its own version scheme.

