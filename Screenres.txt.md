If you do a fresh install or, in Case you lost it by mistake - you will need to have a screenres.txt fitting to your system.

What is a ScreenRes.txt?
The ScreenRes.txt contains all information the server needs to know the positions and sizes of your Backglass, B2S-DMD and Background-Pictures if you use it. 
If you have no [tablename.res](Tablename.res) file with your table, 
the **B2S Server** will use the settings from the global ScreenRes.txt file instead which is located in your Backglass Server or tables folder.

The default filename **ScreenRes.txt** can be altered by setting the registry key `Software\B2S\B2SScreenResFileNameOverride` to a different filename.

When the **B2S Server** starts, it tries to find the ScreenRes files in this order:

1. tablename.res next to the tablename.vpx
2. Screenres.txt ( or whatever you set in the registry) in the same folder as tablename.vpx
3. Screenres.txt ( or whatever you set in the registry) as tablename/Screenres.txt
4. Screenres.txt ( or whatever you set in the registry) in the folder where the B2SBackglassServerEXE.exe is located. (V1.4.1)

From **B2S Server** release 1.3.1.1 comment lines starting with a "#" are supported. **If you use tools (or old releases) not supporting comments, you need to remove these lines or let [B2SScreenResIdentifier.exe](B2SScreenResIdentifier) do it for you!**

Example ScreenRes file:
``` Python
# This is a ScreenRes file for the B2SBackglassServer. 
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
# By removing this last line, [B2SWindowPunch](B2SWindowPunch) would be deactivated
#B2SWindowPunch=off
```
## Background (so called small button)

As you see in the comments above, the format has become a little complicated, 
depending on if you have Background/small button active in the settings, the lines in the file have different meaning:

<table>
	<tbody>
		<tr>
			<th>&nbsp;</th>
			<td>Background OFF</td>
			<td>ON (V2.0.0)</td>
			<td>Changed meaning &lt; 2.0.0</td>
			<td>ON &lt; 2.0.0</td>
		</tr>
		<tr>
			<td>Playfield Screen width</td>
			<td>2560</td>
			<td>2560</td>
			<td>&nbsp;</td>
			<td>2560</td>
		</tr>
		<tr>
			<td>Playfield Screen height</td>
			<td>1440</td>
			<td>1440</td>
			<td>&nbsp;</td>
			<td>1440</td>
		</tr>
		<tr>
			<td>Backglass width</td>
			<td>1920 (*)</td>
			<td>1920</td>
			<td>Background width</td>
			<td>1920 (*)</td>
		</tr>
		<tr>
			<td>Backglass height</td>
			<td>880 (*)</td>
			<td>880</td>
			<td>Background height</td>
			<td>200 (*)</td>
		</tr>
		<tr>
			<td>Backglass Display Devicename</td>
			<td>2</td>
			<td>2</td>
			<td>&nbsp;</td>
			<td>2</td>
		</tr>
		<tr>
			<td>Backglass X position</td>
			<td>0 (*)</td>
			<td>0</td>
			<td>Background X position</td>
			<td>0 (*)</td>
		</tr>
		<tr>
			<td>Backglass Y position</td>
			<td>0 (*)</td>
			<td>0</td>
			<td>Background Y position</td>
			<td>200 (*)</td>
		</tr>
		<tr>
			<td>DMD width</td>
			<td>0</td>
			<td>0</td>
			<td>&nbsp;</td>
			<td>0</td>
		</tr>
		<tr>
			<td>DMD height</td>
			<td>0</td>
			<td>0</td>
			<td>&nbsp;</td>
			<td>0</td>
		</tr>
		<tr>
			<td>DMD X position</td>
			<td>0</td>
			<td>0</td>
			<td>&nbsp;</td>
			<td>0</td>
		</tr>
		<tr>
			<td>DMD Y position</td>
			<td>0</td>
			<td>0</td>
			<td>&nbsp;</td>
			<td>0</td>
		</tr>
		<tr>
			<td>Y-flip</td>
			<td>0</td>
			<td>0</td>
			<td>&nbsp;</td>
			<td>0</td>
		</tr>
		<tr>
			<td>Background not active</td>
			<td>0</td>
			<td>0</td>
			<td>Backglass X position</td>
			<td>0 (*)</td>
		</tr>
		<tr>
			<td>Background not active</td>
			<td>0</td>
			<td>200</td>
			<td>Backglass X position</td>
			<td>0 (*)</td>
		</tr>
		<tr>
			<td>Background not active</td>
			<td>0</td>
			<td>1920</td>
			<td>Backglass width</td>
			<td>1920 (*)</td>
		</tr>
		<tr>
			<td>Background not active</td>
			<td>0</td>
			<td>200</td>
			<td>Backglass height</td>
			<td>880 (*)</td>
		</tr>
		<tr>
			<td>Background not active</td>
			<td>&nbsp;</td>
			<td>C:\...</td>
			<td>Background picture file path</td>
			<td>C:\...</td>
		</tr>
	</tbody>
</table>

the values marked (*) has **switched position** to work as intended WHEN the background (small) button is active in the settings.
It took a while to grasp for me as well...

With 2.0.0 this is now solved by adding a line in the ScreenRes file starting with: `# V2` to mark the new version of the file format. 
This way the B2S BackglassServer knows that the values should stay as is, and if this line is missing, it is an old version of the file. 
For files with comments turned off, this line is added last, hoping it should not break anything in other tools (apart from the values not switched).

You can edit your screenres.txt with your favorite text editor or - you can use the included [B2SScreenResIdentifier.exe](B2SScreenResIdentifier). 

<img align="left" src="images/B2S_ScreenResIdentifierBackglass.png"/>

The B2SScreenResIdentifier does **not automatically** switch the values depending on any setting,
instead there is a button called "**<-> Background**" on the Backglass window, which switches the values (and moves the windows). 

When you activate the Background frame, **B2SScreenResIdentifier** defaults to use V2 file format, in case you do not want the new format, you will have to handle the value switch "manually" or by using the "**<-> Background**" button and then save the file.

<br /> 
<br /> 
<br /> 

### Backglass Display Devicename

The backglass _device name_ line in the ScreenRes file can contain a number which is the **Devicename screen number** as in `\\.\DISPLAY##` (## is your screen number). To find out the device name you can run [B2SScreenResIdentifier.exe](B2SScreenResIdentifier) and have a look:

![B2S_ScreenResIdentifierDMD](images/B2S_ScreenResIdentifierDMD.png)

Each of the forms in [B2S_ScreenResIdentifier.exe](B2S_ScreenResIdentifier) shows the device name as "Current screen".

In the same field you can choose to use `@####` (#### is the X position from the top left corner) or even `=#` where # is the screen index position counted from left to right. So for anyone following the introduction page [Read-this-first!!!](Read-this-first!!!#2-3-screen-users), setting the value to "=2" should mean the second screen from the left. 

This should be stable no matter what Windows decides to do with the device name at the next reboot. It should be pretty stable even if you change your playfield to a higher resolution...

What if you can change ALL your screenres files in one go? Well you can... 

![Notepad++ChangingAllScreenResAtOnce](images/Notepad++ChangingAllScreenResAtOnce.png)

Using [Notepad++](https://notepad-plus-plus.org/downloads/) and again a little <a href="https://en.wikipedia.org/wiki/Regular_expression" target="_blank">regular expressions</a> [magic](https://regex101.com/r/7DChwm/1). It is possible to replace all single "^2$" on a line to "=2" in all *.res files in a folder path.
