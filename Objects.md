# Using Objects
Objects are the basic form of entity in Kristal. Everything in Kristal is an object: UI elements, characters, the overworld, bullets, _everything_. As such, understanding the basics of how they work is important to being able to use Kristal.

The essential properties of an object are its position, width and height, and parent. When an object is parented to another object, its position becomes relative to that object. All objects must be parented to something, otherwise the game will not recognize them. The highest object is called the stage, and it is what most essential objects are parented to.

## Variables
`x`, `y`: Position of the object, relative to its parent.  
`width`, `height`: Size of the object.  
`color`: Table of 3 numbers between 0 and 1, representing the RGB of the object's color (by default, it's {1, 1, 1}, which is white).  
`alpha`: Number between 0 and 1, representing the transparency of the object.  
`scale_x`, `scale_y`: Visual scale of the object. Does not affect width or height.  
`rotation`: Visual rotation of the object, in radians.  
`flip_x`, `flip_y`: Boolean variables that flip the visuals of the object horizontally and vertically. Always flips it around its center.  
`inherit_color`: Whether the object multiplies its own color by that of its parent.  
`origin_x`, `origin_y`: Number between 0 and 1, representing where the origin of the object is relative to its width and height. `0, 0` means its origin is the topleft of the object, `1, 1` means it's at the bottomright, and `0.5, 0.5` means the origin is centered.  
`scale_origin_x`, `scale_origin_y`, `rotation_origin_x`, `rotation_origin_y`: Same rules as `origin_x` and `origin_y`, affecting where scaling and rotation originates from.  
`cutout_left`, `cutout_top`, `cutout_right`, `cutout_bottom`: Determines a visual cut from the object if specified, in number of pixels. For example, if `cutout_top` is 5, then the object will have the top 5px of its sprite cut off.  
`layer`: Visual order the object is rendered in. The higher this number is, the later it will render (appearing in front of objects with lower layer values). Should not be changed directly, see `setLayer` below in [Functions](Objects#Functions).  
`collider`: Specifies how other objects collide with this object. See [Bullets](Waves) for more detail (to-do: link to Waves bullet subsection).  
`active`: Whether the object updates.  
`visible`: Whether the object renders.  
`parent`: The parent of the object. Should not be changed directly, see `addChild` and `removeChild` below in [Functions](Objects#Functions).  
`children`: A table of objects, if the object itself is a parent. Should not be changed directly, see `addChild` and `removeChild` below in [Functions](Objects#Functions).

## Functions
`move(x, y, speed)`: Moves the object x pixels horizontally and y pixels vertically, multiplied by `speed` if speed is provided.  
`collidesWith(other)`: Whether the object collides with the other object specified.  
`setPosition(x, y)`, `setSize(width, height)`, `setScale(x, y)`, `setColor(r, g, b, a)`, `setOrigin(x, y)`, `setScaleOrigin(x, y)`, `setRotationOrigin(x, y)`, `setCutout(left, top, right, bottom)`: Functions used to set multiple values at once.  
`getPosition()`, `getSize()`, `getScale()`, `getColor()`, `getOrigin()`, `getScaleOrigin()`, `getRotationOrigin()`, `getCutout()`: Functions used to get multiple values at once. Always returns each value individually, as opposed to a table of values (eg getColor() returns `r, g, b, a` as opposed to `{r,g,b}, a`).  
`setLayer(layer)`: Sets the layer of the object. Must be used instead of changing `layer` directly.  
`getLayer()`: Gets the layer of the object.  
`setScreenPos(x, y)`: Sets the object's position relative to the topleft of the screen.  
`getScreenPos()`: Gets the object's position relative to the topleft of the screen.  
`localToScreenPos(x, y)`: Gets the screen position of a point specified, relative to the object.  
`screenToLocalPos(x, y)`: Gets the position relative to the object of a point on the screen.  
`setRelativePos(other, x, y)`: Sets the position of the object x units horizontally and y units vertically from another object.  
`getRelativePos(other, x, y)`: Gets the position of the object x units horizontally and y units vertically from another object.  
`getStage()`: Gets the highest parent of the object. In other words, if the object's parent has its own parent, return `parent:getStage()` instead.  
`getDrawColor()`: Gets the color of the object, multiplied by its parent's color if `inherit_color` is true.  
`remove()`: Removes the object.  
`explode()`  
`addChild(child)`: Makes the object the parent of the specified child.  
`removeChild(child)`: Removes a child from an object.

# Creating New Objects
Kristal uses a class-based coding structure implementation in Lua, similar to languages like C#.