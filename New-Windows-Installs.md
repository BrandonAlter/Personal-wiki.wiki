# 1. Programs:
It's most secure to use as your daily Windows account an account without administrative privileges.

So when installing programs, try to install for all users, otherwise you'd need to install the program again for each new user.
<br><br><br>

----
# 2. Security:
1. Search for _User Account Control_. Set it to max.
1. Search for _Remote Assistance_. Make sure it's disabled.
<br><br><br>

----
# 3. Turn off Hibernate: 
Hibernate saves the session to the hard drive, and powers off the computer. If you never use it, turning it off removes the Hiberfil.sys file, which is ~7gb. 

<br>

**Costs of using Hibernate:**
1. "When computers boot from being powered off, there's a surge of power. Doing so frequently throughout the day can decrease the lifespan of the PC."[^](https://www.pandasecurity.com/en/mediacenter/tips/turn-computer-off/)
1. Writing the session to the hard disk decreases the lifespan of the disk. (And when Hibernate is enabled, is Windows frequently writing to the Hiberfil.sys file?)

(These costs aren't incurred by Sleep, which merely puts the computer in a low-power state.)

<br>
To turn Hibernation off: run Command prompt as admin and type: powercfg -h off.
<br><br><br>

----
# 4. Transferring preferences:
1. Most applications' preferences are in: _User/AppData/Roaming_. 
    * (If the AppData directory isn't visible, search for Show Hidden Files and turn it on.)
1. iTunes: the preferences are in: _User/Music/iTunes_.
1. [Transferring Visual Studio preferences](https://github.com/BrandonAlter/Personal-wiki/wiki/Transferring-Visual-Studio-preferences).
<br><br><br>

----
# 5. Desktop shortcuts:
To create shortcuts to Windows functions:<br>
&nbsp;&nbsp;RMB on desktop > Create Shortcut > Paste location.

1. ms-settings:nightlight<br>
2. ms-settings:windowsupdate
<br><br><br>

----
# 6. See also:
1. [Activating the old Windows Photo Viewer](https://github.com/BrandonAlter/Personal-wiki/wiki/Activating-the-old-Windows-Photo-Viewer)