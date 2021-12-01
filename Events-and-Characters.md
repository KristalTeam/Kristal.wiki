# Events
Objects on the overworld are usually created as an extension of Event. They're created by the `objects` layer in maps: when a room loads, it will go through each shape on the object layer and attempt to load it. There are 3 different ways events can be loaded, and it attempts them in order (moving to the next method if one fails):  
1: If the mod has a `loadObject()` function that returns an object for the shape's name (see [mod.lua](Mod-Information#modjson-and-modlua) for more detail)  
2: If the mod has a .lua file with the same name as the shape in `scripts/world/events`  
3: If Kristal has a default object with the shape's name (eg. "savepoint" or "transition")  

The main method to create new events is to make a file for it in `scripts/world/events`. This file should extend Event (or one of its extensions, discussed below), taking in `x`, `y`, `width`, `height`, and `data` as arguments. `x` and `y`, `width` and `height` all correlate to their respective Object properties, and `data` refers to all of the properties that the shape has in the map file.

Events have some extra variables and functions that can be used to make overworld object creation more convenient. These are:

`solid`: If true, the event will be a solid to characters.  
`world`: A reference to the current World instance.  
`setFlag(flag, value)`: Sets a save data flag for the object to the specified value.  
`getFlag(flag, default)`: Gets a save data flag for the object, returning default if the flag doesn't exist.  

Additionally, there are several extensions to Event that exist for conveniently making several common object types for the overworld. The following is a list of these classes, along with what name to give the shape in the `objects` layer of the map to automatically load one of these events. Some events are only supported through placement in the `objects` layer, and will not work well with being called as a class directly in code; these classes are specified as such.

`Transition(data)` (`transition`): Creates a transition to another room. Should not be created through code. The shape needs to be a rectangle, and should define the following custom properties:
* `x`, `y` OR `marker`: The position the player should spawn at in the new room. If `x` and `y` are defined as numbers, it refers to the coordinates in pixels from the topleft of the room; if `marker` is defined as a string, it refers to the position defined by a marker with that name.  
* `map`: The name of the map to load.  

`Readable(x, y, width, height, text)` (`readable`): Creates a region that can be interacted with to start a text cutscene. When created through code, `text` should be a table of strings for dialogue. The shape needs to be a rectangle, and should define the following custom properties:
* `text` OR `text1`, `text2`, etc: Strings for dialogue. If a series is defined with `text1`, `text2`, etc, then the cutscene will have multiple textboxes, one for each string.  

`Script(data)` (`script`): Creates a region that starts a world cutscene, passing in the script object itself and the player that triggered it as arguments (see [Cutscenes](Cutscenes) for more detail). Should not be created through code. The shape needs to be a rectangle, and should define the following custom properties:
* `script`: The file path to the cutscene, relative to `scripts/world/cutscenes`. The file must return a function, as opposed to a table of functions.  

`InteractScript(data)` (`interactscript`): Creates an event that can be interacted with to start a world cutscene, passing in the script object itself, the player that triggered it, and the facing direction of the player as arguments. Should not be created through code. The shape needs to be a rectangle, and should define the following custom properties:
* `script`: The file path to the cutscene, relative to `scripts/world/cutscenes`. The file must return a function, as opposed to a table of functions.  

`NPC(actor, x, y, properties)` (`npc`): Creates an NPC. When created through code, `actor` should refer to the ID of the actor to use, `x` and `y` should refer to the NPC's position, and `properties` should be a table of data, matching properties that can be defined by the shape in the map. The shape should be either a point or a rectangle, and should define the following custom properties:
* `actor`: The ID of the actor to use.  
* `sprite` OR `animation`: If `sprite` is defined, the NPC's sprite will be set to path specified. Otherwise, if `animation` is defined, the NPC's sprite will be set to the animation with the ID specified, if the actor has it defined.  
* `facing`: An optional property, defining the initial facing direction of the NPC.  
* `solid`: An optional property, defining whether the NPC is solid.  
* `script` OR `text` OR `text1`, etc: Optional properties, defining cutscenes for the NPC. If `script` is defined, then interacting with the NPC will start a cutscene with the file path defined, relative to `scripts/world/cutscenes`, passing in the NPC itself, the player that triggered it, and the facing direction of the player as arguments. Otherwise, if `text` or a series of `text1`, `text2`, etc is defined, then interacting with the NPC will start a text cutscene.  

`ChaserEnemy(actor, x, y, properties)` (`enemy`): Creates an enemy that can be used to start an encounter. When created through code, `actor` should refer to the ID of the actor to use, `x` and `y` should refer to the NPC's position, and `properties` should be a table of data, matching properties that can be defined by the shape in the map. The shape should be either a point or a rectangle, and should define the following custom properties:
* `actor`: The ID of the actor to use.  
* `encounter`: The ID of the encounter that this enemy will start upon collision.  
* `path`: An optional property, referring to the name of the path shape the enemy will follow.  
* `speed`: If `path` is defined, this is a number referring to the speed that the enemy will move along the path.  
* `progress`: If `path` is defined, this is a number between 0 and 1 referring to the distance along the path the enemy is.  
* `chase`: An optional property, defining whether the enemy will chase the player when they see them.  
* `chasedist`: If `chase` is true, this is a number defining the distance (in pixels) that the enemy can see the player from (defaulting to 200).  
* `chasespeed`: If `chase` is true, this is a number defining the speed (in pixels per frame at 30fps) that the enemy will chase the player (defaulting to 9)

`TreasureChest(x, y, properties)` (`chest`): Creates a chest that can contain either money or an item. When created through code, `x` and `y` should refer to the chests' position, and `properties` should be a table of data, matching properties that can be defined by the shape in the map. The shape should be either a point or a rectangle, and should define the following custom properties:
* `item` OR `money`: If `item` is defined, then interacting with the chest will give an item with the matching ID to the party. Otherwise, if `money` is defined, then interacting with the chest will give that amount of gold to the party.  

`Outline(data)` (`outline`): Creates a region that will cause characters inside it to display an outline that displays over other objects. Should not be created through code. The shape must be a rectangle, and does not need any custom properties defined.  
`Silhouette(data)` (`silhouette`): Creates a region that will cause characters inside it to display a transparent silhouette that displays over other objects. Should not be created through code. The shape must be a rectangle, and does not need any custom properties defined.  
`Savepoint(data)` (`savepoint`): Creates a savepoint. Should not be created through code. The shape must be a rectangle, and does not need any custom properties defined.

# Characters

TO-DO

# Battle Areas

TO-DO