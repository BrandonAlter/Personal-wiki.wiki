# 1. Programs:
When installing programs, try to install for all users. It's most secure to use as your daily Windows account an account without administrative privileges.

Old Photo Viewer: double click this .reg script to unhide in the registry the old Windows Photo Viewer.

----
#2. Turn off Hibernate: 
Hibernate saves the session to the hard drive, and powers off the computer. If you never use it, turning it off removes the Hiberfil.sys file, which is ~7gb. 

Costs of using hibernate:
1. "When computers boot from being powered off, there's a surge of power. Doing so frequently throughout the day can decrease the lifespan of the PC."[^](https://www.pandasecurity.com/en/mediacenter/tips/turn-computer-off/)
1. Writing the session to the hard disk decreases the lifespan of the disk. (When hibernate is enabled, is Windows frequently writing to the Hiberfil.sys file to allow quick hibernation in case the user selects it?)

To turn hibernation off: Command prompt as admin: powercfg -h off.

----
# 3. Transferring preferences.
**iTunes:**  library is in Agesilaus/Music/iTunes, not AppData.

**Visual Studio preferences:**
Visual Studio 2015: \Documents\Visual Studio 2015

Visual Studio 2017:
1. \AppData\Local\Microsoft\VisualStudio\
1. \AppData\Roaming\Microsoft\VisualStudio\

**Setting up Code Snippets:** Tools > Code Snippets Mgr > Language:C#. Add location.

----
# 4. Desktop shortcuts:
RMB on desktop > Create Shortcut > Paste location: ms-settings:nightlight
