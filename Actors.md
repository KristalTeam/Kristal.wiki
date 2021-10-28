# Making an Actor
Actors are used to define basic information for characters. NPCs, enemies, and party members all use actor files to define their animations and hitboxes.

All actor files should be located in `YourMod/actors`. These files are .lua files that return a table with all information actors need. The following are fields that the table can contain:

`id`: The ID that other files use to refer to this actor.  
`width`, `height`: Refers to the size of the character's default sprite. Used to determine the actor's center. The actor's position is at the bottom center of the rectangle defined by these values.  
`hitbox`: A table containing 4 values, in the format of {x, y, width, height}. x and y are relative to the topleft of the `width` and `height` previously defined. The hitbox is used to check collision with other objects.  
`path`: The base path, relative to `YourMod/assets/sprites`, that all sprite definitions use.  
`default`: The sprite path or animation ID that the actor will start with when first created.  
`animations`: A table of animation definitions, containing IDs associated to information about how to play that animation. An example of a very basic animation table:
```lua
animations = {
  ["id"] = {"path", 0.1, true, next="id_2"}
}
```
The index for each animation is its ID, and animations can be played by referring to this ID. Some IDs are called directly by the game (see Default Animations below). The first value of the table represents the path to the sprite for the animation, excluding numbers representing frames. For example, if you have `idle_1.png`, `idle_2.png`, and `idle_3.png`, you only need to refer to `idle` as the path, and it will automatically create an animation of these frames in order. The second value is the delay between frames, in seconds. Deltarune renders at 30fps by default, so a value of 1/15 for this is what's often used. The third value represents whether the animation loops or not. If not, it will remain on the final frame. You can also define extra information in the table with other indexes. It accepts the following definitions:
* `next`: A string that refers to a different animation ID; when the animation ends, the animation with this ID will play.  
* `duration`: Number of seconds that the animation will last if it loops.  
* `frames`: A table of numbers that allows you to override the automatic process of selecting frames in order.  
* `temp`: If true, then when the animation ends, it will go back to the animation that was playing previously.  
* `callback`: A function that will be called when the animation ends.  

Alternatively, this table can be a function instead, via defining `animations(sprite, wait)`. This function will get called when a new animation is played, passing in the animation ID, and a function called `wait(num)` that waits for the specified amount of seconds before continuing in the code. However, this is very complicated, and unnecessary for most practical use cases, so making `animations` a table is the recommended approach.  
`offsets`: A table similar to `animations`, which defines how far offset a sprite is from the default sprite's position. Each index refers to an animation ID from `animations`, and the value is a table of 2 values, representing the x and y offset.