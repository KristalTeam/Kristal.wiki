# Making an Encounter
Encounters are what the game uses to create battles against enemies. They contain information about what enemies are present, what the environment is like (background, music, etc), and so on. Encounter files should go in `scripts/battle/encounters`.

Encounter files do not require a lot to function. However, due to the fact that calling functions is required for setting up an encounter properly, it cannot be made just through instantiating a class; instead, each encounter *extends* the Encounter class. (If you're unsure how to extend classes, the [Objects](Objects#creating-new-objects) page explains it.) A basic encounter looks something like this:

```lua
local EncounterName, super = Class(Encounter)

function EncounterName:init() -- does not take arguments
  -- needs to be the first line, otherwise values you set
  -- will be changed back to default by this
  super:init(self)

  self:addEnemy("enemyName", 500, 200)

  -- define the rest of the default variables (listed below)
end

-- remember to return the class at the end
return EncounterName
```

The following variables and functions can be used to set information for the encounter:

`text`: The message that first appears when you enter the battle.  
`background`: Whether the game draws the default background. True by default.  
`music`: File path for the encounter's music, relative to `assets/music`.  
`default_xactions`: Determines whether the battle has X-Actions enabled. True by default.  
`addEnemy(enemy, x, y)`: Adds an enemy to the battle at the x and y positions. `enemy` is a string referring to the file name of an enemy file (see [Enemies](Enemies) for more detail).  

Additionally, the following functions can be overridden (though it is not necessary to do so for an encounter to work):

`fetchEncounterText()`: Returns a string to set the encounter message as at the start of a turn. By default, this function randomly selects an enemy from the encounter and returns the result of their `fetchEncounterText()`.  
`selectWaves()`: Returns a table of wave instances. By default, this function inserts the result of each enemy's `selectWave()`, not allowing duplicates, and handles associating enemies with waves for `Wave:getAttackers()` to use later. See [Waves](Enemy-Attacks#waves) for more detail.  
`createSoul(x, y)`: Returns an instance of a Soul class, passing in `x` and `y`. Called at the beginning of each wave. See [Soul](Enemy-Attacks#soul) for details about how to use this to implement custom soul types.  

# `Game.battle` Functions
Beyond functions that the Encounter class has for itself, there are also variables and functions in the state `Game.battle`. These are generally used by encounters, enemies, and waves. These include:

`arena`: Refers to the Arena instance when it exists.  
`timer`: A timer from the [hump timer library](https://hump.readthedocs.io/en/latest/timer.html) included in Kristal, starting when the battle starts.  
`party`: A table of the party members in the battle.  
`enemies`: A table of the enemies in the battle.  
`soul`: Refers the the instance of the player during waves.  
`registerXAction()`: Adds an X-Action to a party member. Currently unimplemented.  
`finishAction(action)`: Marks an action as processed and moves on. If `action` is not specified, it will refer to the current action being processed.  
`checkSolidCollision(collider)`: Returns whether the collider is colliding with the arena. If true, it also returns the arena itself. See [Collision](Enemy-Attacks#collision) for more detail.  
`hurt(amount, element)`: Damages a random player. Currently half-implemented.  
`battleText(text, post_func)`: Sets the current message to the string `text`. `post_func` is an optional function that will be called after the text is proceeded.  
`setActText(text)`: Sets the current message to the string `text`, and automatically handles finishing the act.  
`infoText(text)`: Sets the current message to the string `text`. Messages created by this cannot be proceeded by the player, and will only proceed if other text is set.  
`swapSoul(soul)`: If there's a current instance of the player, swap its instance with the instance passed into the function. See [Soul](Enemy-Attacks#soul) for more detail.  