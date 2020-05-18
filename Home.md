Welcome to the seanslist wiki!
# Sean's SuperList Wiki

Coming soon-yaml based config file...

Sean's SuperList is an experimental program that attempts to make managing my work-world easier by making to-do lists and others handy.  

It's at version 0 and very-much only for those who know their way around python and file systems.  It is based on the WxPython libraries which are supposed to work on Windows, Linux and Mac.  So far, I've only run it on Windows 10.

![demo_0_7](https://github.com/seansms/seanslist/blob/master/SeansList_Demo_0_7.png)

The user is presented with four lists in various colors.  Each column represents a list.  Going top to bottom, each column starts with the list's name, an input text field, the list contents, and lastly, a drop-down list.  An "Archive" button appears on the bottom and applies to all lists.

The basic functionality is to add items to a list, type in the text box and then press <enter>.  To remove items from a list select the item and press delete or backspace.  There is no re-ordering or moving of items between lists.  You can edit a list item in-place.  Any changes to a list forces all lists to be saved automatically.  There is no undo.

Archive will also delete items from lists but will copy the contents into an archive named Sean_achievements.txt as a list for the current day.

All lists are stored in the file my_lists.txt.  Each time a change is made, it is saved automatically and the previous version is saved as my_list2.txt.  And my_list2.txt is saved as my_list3.txt.  If you make a mistake, you can stop the program and copy my_list2.txt on top of my_list.txt and start up again.  

The program is intended to always be running so you can quickly make changes to your lists, but if you do shut down or restart, it will remember things as you left it.

See the README for how to customize this tool.




