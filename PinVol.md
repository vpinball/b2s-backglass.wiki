It is possible to edit the volume settings file and change all pinup entries into one:

In PinVolSettings.ini (last 3 lines), this makes sure any form from Pup is saved as ONE entry in the PinVolTables.ini

```
Program = displayName:"PinUpMenu",appType:"PinUpMenu",exe:"pinupmenu.exe"
Program = displayName:"PinUpDisplay",appType:"PinUpMenu",exe:"pinupdisplay.exe"
Program = displayName:"Not Responding",windowPattern:".*Not Responding.*"
```


PinVolVol.ini

```
Global = 100
Night = 25
Default = 77
```

PinVolTables.ini (First 7 lines) As far as I know System entry is for Windows, when exiting Pup

```
# PinVol volume levels list
# Saved 3/10/2023 7:28:43 PM
System 77 77 0 -15 0
PinUP Popper 77 77 0 0 0
PinUpDisplay 77 77 0 0 0
Visual Pinball 77 77 0 0 0
```
