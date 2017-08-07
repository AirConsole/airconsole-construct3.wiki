# Exporting

## Export

From Construct3, export your game as "Web (HTML5)". Do **not check** "Minify script" as this will fail to load on our servers!


## Post export

Construct3 doesn't yet let us include our API automatically. This should be fixed in the coming weeks as it was reported and got fixed already. For now, [Download AirConsole.bat](AirConsole.bat) and place it the exported game root folder, where you have the "index.html" file. Run the script and enjoy. It will rename the index into "screen.html" and add the API import to it.
