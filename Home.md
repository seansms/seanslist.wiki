Welcome to the seanslist wiki!
# Sean's SuperList Wiki

Version 0_9 is now available!

Sean's SuperList is a handy tool to make managing my work-world easier by making my work-lists handy.

No longer look in web pages, excel files or complicated file systems to remember where your to-do and-other lists are.  Open your SuperList app and your lists are there.  It automatically saves and backs up files too!  But how does it look?  How does it work?

![demo_0_9](seanslist_0_9_main.png)

The user is presented with four lists in cool colors.  Each column represents a list.  Going top to bottom, each column starts with the list's name, an input text field, the list contents, and lastly, a drop-down list.  "Achieve" and "New List" buttons appear below.

To add items to a list, type in the text box (it's right between the list title and the list) and then press <enter>.  To remove items from a list select the item and press delete or backspace.  There is no re-ordering or moving of items between lists (not yet, at least).  You can edit a list item in-place (click once, click again).  Any changes to a list forces all lists to be saved automatically (and backed up).

Version 0_9 has a quick configuration step the first time.

![demo_0_9_startup](seanslist_0_9_startup.png)

  I recommend using your first name without any punctuation and press Submit.  Your lists will now appear and you can start.

The Achieve button copies the selected items in lists to <owner>_achievements.txt for the current day.  It will also delete items from lists, so be sure you only have items you want deleted selected.  If you make a mistake, you can recover from one of your backups.

The New List button creates a new empty list in the fourth column.  Try to give your list a unique name, as this version relies on that as the key.

![demo_0_9_newlist](seanslist_0_9_newlist.png)

The Rename List feature is available by double clicking a list name (at the top).  Here, Rachel has doubl-clicked on the green/white Languages.

![demo_0_9_rename](seanslist_0_9_renamelist.png)

Files (on Windows) are stored in the c:\Users\<your windows username>\AppData\Local\Seanslist folder.  Here is where you'll find your lists in text files along with backups.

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

Download the Windows Installer here
[setup seanslist_0_9](setup_seanslist.exe) Currently there's a bug with the icon and the exe after installation.  Find the exe, SeansList0.exe aka the main program, in Program Files (x86).  Double click on it and pin the program to your task-bar until I figure what went wrong.  Or use the build below.

Download the Windows Build here
[build_0_9_01](build_0_9_01.7z) 7z or [build_0_9_01](build.zip) zip
