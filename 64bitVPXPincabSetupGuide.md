###64bit VPX Pincab Setup Guide###

13 March 2023


This guide assumes you:

- Already have Visual Pinball X installed on your machine using Baller Installer or some other method
- Want to have the ability to run multiple version of VPX, 32bit and 64bit with VPinPAME, B2SServer, and DOF

Note 1, currently PupPlayer only works within a 64bit environment if there is no ROM being used.

Note 2, if you plan to update DOF to work in 64bit, make sure it is properly working in 32bit first.

Note 3, if you are nervous about messing something up, please back up your visual pinball folders before you start.

**Step 0: Backup**

Make a backup of your files!


**Step 1: Get the latest versions of VPX**

Go to GitHub to download the latest versions of VPX (or whatever version you want). You may need an account to get full access to the downloads:

- <https://github.com/vpinball/vpinball/releases>
- Download the zip files for the version you want
- Extract the files and give the executable files distinct names like VPinballX-x86.exe and VPinballX-x64.exe. Copy and paste over your existing \Visual Pinball folder


**Step 2: Install the latest version of VPinMAME**

- <https://github.com/vpinball/pinmame/releases>
- Download the latest release zip file. Extract into your preexisting VPinMAME folder in your \Visual Pinball\VPinMAME folder. This ensures you keep all your other settings and files.

At the time of writing this document, it’s recommended that you also upgrade to a newer beta which fixes a major bug with running Capcom tables in 64bit.

- <https://github.com/vpinball/pinmame/releases/tag/v3.6-358-0cfcfd2>
- Download the following:
  - VPinMAME-sc-3.6-358-0cfcfd2-win-x64.zip
  - VPinMAME-sc-3.6-358-0cfcfd2-win-x86.zip
- From the x86 download, copy and paste VPinMAME.dll and Setup.exe into the new VPinMAME folder. Overwrite existing files
- From the x64 download, copy and paste VPinMAME64.dll and Setup64.exe into the new VPinMAME folder. Overwrite existing files

Now we must set up VPinMAME

- Go into the new VPinMAME folder. Run Setup.exe
- Click the **Install** button. Say OK
- Click **Quit**
- Now Run Setup64.exe and do all the same steps as above

Note, follow this same process with VPinSPA. However the executable name is InstallVPinSPA.exe. Also note that VPinSPA currently only works with 32bit VPX.


**Step 3: Upgrade/Install Freezy 2.0**

The newest version of Freezy now has better support for 64bit VPinMAME and should be upgraded/installed while going through this process.

- Download both dmdext-v2.0.0-x64.zip and dmdext-v2.0.0-x86.zip from <https://github.com/freezy/dmd-extensions/releases/tag/v2.0.0>
- Follow the instructions here <https://www.nailbuster.com/wikipinup/doku.php?id=upgrade_freezy> 
  - Basically you will want to copy these files from the x86 zip into your VPinMame folder
  - And copy the the DMDDevice64.dll file from the x64 bit zip into the VPinMame folder
  - After this has been completed complete the instructions after the  **INSTALLATION NOTES AND CHANGES:** section on this page <https://www.nailbuster.com/wikipinup/doku.php?id=upgrade_freezy>

**Step 4: Install FlexDMD**

If you have not already installed FlexDMD, it is not necessary, but it is recommended. Follow the instructions provided on GitHub:

- <https://github.com/vbousquet/flexdmd>
- Be careful to consider the changes made to FlexDMD.log.config in the last step of the installing Freezy 2.0 above

FlexDMD has received quite a lot of fixes and improvements during the last 2 years. Use FlexDMD 1.9 for a clean x64 setup. The beta is available here:

- <https://github.com/vbousquet/flexdmd/actions/runs/4332019741>

If you already have Flex DMD installed, you just need to re-register it from the new VPinMAME folder:

- Go to the new VPinMAME folder and run FlexDMDUI.exe 
- Click **Select Install Folder…** and go to the new path
- Click the **Register** button(s)


**Step 5: Install the B2S Server**

Now let’s update and install B2SServer:

- <https://github.com/vpinball/b2s-backglass/releases/tag/v2.0.0>
- Download the x86 and x64 release versions
- Extract the files to separate folders and name them accordingly. Place the folders in your main virtual pinball folder. For example,\B2SBackglassServer-x86  and  \B2SBackglassServer-x64
- Go into the new x86 folder and run B2SBackglassServerRegisterApp.exe 
  - When it asks if you you really want to re-register, say yes
  - Also allow it to register the new context menu stuff
- Do the same thing in the new x64 folder
- Now go into your \Visual Pinball\Tables folder and copy the ScreenRes.txt file. Paste it into each of the new B2SBackglassServer folders (replace the existing file). 
- Delete the  ScreenRes.txt file from your \Visual Pinball\Tables folder. 
- Go back into the \Visual Pinball folder and copy & paste the \Plugins subfolder and paste a copy into the following folders:
  - \B2SBackglassServer-x86\Plugins
  - \B2SBackglassServer-x86\Plugins64
  - \B2SBackglassServer-x64\Plugins
  - \B2SBackglassServer-x64\Plugins64
- Delete the  \Plugins folder from your \Visual Pinball\Tables folder. 
- Now you can delete all the following files from your \Visual Pinball\Tables folder (but don’t delete the xml file)


**Step 6: Install DirectOutput Framework**

Before setting up DOF to work in the 64bit environment, it should be working properly in the 32bit (x86) environment. All the required info is located here:

- <http://mjrnet.org/pinscape/dll-updates.html>
- It’s a good idea to rename the DirectOutput folder to indicate it is for x86.For example, \DirectOutput-x86
- Then go into \B2SBackglassServer-x86\plugins and right click on the DirectOutput shortcut and open the Properties window. Update the **Target** path to point to the newly named folder  (\DirectOutput-x86 )
- Check that DOF still works within 32bit:
  - Run VPX in 32bit and open a table that has an associated backglass file. 
  - Right click on the backglass once it is opened and make sure the **Activate Plugins** checkbox is checked. 
  - Ensure the **Plugin settings** button is not grayed out. Click on it.
  - A new dialog box should open showing the DirectOutput plugin is Active and there are no Exceptions shown.

To get DOF working in the 64bit environment, you will have to download the x64 build provided here:

- <https://drive.google.com/file/d/1TxZQgOaUMrsacdCqmPS4khajwSrRpdnn/view?usp=share_link>
- Then you can follow the Manual DOF Setup section described here: <http://mjrnet.org/pinscape/BuildGuideV2/BuildGuide.php?sid=DOF>
- In a nutshell (and slightly modified for our purposes), that section asks you to:
  - Unzip the files and unblock the executables. Place the contents in a new folder. For example, \DirectOutput-x64
  - Then go into \B2SBackglassServer-x64\Plugins64 and right click on the DirectOutput shortcut and open the Properties window. Update the **Target** path to point to the newly named folder ( \DirectOutput-x64 )
  - Copy the new shortcut into \B2SBackglassServer-x86\Plugins64
  - Run VPX in 64bit and open a table that has an associated backglass file. 
  - Right click on the backglass once it is opened and make sure the **Activate Plugins** checkbox is checked. 
  - Click **Save settings** and exit VPX.
  - Reopen VPX, and rerun the table. 
  - Right click on backglass to ensure the **Plugin settings** button is not grayed out. Click on it.
  - A new dialog box should open showing the DirectOutput plugin is Active and there are no Exceptions shown.
- Once you have reached this point successfully, it is time to copy over your DOF config files
  - Copy and paste all the files from \DirectOutput-x86\Config into \DirectOutput-x64\Config
  - If you use MX LEDs, you will need to update the paths defined in your GlobalConfig\_B2SServer.xml and GlobalConfig.xml files, specifically the path defined in the <CabinetConfigFilePattern> tag.
- Go into \DirectOutput-x86 into and run RegisterDirectOutputComObject.exe. Press OK
- Check that DOF works within 64bit and 32bit






