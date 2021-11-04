# File Structure

Files in Kristal mods need to follow a specific structure to be loaded properly. The following folders describe what kinds of files should go where.

`assets`: All sprites and sounds go in this folder. This folder is subdivided into `fonts`, `music`, `sounds`, and `sprites`. _All_ textures go inside `assets/sprites`, regardless of how they're used (with the exception of `preview.png`, which goes in the mod base).  
`scripts`: All code files go in this folder. This folder is subdivided into `battle`, `world`, `objects`, and `data`, which can have further subdivision. The rest of the wiki will detail where files go and how to use them.  

Additionally, some files go in the mod base:

`mod.json`: Contains data Kristal uses to load the mod.  
`mod.lua`: Defines global functions and variables used throughout the mod.  
`preview.png`: Optional image used on the mod loader screen, when hovering over the mod. Can be a series of images for an animation.  
`preview.lua`: Optional .lua file used on the mod loader screen, when hovering over the mod. See [the example preview](https://github.com/SylviBlossom/kristal/blob/main/mods/previewtest/preview.lua) for an example of what this could look like.  
`icon.png`: Optional image used for the icon of the mod on the mod loader screen. Can be a series of images for an animation.  

If neither `preview.png` or `preview.lua` are provided, the mod loader will display the usual background instead.

# mod.json

`mod.json` is the file that contains the data relevant to initially loading your mod. See [the example mod](https://github.com/SylviBlossom/kristal/blob/main/mods/example/mod.json) for an example of how to format it. The following fields are used by Kristal:

`name`: The name that appears in the mod loader to represent your mod. Defaults to the name of the folder if unspecified.  
`subtitle`: An optional short description of your mod that will display below the name.  
`map`: The name of the .lua file representing the first room of your mod. If you want to start in `scripts/world/maps/alley.lua`, for example, this field would be `alley`.  
`encounter`: The name of the .lua file representing an encounter. Overrides `map` if defined. Either this or `map` needs to be defined for a mod to load.  
`party`: An array of strings, containing a list of party members that your mod starts with. Each string refers to the ID of a party member (see [Party Members](Party-Members) for more detail.).  
`transition`: A boolean value that determines whether your mod will start with the Kris and Susie falling into the dark world. False by default.  
`hidden`: If true, the mod will not appear in the mod list.  