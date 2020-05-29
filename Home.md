Welcome to the seanslist wiki!
# Sean's SuperList Wiki

Version 0_8 now includes the creation of a config.yaml file to separate the configuration from the code.

Sean's SuperList is a handy tool to make managing my work-world easier by making to-do lists and others ever-present.

This code those who know their way around python 3 and their computer's file system.  It is based on the WxPython libraries which are supposed to work on Windows, Linux and Mac.  So far, I've only run it on Windows 10.

![demo_0_8](https://github.com/seansms/seanslist/blob/master/SeansList_Demo_0_8_default.png)

The user is presented with four lists in cool colors.  Each column represents a list.  Going top to bottom, each column starts with the list's name, an input text field, the list contents, and lastly, a drop-down list.  An "Archive" button appears on the bottom and applies to all lists.

The basic functionality is to add items to a list, type in the text box and then press <enter>.  To remove items from a list select the item and press delete or backspace.  There is no re-ordering or moving of items between lists.  You can edit a list item in-place.  Any changes to a list forces all lists to be saved automatically.  There is no undo.

Version 0_8 has a setup script called initialize.py.  From a command line, run py initialize.py.  This allows you to easily set the owner's name.  I recommend using your first name without any punctuation, but you can try it and see what happens.  Instead of files named "my_list" they will be personalized with the owner's name, annotated below as <owner>.  See readme.txt for more information.

Archive will also delete items from lists but will copy the contents into an archive named <owner>_achievements.txt as an easy way to list your achievements for the current day.

All lists are stored in the file <owner>_lists.txt.  Each time a change is made, it is saved automatically and the previous version is saved as <owner>_list2.txt.  And <owner>_list2.txt is saved as <owner>_list3.txt etc.  If you make a mistake, you can stop the program and copy <owner>_list2.txt on top of <owner>_list.txt and start up again.  You MUST restart if you make any changes to the <owner>_lists.txt file outside of the program.

The program is intended to always be running so you can quickly make changes to your lists, but if you do shut down or restart, it will remember things as you left it because it only saves when you make a change.

See the README.TXT for how to customize this tool.

Some color options below, and yes, you can make your own palette!

Fresh Palette
![demo_0_8](https://github.com/seansms/seanslist/blob/master/SeansList_Demo_0_8_fresh.png)
Hot Dog Palette
![demo_0_8](https://github.com/seansms/seanslist/blob/master/SeansList_Demo_0_8_hotdog.png)
Pro Palette
![demo_0_8](https://github.com/seansms/seanslist/blob/master/SeansList_Demo_0_8_pro.png)
Surf Palette
![demo_0_8](https://github.com/seansms/seanslist/blob/master/SeansList_Demo_0_8_surf.png)



