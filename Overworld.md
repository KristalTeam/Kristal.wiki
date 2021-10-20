# Making rooms

Kristal uses the tool [Tiled](https://www.mapeditor.org/) for making rooms for the overworld. They have [in-depth docs](https://doc.mapeditor.org/en/stable/) describing how to use them. For making a new room for usage in Kristal:

## Step 1: New Map and New Tileset
In Tiled, go to File -> New -> New Map (Ctrl+N), and create a new map with the room width and height that you want (though this can be easily adjusted later, through Map -> Resize Map). The minimum recommended room size is 16x12, which fills exactly 1 screen. Make sure to change Tile Size to be 40px by 40px, as this is the standard tile size for Deltarune.

![](https://raw.githubusercontent.com/SylviBlossom/kristal/main/docs/overworld/tiled_map_settings.png)

Once this is done, you'll need to either create a new tileset or use an existing one. You can create a new tileset through File -> New -> New Tileset. Make Tile Width and Tile Height 40, and make sure `Embed in map` is disabled. If you're using a tileset directly from Deltarune, you'll also need to change the Margin and Spacing to match the following image. Custom tileset images should go in `YourMod/assets/sprites`.

![](https://raw.githubusercontent.com/SylviBlossom/kristal/main/docs/overworld/tiled_tileset_settings.png)

After clicking Save As, it will prompt you to save your tileset. It doesn't matter where you save it to. When making future rooms, instead of making a new tileset, you can use tilesets you've already made by going to Map -> Add External Tileset. You can have multiple tilesets for one room by repeating the above process for making or adding a tileset. 

## Step 2: Room Layout
Using the tileset(s) made before, construct the room however you like. The Stamp Brush tool (B) is the recommended tool to use for painting tiles.

## Step 3: Collision
Go to the Layers tab (if it's not visible, enable it in View -> Views and Toolbars -> Layers), and click the New Layer button. Select Object Layer, and name this layer `collision` (case-sensitive). This is the layer you will define where walls are.

![](https://raw.githubusercontent.com/SylviBlossom/kristal/main/docs/overworld/tiled_layer_collision.png)

On this layer, select the Insert Rectangle tool (R), and place rectangles where the player should collide with walls. Hold Ctrl to snap the tool to the grid to assist doing this, or Ctrl+Shift to snap to 1/4th grid. Additionally, if you want to use slopes, you can use the Insert Polygon tool (P).

## Step 4: Markers
Create another Object Layer, and name this one `markers`. This layer will be used to indicate entrances to rooms, as well as the start position if you spawn in the room, or load the room from a save.

For each position you want to indicate, select either the Insert Rectangle tool (R) or the Insert Point tool (I). If the position is a rectangle, the position will be the center of the rectangle; otherwise, it'll be placed at the point.

The spawn point object used to indicate the starting position of the room when loaded via entering the mod or from loading a save must be called `spawn`. To give an object a name, select the object (it is automatically selected when you first place it), go to the Properties tab (if it's not visible, enable it in View -> Views and Toolbars -> Properties), and change `Name` to be what you want. All markers other than this initial spawn point (eg. points indicating where you enter a room when transitioning into it) can be named whatever you like; the name will be referenced later in a transition object (to-do: link to transitions section).

## Step 5: Objects
Create a new Object Layer called `objects`. This layer is where all NPCs, items, interactable objects, events, and transitions go; basically everything that the player has a special interaction with (excluding encounters (to-do: link to encounters section)). Its placement follows similar rules to markers, where either rectangles or points are valid; however, some objects, such as transitions, need to be rectangles.

When a room loads objects, it will attempt 3 different methods, in order (moving on to the next method if one fails):
1: If the mod has a LoadObject function and it successfully loads an object with that name
2: If the mod has a .lua file with the same name as the object in `YourMod/events`
3: If Kristal has a default object with that name (eg. "savepoint" or "transition")

Objects can have custom data attached to them, via editing its Custom Properties. To add a custom property to an object, right click in the Custom Properties section of the Properties tab, and click Add Property. Some objects, such as transitions, need data passed into them to function.

## Step 5a: Transitions
To make a transition to another room, make an object in the `objects` layer (make sure you make it using the Insert Rectangle tool (R)), and name it `transition`. In its Custom Properties, add the following properties:

`map`: the name of the map file to load.

`marker`: the name of the marker in the new room, indicating where you spawn in the room from this transition.
OR
`x` and `y`: the pixel coordinates from the topleft of the screen, indicating where you spawn in the room from this transition.

## Step 6: Exporting
Before exporting, make sure you have the Embed Tilesets export option enabled (Edit -> Preferences -> General -> Export Options -> Embed Tilesets to check).

![](https://raw.githubusercontent.com/SylviBlossom/kristal/main/docs/overworld/tiled_export_settings.png)

Once your room is finished, you can export it for usage in Kristal. Go to File -> Export As, and export the file as a .lua file to `YourMod/maps`. After you've done this once, you can then do File -> Export (Ctrl+E) to export the map without having to specify the location.

# Using rooms in your mod

In your mod's [mod.json](https://github.com/SylviBlossom/kristal/wiki/Basic-Setup#modjson) file, you can indicate the room your mod starts in by setting `map` to be the name of the .lua file for the room.