# 1. Programs:
When installing programs, try to install for all users. It's most secure to use as your daily Windows account an account without administrative privileges.

**Old Photo Viewer: **
Download [this](https://github.com/BrandonAlter/Personal-wiki/blob/main/Old-Photo-Viewer-on-Windows-10/Activate%20old%20Windows%20Photo%20Viewer%20on%20Windows%2010.reg) .reg script, and double-click it to unhide the old, pre-Windows-10 Photo Viewer in the registry. (You can open the script in notepad to see what it does.) 

This is the image viewer with a white background, and zooming in pixelates the image. The new image viewer (black background, and zooming in is smooth) can still be used normally. 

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
