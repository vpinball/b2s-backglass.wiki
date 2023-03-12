### Single screen setup

![BloodMachinesDesktop-Backglass-DMD](images/BloodMachinesSingleScreenFullDMD.jpg)

Single Screen - Showing Table, Backglass, B2S DMD with DMD on top

<details>
  <summary>Screenres file for a single screen setup 4K</summary>

``` Python
# This is a ScreenRes file for the B2SBackglassServer. 
# From release 1.3.1.1 comment lines like this starting with a "#" are supported. 
# If you use tools not supporting comments (or old releases), you need to remove these lines or let B2S_ScreenResIdentifier do it for you!
# Playfield Screen resolution width/height
2560
1440
# Backglass width/height (or background when StartBackground is active)
1920
1080
# Backglass Display Devicename screen number (\\.\DISPLAY)x for the Playfield or screen on position (@x) or screen index (=x)
2
# X/Y position for the backglass relative to the upper left corner of the selected screen (background when StartBackground is active)
0
0
# width/height of the DMD area in pixels - For 3 screen setup (DMD gets defaults when set to 0/0)
0
0
# X/Y position of the DMD area relative to the upper left corner of the backglass screen - For 3 screen setup
0
0
# Y-flip, flips the LED display upside down
0
# Backglass X/Y position when StartBackground is active, relative to upper left corner of the selected screen
0
0
# Backglass width/height when StartBackground is active
0
0
# C:\path\Frame = The path to the location where you have the background image or black if none selected.
#C:\path\my_bezel_for_EM_or_grill_for_dual_screen.png
```

</details>

<details>
<summary>Screenres file for a single screen setup HD (shown above)</summary>

``` Python
# This is a ScreenRes file for the B2SBackglassServer. 
# From release 1.3.1.1 comment lines like this starting with a "#" are supported. 
# If you use tools not supporting comments (or old releases), you need to remove these lines or let B2S_ScreenResIdentifier do it for you!
# Playfield Screen resolution width/height
1920
1080
# Backglass width/height (or background when StartBackground is active)
520
318
# Backglass Display Devicename screen number (\\.\DISPLAY)x for the Playfield or screen on position (@x) or screen index (=x)
1
# X/Y position for the backglass relative to the upper left corner of the selected screen (background when StartBackground is active)
1379
31
# width/height of the DMD area in pixels - For 3 screen setup (DMD gets defaults when set to 0/0)
520
318
# X/Y position of the DMD area relative to the upper left corner of the backglass screen - For 3 screen setup
-1356
0
# Y-flip, flips the LED display upside down
0
# Backglass X/Y position when StartBackground is active, relative to upper left corner of the selected screen
0
0
# Backglass width/height when StartBackground is active
0
0
# C:\path\Frame = The path to the location where you have the background image or black if none selected.
#C:\path\my_bezel_for_EM_or_grill_for_dual_screen.png
```

</details>