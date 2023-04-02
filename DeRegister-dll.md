If you want to move your Backglass Server installation to another folder, or you have registered it in a wrong location, it may be necessary to uninstall/deregister B2SBackglassServer.dll. 

The easiest way to do this is with a program named RegDllView. You need to download the program and unzip it into a folder. 
Download link: [🌍RegDllView](https://www.nirsoft.net/utils/registered_dll_view.html)

Start RegDllView.exe with a right click -> run as admin. A window with all registered *.dll files on your system opens.

Locate the B2SBackglassServer.dll. (Edit/Find search for "B2S")
select B2SBackglassServer.dll (Attention: select ONLY this dll!)
With right mouse click select unregister selected Files in the context menu

![regdllview](images/DLLView.png)

Run the [B2SBackglassServerRegisterApp](B2SBackglassServerRegisterApp) to install/register your installation 


### Video

[![How to de-register a Backglass-Server-DLL](https://i.ytimg.com/vi/QZ8VG_1IJZw/sddefault.jpg)](https://www.youtube.com/watch?v=QZ8VG_1IJZw "How to de-register a Backglass-Server-DLL")