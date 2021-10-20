# File Structure

Files in Kristal mods need to follow a specific structure to be loaded properly. The following folders describe what kinds of files should go where.

`assets`: All sprites and sounds go in this folder. This folder is subdivided into `fonts`, `music`, `sounds`, and `sprites`. _All_ textures go inside `assets/sprites`, regardless of how they're used (with the exception of `preview.png`, which goes in the mod base).  
`cutscenes`: .lua files used for dialog and cutscenes. See [Cutscenes](https://github.com/SylviBlossom/kristal/wiki/Cutscenes) for more detail.  
`events`: .lua files used for loading objects in the overworld. See [Objects](https://github.com/SylviBlossom/kristal/wiki/Objects) for more detail.  
`maps`: .lua files representing rooms in the overworld. See [Overworld](https://github.com/SylviBlossom/kristal/wiki/Overworld) for more detail.

Additionally, some files go in the mod base:

`mod.json`: Contains data Kristal uses to load the mod.  
`mod.lua`: Defines global functions and variables used throughout the mod.  
`preview.png`: Optional image used on the mod loader screen, when hovering over the mod.  
`preview.lua`: Optional .lua file used on the mod loader screen, when hovering over the mod. See [the example preview](https://github.com/SylviBlossom/kristal/blob/main/mods/previewtest/preview.lua) for an example of what this could look like.

If neither `preview.png` or `preview.lua` are provided, the mod loader will display the usual background instead.

# mod.json

`mod.json` is the file that contains the data relevant to initially loading your mod. See [the example mod](https://github.com/SylviBlossom/kristal/blob/main/mods/example/mod.json) for an example of how to format it. The following fields are used by Kristal:

`name`: The name that appears in the mod loader to represent your mod. Defaults to the name of the folder if unspecified.  
`map`: The name of the .lua file representing the first room of your mod. If you want to start in `YourMod/maps/alley.lua`, for example, this field would be `alley`.  
`party`: An array of strings, containing a list of party members that your mod starts with. Each string refers to the ID of a character (see [Characters](https://github.com/SylviBlossom/kristal/wiki/Characters) for more details.).  
`transition`: A boolean value that determines whether your mod will start with the Kris and Susie falling into the dark world. False by default.  
`hidden`: If true, the mod will not appear in the mod list.