# 1. Force dark mode:
In Chrome, paste this into the address bar to force all sites to use dark mode:<br>
` chrome://flags/#enable-force-dark `<br>

Set it to:  _Simple CIELAB-based inversion_
<br><br><br>

----
# 2. Shortcuts:
To create shortcuts to Windows functions:<br>
&nbsp;&nbsp;RMB on the desktop > Create Shortcut > Paste location:

1. ms-settings:nightlight<br>
2. ms-settings:windowsupdate
<br><br><br>

----
# 3. Activate old Photo Viewer:
[Activating the old Windows Photo Viewer](https://github.com/BrandonAlter/Personal-wiki/wiki/Activating-the-old-Windows-Photo-Viewer)
<br><br><br>

----
# 4. Security:
1. _User Account Control_: set to max.
1. _Core Isolation_: turn on _memory integrity_.
1. _Remote Access_.
   1. Launch "Allow remote access to your computer." 
   1. Uncheck the "Allow remote access" checkbox.[^](https://www.laptopmag.com/articles/disable-remote-desktop)
1. _Random hardware addresses_.
   1. Set it to Change Daily.[^](https://answers.microsoft.com/en-us/windows/forum/all/real-difference-between-on-and-change-daily-random/e163e27b-4eca-43f2-be5e-9a8ab4f31f81)
   1. (Find it by searching for WiFi, then clicking your network.)
<br><br><br>

----
# 5. Install programs for all users:
It's most secure to use as your daily Windows account one without administrative privileges.

So when installing programs, try to install for all users, otherwise you'd need to install the program again for each user.
<br><br><br>

----
# 6. Turn off Hibernate: 
Sleep mode is preferable to Hibernate mode. 
1. Sleep is a low-power mode in which the computer's state is kept in memory.
1. Hibernate saves the session to the hard drive, and powers off the computer. If you never use it, turning it off removes the Hiberfil.sys file, which is ~7gb. 

<br>

**Costs of Hibernate:**
1. "When computers boot from being powered off, there's a surge of power. Doing so frequently throughout the day can decrease the lifespan of the PC."[^](https://www.pandasecurity.com/en/mediacenter/tips/turn-computer-off/)
1. Writing the session to the disk frequently can decrease the disk's lifespan.

To turn Hibernation off, run Command prompt as admin, and paste:<br>
`powercfg -h off`

<br><br><br>
----
# 7. Delete leftover directories from old Windows installs that require permission from an old admin account.
Command prompt as admin:<br>
`powercfg /SETACVALUEINDEX SCHEME_CURRENT SUB_NONE CONSOLELOCK 0`<br>
More info: https://answers.microsoft.com/en-us/windows/forum/all/unable-to-change-sign-in-options-authentication-is/70c9ca38-d636-4ae2-b3c2-5f34e9870529
<br><br><br>
----
# 8. Delete leftover directories from old Windows installs that require permission from an old admin account.
Command prompt as admin:<br>
1. takeown /F "E:\a" /A /R /D Y
1. icacls "E:\a" /T /grant administrators:F 
1. rd /s /q "E:\a"
More info: superuser.com.
<br><br><br>
----
# 9. Transferring preferences:
1. Most applications' preferences are in: _[User]/AppData/Roaming_. 
    * (If the _AppData_ directory isn't visible, search for _Show Hidden Files_ and turn it on.)
1. iTunes preferences are in: _[User]/Music/iTunes_.
1. [Transferring Visual Studio preferences](https://github.com/BrandonAlter/Personal-wiki/wiki/Transferring-Visual-Studio-preferences).
<br><br><br>
