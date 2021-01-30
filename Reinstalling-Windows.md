# 1. Programs:
It's most secure to use as your daily Windows account an account without administrative privileges. So when installing programs, try to install for all users.
<br>

----
# 2. Turn off Hibernate: 
Hibernate saves the session to the hard drive, and powers off the computer. If you never use it, turning it off removes the Hiberfil.sys file, which is ~7gb. 

Costs of using hibernate:
1. "When computers boot from being powered off, there's a surge of power. Doing so frequently throughout the day can decrease the lifespan of the PC."[^](https://www.pandasecurity.com/en/mediacenter/tips/turn-computer-off/)
1. Writing the session to the hard disk decreases the lifespan of the disk. (When hibernate is enabled, is Windows frequently writing to the Hiberfil.sys file to allow quick hibernation in case the user selects it?)

To turn hibernation off: Command prompt as admin: powercfg -h off.
<br><br>

----
# 3. Transferring preferences:
1.iTunes: the library is not in AppData, but rather in User/Music/iTunes.
1.[Transferring Visual Studio preferences](https://github.com/BrandonAlter/Personal-wiki/wiki/Transferring-Visual-Studio-preferences).
<br><br>

----
# 4. Desktop shortcuts:
RMB on desktop > Create Shortcut > Paste location:<br>
ms-settings:nightlight
<br><br>

----
See also:
1. [Activating the old Windows Photo Viewer](https://github.com/BrandonAlter/Personal-wiki/wiki/Activating-the-old-Windows-Photo-Viewer)