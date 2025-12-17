# deluge-gtk-path-chooser-hack-fix
There is an issue on linux systems where deluge-gtk crashes when trying to select a folder path from a pop-up menu. This modified py file is complete hack but prevents the crash and allows you to move torrents to differnet download folders from the gui application.


Found out this could be fixedfrom this post:
https://www.mail-archive.com/deluge-dev@googlegroups.com/msg10846.html (https://archive.is/a1uU2)

which linked to his comment here:
https://dev.deluge-torrent.org/ticket/3625#comment:4 (Adding a literally "break" statement I don't think made sense. So I 
)

Adding a literally "break" statement I don't think made sense. So I avoided the call to Gdk.keyboard_grab() by just having the 'if' statement always return true.

This almost certainly breaks something.. but it was already broken. Sharing the file here for my owb reference for other machines I may install deluge on as thinclient.

Also in case anyone who needs this might come across it. Many I think need this broken functionality working by any means.
