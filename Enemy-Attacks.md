# Waves
A wave is an attack that an enemy uses. Wave files are responsible for containing information about a wave and spawning the bullets and handling all behavior for the attack. Waves are made by extending the Wave class. Wave files should go in `scripts/battle/waves`.

A basic wave file looks something like this:

```lua
local WaveName, super = Class(Wave)

function WaveName:init()
  super:init(self)
  self.time = 5
end

function WaveName:onStart()
  -- do stuff here
end

return WaveName
```

As per most classes, waves need certain information to be defined in their `init()`, though waves in particular do not need much. Variables that can be set are:

`time`: How long the wave will last, in seconds. If it's set to -1, the wave will last forever.  
`arena_x`, `arena_y`: The initial position of the arena, relative to the topleft of the screen.  
`arena_width`, `arena_height`: The initial size of the arena if `arena_shape` is not defined.  
`arena_shape`: A table containing a list of tables with 2 values each, referring to the x and y position of each point of a polygon. For example, the default shape of the arena is `{{0, 0}, {142, 0}, {142, 142}, {0, 142}}`.

Waves also have the following variables and functions for usage:

`timer`: An instance of a [timer from the hump libraries](https://hump.readthedocs.io/en/latest/timer.html#).  
`bullets`: A table of all bullets added to the wave through `spawnBullet()`.  
`objects`: A table of all objects added to the wave through either `spawnBullet()` or `spawnSprite()`.  
`encounter`: Refers to the instance of the encounter for the battle. Gets defined after `init()`, and thus cannot be used within that function.  
`finished`: Whether the wave is finished or not. Can be set to true to manually end a wave.  
`setArenaPosition(x, y)`: Sets the position of the arena, relative to the topleft of the screen. Can be called in `init()` to set the initial position.  
`setArenaOffset(x, y)`: Moves the arena. If called in `init()`, it will set the initial position of the arena, relative to the default position.  
`setArenaSize(width, height)`: Sets the size of the arena. Can be called in `init()` to set the initial size.  
`setArenaShape(...)`: Sets the shape of the arena, taking in a series of tables with 2 values each. Can be called in `init()` to set the initial shape.  
`setSoulPosition(x, y)`: Sets the soul's position, relative to the topleft of the screen. Can be called in init to set the soul's starting position.  
`setSoulOffset(x, y)`: Moves the soul. If called in `init()`, it will set the soul's starting position, relative to the center of the arena.  
`spawnBullet(bullet, ...)`: Spawns a bullet parented to `Game.battle`. `bullet` can be either an existing instance of a Bullet class, a string referring to a bullet ID (see [Bullets](Enemy-Attacks#bullets) below), or a path to a sprite for the new bullet to use. If `bullet` refers to a bullet ID, `...` will be passed into the `init()` function for the new bullet class; if `bullet` refers to a sprite path, the first two arguments of `...` refer to the coordinates of the bullet, relative to the topleft of the creen. Returns the bullet if it succeeds in making one.  
`spawnBulletTo(parent, bullet, ...)`: Spawns a bullet and parents it to the specified object. Follows the same rules as `spawnBullet()`.  
`spawnSprite(texture, x, y, layer)`: Spawns a sprite parented to `Game.battle`. `texture` is the path to the sprite image, `x` and `y` are coordinates relative to the topleft of the screen, and `layer` is the layer of the sprite. Automatically sets the sprite's origin to 0.5, 0.5 (meaning its position refers to its center), and its scale to 2. If `layer` is not specified, it defaults to LAYERS.above_arena (see [Global Variables](Utilities-and-Debugging#global-variables) for a list of layer constants). Returns the sprite.  
`spawnSpriteTo(parent, texture, x, y, layer)`: Spawns a sprite and parents it to the specified object. Follows the same rules as `spawnSprite()`.  
`getAttackers()`: Returns a table of enemies that the attack belongs to.

Overriding functions is necessary for waves to work. It's important to note that Wave does not extend Object, which means it does not necessarily have any of the functions or variables that objects have. The following functions can be overridden:

`onStart()`: Called when the attack starts. Anything that needs to be set up at the beginning should be done here, **not in init()**.  
`onEnd()`: Called when the attack ends.  
`update(dt)`: Called every frame.  
`draw()`: Called every frame.

There are many, many valid ways to code a wave. To give some pointers, a few examples of how you could code a wave include:

* Using `self.timer`, create a repeating function that occurs every x seconds to spawn an instance of a bullet extension. An example of this is [the Vironeedle:onStart() function for Virovirokun](https://github.com/SylviBlossom/kristal/blob/main/mods/example/battles/waves/vironeedle.lua).
* Similar to above, use `self.timer` to create instances of the bullet class, and update the bullets in `update()`.
* Using `self.timer`, create a [coroutine](https://hump.readthedocs.io/en/latest/timer.html#Timer.script) that handles creating and moving bullets. Kristal implements extra functionality for the `wait(delay)` function: if `delay` is not provided, it will wait for a single frame.

# Arena
The arena refers to the box that the player is confined to during a wave. You can get the instance of the encounter's Arena by getting `Game.battle.arena`. The following variables and functions are available for usage during a wave:

`color`: Color of the arena border.  
`bg_color`: Color of the background of the arena.  
`x`, `y`: Refers to the center of the arena. May not be accurate when transformations occur, see `getCenter()` below.  
`left`, `right`: Refers to the horizontal position of the furthest points in each direction. May not be accurate when transformations occur, see `getLeft()` and `getRight()` below.  
`top`, `bottom`: Refers to the vertical position of the furthest points in each direction. May not be accurate when transformations occur, see `getTop()` and `getBottom()` below.  
`shape`: A table containing a list of tables with 2 values each, referring to the x and y position of each point of a polygon.  
`line_width`: A number referring to the thickness of the arena borders. If changed, you must call `setShape()` to update the arena.  
`mask`: An Object that masks its children to the arena. Its position is at the center of the arena.  
`collider`: The ColliderGroup used to check collision. Usually unnecessary to check, as `Game.battle:checkSolidCollision(collider)` exists.  

`getCenter()`: Returns x and y, properly accounting for transformations.  
`getLeft()`, `getRight()`, `getTop()`, `getBottom()`: Same as `left`, etc, but properly accounts for transformations.  
`getTopLeft()`, `getTopRight()`, `getBottomLeft()`, `getBottomRight()`: Returns x and y coordinates similarly to combining the above functions.  
`getBackgroundColor()`: Returns `bg_color`.  
`setSize(width, height)`: Changes the size of the arena if it's rectangular.  
`setShape(shape)`: Sets the shape of the arena to any polygon. `shape` is a table, containing a list of tables with 2 values each, referring to the x and y position of each point of the polygon.  
`setBackgroundColor(r, g, b, a)`: Sets `bg_color` to the color specified. `a` is an optional argument, defaulting to 1.  

If an object is parented to either `Game.battle.mask` or `Arena.mask`, then the object will only render inside the arena. The layer of both mask objects is equivalent to the arena's layer, and thus object layers will be relative to that.

# Bullets
Bullets are the most important part of any attack, and as such, they can be complicated to set up. This section will first address making a generic instance of the Bullet class, then go into making extensions of Bullet.

### Generic
Generic bullets should be spawned through `Wave:spawnBullet(sprite, x, y)`. These bullets automatically get added to `Wave.bullets`. The Bullet class has the following variables and functions:

`wave`: A reference to the current Wave class that is active. Only gets set if spawned through `spawnBullet()`.  
`speed`: The number of pixels the bullet will move per frame at 30fps. 0 by default. Automatically handled by `update()` if it is set to a value other than 0.  
`direction`: The direction, in radians, that the bullet will move if `speed` is not 0. Defaults to the `rotation` of the object.  
`tp`: The amount of TP the player gains from grazing the bullet.  
`time_bonus`: The number of frames, based on 30fps, that the wave's length will be reduced by when grazing the bullet. Apparently this is a mechanic in Deltarune.  
`damage`: Amount of damage the bullet does. If not provided, the game will calculate damage based on the enemy's `attack`.  
`inv_timer`: How long the player will be invulnerable after being hit by the bullet.  
`destroy_on_hit`: Whether the bullet will be removed when it collides with the player. True by default.  
`remove_offscreen`: Whether the bullet will be removed when it goes offscreen. True by default.  

`setSprite(texture, speed, loop, on_finished)`: Sets the sprite of the bullet. `texture` is the path to the image to use, `speed` is the time between frames if it's an animation, `loop` is whether the animation loops, and `on_finished` is a function that is called when the animation ends if it doesn't loop.  
`getDirection()`: Returns `direction` if it's defined, otherwise returns `rotation`.  
`isBullet(id)`: Returns whether the bullet either is the bullet with the specified ID, or extends it.

### Extensions
All files in `scripts/battle/bullets` will be loaded as bullet files. By default, each bullet's ID is its file path after that point (eg. `scripts/battle/bullets/sub/attack.lua` will have the ID `sub/attack`). You can change this ID by passing in an extra table to the `Class()` function, setting `id` to the string you'd prefer, though this is not necessary. A basic bullet file doing this looks something like this:

```lua
local BulletName, super = Class(Bullet, {id="bulletID"})

function BulletName:init(x, y)
  -- the original Bullet:init takes x and y as arguments,
  -- with an optional texture argument
  super:init(self, x, y)

  self:setHitbox(-8,-8,16,16)
end

return BulletName
```

When extending a bullet class, some extra functions are available for overriding:

`onCollide(soul)`: Called when the player collides with the bullet, regardless of invincibility frames. By default, calls `onDamage()` if the player does not have active invincibility frames, and removes the bullet if `destroy_on_hit` is true.  
`onDamage(soul)`: Called when the player collides with the bullet without invincibility frames. By default, damages the player and sets their invincibility frames.  

A reminder: Since global variables aren't created for bullet classes, you'll need to use the alternate extension method mentioned in the [extra notes for Objects](Objects#extra-notes) if you want to extend an existing extension of a bullet.

An important thing to note is that `wave` for bullets is set *after* initialization, and thus `init()` will not be able to reference it. If you need to refer to `wave` for setting up the bullet, you can override `onAdd()` (see [Objects](Objects#creating-new-objects) for more detail).

# Soul

The soul is the object that the player controls during waves. You can retrieve the current instance of the soul through `Game.battle.soul`. The soul itself is rather mundane; the only variables it has that are relevant to a coder (beyond the normal variables and functions that all [objects](Objects) have) are `speed`, which is the default speed it moves at, and `noclip`, which will allow the soul to ignore arena collision if set to true.

The primary reason a coder may need to know about souls is to create new soul modes. Unlike most objects that extend classes, new soul classes don't get their own folder; instead, soul extensions should go in `scripts/objects`, creating a global variable for them (see [Creating new objects](Objects#creating-new-objects) for more detail). When extending Soul, the following functions can be overridden:  

`doMovement()`: Called in update. Handles moving the player.  
`onCollide(bullet)`: Called when the player collides with a bullet. Handles calling the bullet's `onCollide()`.  

There are two primary ways to use a custom soul mode. The first is by overriding `Encounter:createSoul()` to set soul mode at the start of a wave (see [Encounters](Encounters) for more detail). The other is by calling `Game.battle:swapSoul()` with a new soul instance, if the player soul already exists. For example, if you have a custom soul mode at `scripts/objects/BlueSoul.lua`, you would call `Game.battle:swapSoul(BlueSoul())` to set the battle's soul mode to that.

# Collision
Kristal provides multiple Collider classes that can be used. All of these colliders can be used for the `collider` variable of Object, and can be created anywhere. The available Collider classes are:

`Hitbox(x, y, width, height, parent)`: Rectangular collision. x and y refer to the topleft of the rectangle.  
`CircleCollider(x, y, radius, parent)`: Circular collision. x and y refer to the center of the circle.  
`LineCollider(x1, y1, x2, y2, parent)`: Linear collision. x1, y1 and x2, y2 refer to the coordinates of the 2 points.  
`ColliderGroup(parent, colliders)`: A group of colliders. `colliders` is a table of other Collider instances.

Variables and functions that all colliders can use:

`collidable`: If set to false, the collider will not collide with anything.  
`collidesWith(other)`: Returns whether the collider is colliding with `other`. `other` can be either a Collider, or an Object with `collider` defined.  
`draw(r, g, b, a)`: Draws the bounds of the collider. Useful for debugging.