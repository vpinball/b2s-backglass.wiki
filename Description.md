<p align="center">
  <img src="images/B2SBackglassServerLogo.png" />
</p>


When a pinball table is run through Visual Pinball (VPX), the VBS script (included in the table) calls the **B2S server** via [Windows COM (Component Object Model)](https://en.wikipedia.org/wiki/Component_Object_Model). If the `B2SBackglassServer.dll` is correctly registered in the system as a COM component, it is automatically triggered and displays the backglass specifically made for the selected pinball table.

The backglass file (tablename.directb2s) is an XML file with images and instructions on when to display certain smaller images that simulate lamps behind the backglass. The trigger can come either from a pinball rom via VPinMame or directly from commands in the table VB script. 

You will find the **B2S Server** as well as tables and backglasses in the two main Visual Pinball resources in the universe: 

<img src="https://vpuniverse.com/themes/resources/monthly_2021_09/favicon.ico" width="36" height="36" />   [🌍vpuniverse.com](https://vpuniverse.com/files/category/41-b2s-install-support-files) 

<img src="https://www.vpforums.org/favicon.ico" width="32" height="32" />  [🌍VPForums.org](https://www.vpforums.org/index.php?app=downloads&showfile=12553)

Please **do not forget to like and review**..., what is important for content creators (tables, backglasses, DMD colorization?) **is as important for us** writing the tool-set

There are also plugins for the B2SBackglassServer that are used to create an even more immersive experience. The two most popular plugins are

<img src="https://www.nailbuster.com/wikipinup/lib/exe/fetch.php?media=wiki:logo.png" width="60" /> [🌍PinUP Player](https://www.nailbuster.com/wikipinup/doku.php) is used to control and trigger the playback of various types of media using so-called PuP Packs.

<img src="https://directoutput.github.io/DirectOutput/DirectOutputR2_Small.png" width="65" /> [🌍DOF (DirectOutput framework)](https://directoutput.github.io/DirectOutput) allows you to install additional hardware to add LED lights and even motors (think rumble & fans) to the pinball cabinet.