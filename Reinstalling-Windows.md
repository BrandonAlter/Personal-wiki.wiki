# 1. Programs:
It's most secure to use as your daily Windows account an account without administrative privileges. So when installing programs, try to install for all users.

----
# 2. Turn off Hibernate: 
Hibernate saves the session to the hard drive, and powers off the computer. If you never use it, turning it off removes the Hiberfil.sys file, which is ~7gb. 

Costs of using hibernate:
1. "When computers boot from being powered off, there's a surge of power. Doing so frequently throughout the day can decrease the lifespan of the PC."[^](https://www.pandasecurity.com/en/mediacenter/tips/turn-computer-off/)
1. Writing the session to the hard disk decreases the lifespan of the disk. (When hibernate is enabled, is Windows frequently writing to the Hiberfil.sys file to allow quick hibernation in case the user selects it?)

To turn hibernation off: Command prompt as admin: powercfg -h off.

----
# 3. Transferring preferences.
**iTunes:**  library is in Agesilaus/Music/iTunes, not AppData.

<br>
**Visual Studio preferences:**

Visual Studio 2015:<br>
\Documents\Visual Studio 2015

Visual Studio 2017:
1. \AppData\Local\Microsoft\VisualStudio\
1. \AppData\Roaming\Microsoft\VisualStudio\

<br>
**Setting up Code Snippets:**<br>
Tools > Code Snippets Mgr > Language:C#. Add location.

----
# 4. Desktop shortcuts:
RMB on desktop > Create Shortcut > Paste location:<br>
ms-settings:nightlight

----
# 5. Old Photo Viewer:
The pre-Windows 10 Photo Viewer is still in Windows, but is hidden. To unhide it in the registry, download [this](https://github.com/BrandonAlter/Personal-wiki/blob/main/Activate-Photo-Viewer-on-Windows-10.zip) .reg script, and double-click it. (You can open the script in notepad to see what it does.) 

1. Old: This is the photo viewer with a white background, and zooming in pixelates the image.
1. New: The new Windows 10 image viewer can still be used normally. (It has a black background, and zooming in is smooth.)
