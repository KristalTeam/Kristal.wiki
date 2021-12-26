# Installing and Playing Mods
Mods can be installed in one of 2 places: inside the Kristal directory itself (at `kristal/mods`), or at the location where the game stores saves, either  `AppData/Roaming/LOVE/kristal/mods` or `AppData/Roaming/kristal/mods`, depending on whether the game is run as a .exe or through LOVE. The latter folder can be found by selecting "Open mods folder" on the main menu. To play a mod, download it and put its folder at one of those locations. You don't need to extract if it's a .zip.

Mods can optionally have save file compatibility. If a mod does not have this, then it automatically saves and loads to a single file for a mod. Save files are located at `AppData/roaming/LOVE/kristal/saves`.

# Game Options
You can change options either on the main menu, or in the overworld menu in any mod. The options available are as follows:

`Master Volume`: Sets the volume of the game.  
`Controls`: Takes you to the rebinding menu.  
`Fullscreen`: Toggles fullscreen for the game.  
`Auto-Run`: Whether the player automatically runs in the overworld.  

The following options are only available in the main menu:

`Skip Intro`: Disables the starting animation when Kristal launches.  
`Display FPS`: Toggles showing the FPS of the game.  
`Debug Hotkeys`: Enables shortcuts useful for testing and debugging mods. See [Debugging](Utilities-and-Debugging#debugging) for a list of shortcuts enabled by this feature.  