# Making an Actor
Actors are sets of data used to define basic information for characters. NPCs, enemies, and party members all use actors to define their animations and hitboxes.

All actor files should be located in `scripts/data/actors`. These files are .lua files that return a table with all information actors store. The following are fields that the table can contain:

`id`: The ID that other files use to refer to this actor.  
`width`, `height`: Refers to the size of the character's default sprite. Used to determine the actor's center. The actor's position is at the bottom center of the rectangle defined by these values.  
`hitbox`: A table containing 4 values, in the format of {x, y, width, height}. x and y are relative to the topleft of the `width` and `height` previously defined. The hitbox is used to check collision with other objects.  
`path`: The base path, relative to `assets/sprites`, that all sprite definitions use.  
`default`: The sprite path that the actor will start with when first created.  
`animations`: A table of animation definitions, containing IDs associated to information about how to play that animation. An example of a very basic animation table:
```lua
animations = {
  ["id"] = {"path", 0.1, true, next="id_2"}
}
```
The index for each animation is its ID, and animations can be played by referring to this ID. Some IDs are called directly by the game (see [Default Animations](Actors#default-animations) below). The first value of the table represents the path to the sprite for the animation, excluding numbers representing frames. For example, if you have `idle_1.png`, `idle_2.png`, and `idle_3.png`, you only need to refer to `idle` as the path, and it will automatically create an animation of these frames in order. The second value is the delay between frames, in seconds. Deltarune renders at 30fps by default, so a value of 1/15 for this is what's often used. The third value represents whether the animation loops or not. If not, it will remain on the final frame. You can also define extra information in the table with other indexes. It accepts the following definitions:
* `next`: A string that refers to a different animation ID; when the animation ends, the animation with this ID will play.  
* `duration`: Number of seconds that the animation will last if it loops.  
* `frames`: A table of numbers that allows you to override the automatic process of selecting frames in order.  
* `temp`: If true, then when the animation ends, it will go back to the animation that was playing previously.  
* `callback`: A function that will be called when the animation ends.  

Alternatively, the table for an ID can be a function instead, with the format `function(sprite, wait)`. This function will become a coroutine when the animation is called, passing in the Sprite class the animation is using, and a function called `wait(num)` that waits for the specified amount of seconds before continuing in the code. However, this is very complicated, and unnecessary for most practical use cases, so making animations with tables is the recommended approach.  
`offsets`: A table similar to `animations`, which defines how far offset a sprite is from the default sprite's position. Each index refers to an animation ID from `animations`, and the value is a table of 2 values, representing the x and y offset.

# Default Animations
Many IDs are used by Kristal when certain actions are done. They are optional, and the game will just not play an animation when trying to use a default ID that has not been specified. The following is a list of default IDs called by the game:

### For enemies
`hurt`: Used when the enemy is hit.  
`spared`: Used when the enemy is spareable.

### For party members
`battle/idle`: Idle animation when the player is in battle.  
`battle/attack`: Used when the player attacks an enemy.  
`battle/act`: Used when the player acts.  
`battle/spell`: Used when the player uses a spell.
`battle/item`: Used when the player uses an item.  
`battle/spare`: Used when the player attempts to spare an enemy.  
`battle/defend`: Used when the player defends.  
`battle/attack_ready`, `battle/act_ready`, `battle/spell_ready`, `battle/item_ready`, `battle/spare_ready`: Used when the player has selected the respective action, but has not yet performed it. (Note that there is no `battle/defend_ready`: the game just uses `battle/defend` immediately.)  
`battle/act_end`: Used after the player has acted, if their animation is currently `battle/act`.  
`battle/hurt`: Used when the player takes damage.  
`battle/defeat`: Used when the player has less than 0 hp.  
`battle/transition`: Used when the player first enters a battle, and is moving to their in-battle position.  
`battle/intro`: Used once the player reaches their position in-battle, or when the battle starts if the mod immediately loads into a battle.  
`battle/victory`: Used once the battle is won and the player is returning to the overworld.