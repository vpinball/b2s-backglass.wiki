

If you want to find out which backglass files has a grill defined inside:

with the use of powershell:


``` CMD
@echo off
powershell.exe -noprofile -command "&Get-ChildItem -Filter *.directb2s -Recurse |Select-String -Pattern '^  <GrillHeight Value=\"[0-9]{3}\"'
pause
```

Delete all empty PUPVideos folders

``` CMD
powershell -command "dir -Directory  C:\vPinball\PinUPSystem\PUPVideos | where {($_ | dir).Count -eq 0} | rmdir"
```

Set volume for different apps using [app_audio_config from nirsoft](https://www.nirsoft.net/utils/app_audio_config.html)
``` CMD
AppAudioConfig.exe /SetVolume 100 "VPinball995.exe"
AppAudioConfig.exe /SetVolume 100 "VPinballX.exe"
AppAudioConfig.exe /SetVolume 100
```

