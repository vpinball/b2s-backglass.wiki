## Updaters: 
Whatever you do on your Installation, - be sure to make a backup first. No backup - No pity!

**PinUP Popper BALLER Installer** users **please wait!, we are still working on a smooth upgrade**

## Things to backup:
Its always a good Idea to backup the folder, where your **B2S Server" is installed. Backup all Files, belonging to the Server:
Everything starting with B2S, B2SBackglassServer.dll, B2SBackglassServerEXE.exe, B2SServerPluginInterface.dll,  ... 

**Be sure to save:** (Its always a good Idea to have backup of:) ScreenRes.txt, B2STableSettings.xml, Backup your Plugins Folder!!
Be sure to be able to restore your B2S-BackglassServer files, if something goes wrong.

## How to update

To update your installed Server, download the Zip File containing the new Version, unzip all the files and **unblock** them if needed. 
(using 7zip will make unblocking obsolete, 7zip can do this for you)

Put all the files into the folder, where your Backglass Server is already installed, overwriting the old files. 
For most Installations this will be your Table Folder. 
**Do not delete or copy over your existing screenres.txt and your B2STableSettings.xml**

**B2SBackglassServerEXE.exe is already Large Address Aware. No need to patch 4GB anymore!**

When you copied over your files, your Server will run, but it is a good Idea to re-register it again calling [B2SBackglassServerRegisterApp.exe](B2SBackglassServerRegisterApp).
With Version 2.0.0 there is a new feature using a [right mouse-click context menu](RightMouseClick-Context-Menu) to edit your tablename.res and/or to copy your Screenres template to your table.
To get this Features, it is also registered using the [B2SBackglassServerRegisterApp.exe](B2SBackglassServerRegisterApp). (See description) Maybe on some systems this should be done with admin-rights.

## 64bit VPX Pincab Setup Guide

[64bit VPX Pincab Setup Guide](64bit-VPX-Pincab-Setup-Guide)
