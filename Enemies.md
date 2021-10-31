# Creating an Enemy
Enemies are special actors that can be used to initiate encounters. The process for creating one is more complicated than making a party member. Making a party member is done by making an instance of a PartyMember class, but making an enemy is done by *extending* the EnemyBattler class. (If you're unsure how to extend classes, the [Objects](Objects#creating-new-objects) page explains it.) This is because enemies require a lot more information to be defined for them, like functions that need to be overridden. A basic enemy file looks something like this:

```lua
local EnemyName, super = Class(EnemyBattler)

function EnemyName:init() -- does not take arguments
  -- needs to be the first line, otherwise values you set
  -- will be changed back to default by this
  super:init(self)

  self.name = "Enemy Name"
  self:setCharacter("actorID")

  -- set the rest of default values here (listed below)
end

function EnemyName:onAct(battler, name)
  -- define act stuff (see Overridable Functions below)
  -- at the end, call super:onAct, which handles Check
  return super:onAct(self, battler, name)
end

-- remember to return the class at the end
return EnemyName
```

The following are fields that can be defined in the init function:

`name`: Name of the enemy that displays in menus.  
`max_health`: Maximum health the enemy can have.  
`health`: Amount of health the enemy starts with for battles.  
`attack`: Attack stat of the enemy. I don't know what it does.  
`defense`: Defense stat of the enemy. I don't know what this does either but I do think it's actually used.  
`reward`: How much money you get from the battle after winning, approximately.  
`waves`: A table of strings, each referring to a file name of a wave (see [Waves](Waves) for more detail).  
`check`: The message that displays when the enemy is checked.  
`text`: A table of strings, containing flavor text that the game randomly selects from.  
`low_health_text`: The message that displays when the enemy has low health.  

Additionally, functions that should be called in the init function are:

`setActor(id)`: Sets the actor for the enemy to use.  
`registerAct(name, description, party, tp)`: Adds an act that the player can use for the enemy. `name` is a mandatory argument, and is the name that will be displayed in the act menu, as well as what is passed into `onAct` (see [Overridable Functions](Enemies#overridable-functions) below). `description` is an optional string that displays when hovering over the act, briefly describing it. `party` is a table of IDs that refer to party members; if defined, the listed party members will be included in the act. `tp` is the TP cost of the act, defaulting to 0 if undefined.  
`registerShortAct(name, description, party, tp)`: Same as `registerAct()`, but for short actions. Short actions all occur at the same time, instead of giving each act their own message.  

# Overridable Functions
Due to the complexity of battles, enemies have several functions that they can override to define behavior. Many of these functions contain overlap in variable names: `battler` is the party member that is performing the action, and `name` is the name of the action. Note that `battler` refers to the instance of a *PartyBattler* class, and not the PartyMember; to get the PartyMember instance, you use `battler.chara`, and to get the name of the PartyBattler, you can check `battler.chara.id`.

Functions that can be overridden include:

`onActStart(battler, name)`: Called for each act immediately after each party member has selected their action, but before any acts are actually processed. Used for changing party member sprites.  
`onAct(battler, name)`: Called when the game processes an act. Enemy responses to acts, such as adding mercy (see [Misc. Functions](Enemies#misc-functions-and-variables) below), should be done here. Returning a string will set the message box to that text, and proceed to the next action. Returning nil causes the game to wait until `Game.battle:finishAction()` is called manually.  
`onShortAct(battler, name)`: If an act is a short act, this will be called instead of `onAct()`, then immediately be called again for any other short acts. Other than that, it functions the same as `onAct()`. The returned text will be combined, separated by newlines.  
`onCheck(battler)`: Called when the enemy is checked.  
`onSpareable()`: Called when the enemy reaches 100% mercy.  
`onMercy()`: Called when a party member attempts to spare the enemy. Returns true if the enemy is successfully spared, and false otherwise. By default, this function calls `spare()` if `mercy` is at 100; otherwise, it calls `addMercy(20)`.
`getXAction(battler)`: Returns the name of what the X-Action is for a specific party member. By default, the function returns `"Standard"`. It is not necessary to override this to use X-Actions: you can simply check if the act name is `"Standard"` in `onAct()` or `onShortAct()`.  
`isXActionShort(battler)`: Returns a boolean defining whether a specific party member's X-Action is considered a short act or a normal act. By default, it returns true.  
`fetchEncounterText()`: Returns a message for the encounter to use. By default, if their current health is less than 1/3rd of their max health, it returns the enemy's `low_health_text`, and otherwise, it returns a randomly selected message from the enemy's `text` table.  
`selectWave()`: Returns the name of a file for a wave. By default, it returns a randomly selected name from the enemy's `waves` table.  

# Misc. Functions and Variables
Enemies also have miscellaneous other functions and variables that can be used during battle. Acts will generally need to use these to function. These include:

`tired`: A boolean that states whether the enemy is tired or not.  
`mercy`: A number between 0 and 100 that determines how close the enemy is to being spared. Generally, you should not set this directly; instead, use `addMercy()`.  

`addMercy(amount)`: Handles changing `mercy` for the enemy.  
`spare()`: Spares the enemy (regardless of current `mercy` amount).  
`hurt(amount, battler)`: Damages the enemy.  