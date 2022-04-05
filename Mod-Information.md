# File Structure

Files in Kristal mods need to follow a specific structure to be loaded properly. The following folders describe what kinds of files should go where.

`assets`: All sprites and sounds go in this folder. This folder is subdivided into `fonts`, `music`, `sounds`, and `sprites`. _All_ textures go inside `assets/sprites`, regardless of how they're used (with the exception of `preview.png` and `icon.png`, which go in the mod base).  
`scripts`: All code files go in this folder. This folder is subdivided into `battle`, `world`, `objects`, and `data`, which can have further subdivision. The rest of the wiki will detail where files go and how to use them.  

Additionally, some files go in the mod base:

`mod.json`: Contains data Kristal uses to load the mod.  
`mod.lua`: Defines global functions and variables used throughout the mod.  
`preview.png`: Optional image used on the mod loader screen, when hovering over the mod. Can be a series of images for an animation.  
`preview.lua`: Optional .lua file used on the mod loader screen, when hovering over the mod. See [the example preview](https://github.com/SylviBlossom/kristal/blob/main/mods/previewtest/preview.lua) for an example of what this could look like.  
`icon.png`: Optional image used for the icon of the mod on the mod loader screen. Can be a series of images for an animation.  

If neither `preview.png` or `preview.lua` are provided, the mod loader will display the usual background instead.

# mod.json and mod.lua

`mod.json` is the file that contains the data relevant to initially loading your mod. See [the example mod](https://github.com/SylviBlossom/kristal/blob/main/mods/example/mod.json) for an example of how to format it. The following fields are used by Kristal:

`name`: The name that appears in the mod loader to represent your mod. Defaults to the name of the folder if unspecified.  
`subtitle`: An optional short description of your mod that will display below the name.  
`encounter`: The name of the .lua file representing an encounter. If defined, the mod will immediately start in that encounter. See [Encounters](Encounters) for more detail.  
`map`: The name of the .lua file representing the first room of your mod. If you want to start in `scripts/world/maps/alley.lua`, for example, this field would be `alley`. See [Overworld](Overworld) for more detail. Overrides `encounter` if defined.  
`party`: An array of strings, containing a list of party members that your mod starts with. Each string refers to the ID of a party member (see [Party Members](Party-Members) for more detail.).  
`maxFollowers`: The max allowed followers in the party for the mod.  
`inventory`: A dictionary defining arrays labeled `item`, `key`, `armor`, or `weapon`, with each array listing item IDs that the party should start with by default. See [Items](Items-and-Spells#types-of-items) for more detail.  
`chapter`: The chapter number of the mod. Used to change game behavior (eg. stats are changed, some sprites are different, etc).  
`transition`: A boolean value that determines whether your mod will start with the Kris and Susie falling into the dark world. False by default.  
`hidden`: If true, the mod will not appear in the mod list.  
`hardReset`: Forces LÖVE to restart upon reloading the mod.  

`mod.lua` is an optional file that will be run when the mod is loaded. It can define functions inside the global `Mod` class, which can be called later during specific Kristal functions. A basic mod.lua file looks something like this:

```lua
function Mod:init()
  print("mod loaded!")
  -- could set global variables here, or initialize hooks, or whatever you like
end
```

The following functions are functions that can be defined:

`init()`: Called before the mod loads.  
`postInit()`: Called after the mod loads.  
`save(data)`: Called when the game is saved. `data` is a table containing all [save data](Mod-Information#save-data) for the save.  
`load(data, index)`: Called when the game loads a save. `data` is a table containing all save data for the save, and `index` is the index of the file chosen, if the mod has save files; if it doesn't, then `index` will always be 1.  
`preUpdate(dt)`: Called every frame, before anything else updates. If this returns `true`, then nothing else will update.  
`postUpdate(dt)`: Called every frame, after everything else updates.  
`preDraw()`: Called every frame, before anything else draws. If this returns `true`, then nothing else will draw.  
`postDraw()`: Called every frame, after everything else draws.  
`onKeyPressed(key)`: Called every time a key is pressed.  
`onRegistered()`: Called after all mod scripts have been loaded. There are also several similar functions that get called when specific categories of scripts have finished loading; these are:
* `onRegisterObjects()`  
* `onRegisterActors()`  
* `onRegisterItems()`  
* `onRegisterSpells()`  
* `onRegisterEncounters()`  
* `onRegisterEnemies()`  
* `onRegisterWaves()`  
* `onRegisterBullets()`  
* `onRegisterCutscenes()`  
* `onRegisterMaps()`  

`loadObject(world, name, data)`: Called every time an overworld object loads. `world` refers to the current `Game.world` instance, `name` is the name of the object, and `data` is a table of the object's properties. Should return an object if it successfully loaded; otherwise, return `nil`. See [Events](World-Objects#Events) for more detail.  
`getActionButtons(battler, types)`: Called for each party member when the game retrieves the list of action buttons for the member for battle. `battler` is an instance of the PartyBattler, and `types` is a table of strings referring to the list of actions the battler would normally have. Returning a table of strings will cause the battler passed into the function to have the action buttons specified by the table (eg. returning `{"act", "defend"}` if `battler.chara.id` is `kris` will make it so Kris only has ACT and DEFEND buttons in battles). This is not necessary for basic action bars; see [Party Members](Party-Members) for more detail.  
`onFootstep(chara, num)`: Called each time a [character](World-Objects#characters) takes a step. `chara` refers to the Character instance that is stepping, and `num` is a number that alternates between 1 and 2 each step.  
`onTextSound(sound, node)`: Called during dialogue text for character node in the text string. `sound` is a string referring to the sound path for the [character](World-Objects#characters) that is currently talking, and `node` is the current node for the text (see [Text Object](Cutscenes#the-text-object) for more detail). If this function returns true, sound will not be played automatically, and must be played manually in the function; this can be used to override sound behavior for certain characters by returning true if `sound` is their sound path.  

# Save Data

Every mod keeps track of a play session in a save file. Kristal automatically saves and loads certain information, most of which are kept track of in the global `Game` class. The fields that the game saves and loads to `Game` are:

`chapter`: The chapter number of the mod.  
`name`: The name of the save file.  
`level`: The level of the save file.  
`playtime`: How long the mod has been played.  
`room_name`: The name of the room the save file starts in.  
`room_id`: The internal name of the room the save file starts in, used to load the room (see [Overworld](Overworld) for more detail).  
`gold`: The amount of gold on the save file.  
`xp`: The amount of experience on the save file. Unused by default.  
`level_up_count`: The amount of level ups needed for certain party members to get stat boosts from winning battles by fighting.  
`inventory`: A table of the save file's inventory. See [Inventory](Items-and-Spells#inventory) for more information.  
`flags`: A table of any extra information the mod wants to store.  

Additionally, the `Game` table has the following functions available related to save files:

`Game:setFlag(flag, value)`: Sets a save data flag to the specified value.  
`Game:getFlag(flag, default)`: Gets a save data flag's value, returning `default` if the flag doesn't exist.  
`Game:saveQuick(...)`: Creates a quick save that can be reloaded. `...` refers to the position the player will spawn at when the quick save is loaded, and can be used in 2 different ways:
* If `...` is a string, the player will spawn at a marker with the name specified. See [Overworld](Overworld) for more detail.  
* If `...` is either a table with 2 numbers, or a series of 2 numbers, the player will spawn at the coordinates specified, in pixels from the topleft of the room.  

`Game:loadQuick()`: Loads the most recent quicksave, or most recent save if there is no quicksave.

# `Game` Variables and Functions

The `Game` class also has variables and functions available that are separate from saving the game.

`stage`: An object that is responsible for being the highest parent object. This object is updated directly by the game, and is the parent of other important objects, such as `World` and `Battle`. See [Objects](Objects) for more detail.  
`world`: The current instance of the `World` object. Will never be nil, even when an encounter is happening. See [World](Overworld#gameworld-functions) for more detail.  
`battle`: The current instance of the `Battle` object. Will be nil if no encounter is happening. See [Battle](Encounters#gamebattle-functions) for more detail.  
`inventory`: The current instance of the `Inventory` object. See [Inventory](Items-and-Spells#inventory) for more detail.  
`music`: A globally active [Music](Asset-Management#sounds-and-music) instance.  
`lock_input`: If true, the player will not be able to control the overworld player.  
`started`: Determines whether the mod has started yet. Will be false during the initial transition if `transition` is true in mod.json.  

`gameOver(x, y)`: Creates a game over screen, with a heart sprite breaking at the specified coordinates.  
`encounter(encounter, transition, enemy)`: Starts an [encounter](Encounters). `encounter` can be either the ID of an encounter or an existing Encounter instance, `transition` is an optional boolean determining whether the game should transition into the encounter or start it immediately (defaulting to true), and `enemy` is an optional [EnemyBattler instance](Battlers-and-Enemy-Creation#creating-an-enemy) that will be moved to its starting position in the specified encounter.  
`addPartyMember(chara, index)`: Adds a [party member](Party-Members) to the current party. `chara` is either a string referring to a party member ID or a [Character instance](World-Objects#characters), and `index` is an optional number determining where in the party order the party member should be placed.  
`removePartyMember(chara)`: Removes the specified party member from the party. `chara` is either a string referring to a party member ID or a Character instance.  
`movePartyMember(chara, index)`: Moves the specified party member to the specified party position. `chara` is either a string referring to a party member ID or a Character instance, and `index` is a number determining where in the party order the party member should be placed.  
`getSoulPartyMember()`: Returns the party member with the highest `soul_priority` value. Used to determine which party member the Soul object should be associated with.

# Important Tips

Some facets of Kristal modding are incredibly important to understanding how to make a mod, but they may not be entirely intuitive to learn. **It is very important for modders to read this section to be able to understand both the documentation and the code itself.**

### Global Tables and Classes
The wiki will frequently denote global variables in paragraphs with code blocks, eg. `Object` or `Utils`. These global variables will likely refer to either a table, a [class](Utilities-and-Debugging#class), or an (extension of) [Object](Objects). These variables, unless otherwise specified, can be used globally within the code. Each type also has specific rules regarding how they can be used in code:
* Tables, such as `Utils` or `Assets`, exist mostly to organize functions or data in an easily accessible manner. To call functions for them, you call the function without passing in the table itself (eg. `Utils.round()`).  
* Classes, such as `Music` or `Encounter`, are simple classes that do not extend anything else. They do not contain any functions or variables other than the ones specified by the wiki (though sometimes the wiki will not document variables that are largely intended for internal Kristal use only). The variables themselves cannot be used to reference variables; instead, an instance needs to be created, through calling the variable as if it is a function (eg. `local mus = Music()`). This instance can then be used to call   
* Objects, such as `Sprite` or `Bullet`, are special classes containing many functions and variables that can be used. See [Objects](Objects) for more details.

Majority of Kristal's global variables are Objects; hence, it is strongly recommended to familiarize yourself with the [Objects](Objects) page, as it defines all relevant functions and variables.

### Consistency across Framerates
Kristal, unlike Deltarune, runs at an uncapped framerate; while Deltarune runs at a constant 30 FPS, Kristal can run at any FPS. In order to maintain consistency between framerates, Kristal implements a global `DTMULT` variable. This variable is updated every frame, and is equal to the difference of time between frames multiplied by 30. In other words, at 30 FPS, this value will be equal to 1; at 60 FPS, it will be equal to 0.5, etc. Multiplying changes of any values by `DTMULT` is necessary to ensure the change is consistent at any FPS.