# 1. Security:
1. Search for _User Account Control_. Set it to max.
1. Search for _Remote Assistance_.
   1. Launch "Allow remote access to your computer." 
   1. Uncheck the "Allow remote access" checkbox.[^](https://www.laptopmag.com/articles/disable-remote-desktop)
<br><br><br>

----
# 2. Install programs for all users:
It's most secure to use as your daily Windows account one without administrative privileges.

So when installing programs, try to install for all users, otherwise you'd need to install the program again for each user.
<br><br><br>

----
# 3. Turn off Hibernate: 
Hibernate saves the session to the hard drive, and powers off the computer. If you never use it, turning it off removes the Hiberfil.sys file, which is ~7gb. 

<br>

**Costs of Hibernate:**
1. "When computers boot from being powered off, there's a surge of power. Doing so frequently throughout the day can decrease the lifespan of the PC."[^](https://www.pandasecurity.com/en/mediacenter/tips/turn-computer-off/)
1. Writing the session to the disk frequently can decrease its lifespan.

(These costs aren't incurred by Sleep, which merely puts the computer in a low-power state.)

<br>
To turn Hibernation off, run Command prompt as admin, and paste:<br>
&nbsp;&nbsp;&nbsp;&nbsp;powercfg -h off
<br><br><br>

----
# 4. Transferring preferences:
1. Most applications' preferences are in: _[User]/AppData/Roaming_. 
    * (If the _AppData_ directory isn't visible, search for _Show Hidden Files_ and turn it on.)
1. iTunes preferences are in: _[User]/Music/iTunes_.
1. [Transferring Visual Studio preferences](https://github.com/BrandonAlter/Personal-wiki/wiki/Transferring-Visual-Studio-preferences).
<br><br><br>

----
# 5. Shortcuts:
To create shortcuts to Windows functions:<br>
&nbsp;&nbsp;RMB on the desktop > Create Shortcut > Paste location:

1. ms-settings:nightlight<br>
2. ms-settings:windowsupdate
<br><br><br>

----
# 6. See also:
1. [Activating the old Windows Photo Viewer](https://github.com/BrandonAlter/Personal-wiki/wiki/Activating-the-old-Windows-Photo-Viewer)