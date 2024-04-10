B2SRandom.cmd is a new small windows batch file which allows to randomize different backglasses before starting Visual Pinball.

To activate it, add the following line in the Popper Launch script or other frontends:

`CALL C:\vPinball\B2SServer\B2STools\B2SRandom.cmd "[GAMEFULLNAME]"`

If you start a table "table.vpx" in the folder "D:\vPinball\VisualPinball\Tables\" it will try to find
D:\vPinball\VisualPinball\Tables\table-#.directb2s where # is a number (1-9).

If it is found, the file D:\vPinball\VisualPinball\Tables\table-#.directb2s is copied over D:\vPinball\VisualPinball\Tables\table.directb2s