

If you want to find out which backglass files has a grill defined inside:

with the use of powershell:

`   Get-ChildItem -Filter *.directb2s -Recurse |Select-String -Pattern '^  <GrillHeight Value="[0-9]{3}"'`