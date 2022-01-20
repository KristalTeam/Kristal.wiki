*Relevant files: [partymember.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/game/scripts/partymember.lua)*

### _Before reading this page, it is recommended to read [Actors](Actors) first._

# Creating a Party Member
Party members are special actors that define information for each member of the player's team. They do a lot more than actors do by default, and as such, making one is slightly more complicated than making an actor. Party members are made through making an instance of the PartyMember class.

All party member files should be located in `scripts/data/party`. These files are similar in structure to actor files, but you return a PartyMember class instance instead of a table. The `init` function for PartyMember takes a single table as an argument, with that table containing all of the important information for the unique party member. You can use Lua's syntax `Function{...}` to make this simple:
```lua
return PartyMember{
  ...
}
```
Some values for party members get saved to the save file, and can be updated through gameplay. These fields will be specified.

The following are fields that the table can contain:

`id`: The ID that other files use to refer to this party member.  
`name`: The string Kristal uses when displaying the name of this party member.  
`actor`: The ID of the actor file this party member should use.  
`lw_actor`: The ID of the actor that the party member will use in light world areas.  
`level`: The current level of the player. Saved to the save file.  
`title`: Used by the overworld menu to describe the party member. Saved to the save file.  
`soul_priority`: A number indicating which character the soul will originate from when it animates. The party member with the highest number will be the character the soul originates from.  
`has_act`, `has_spells`: Booleans that represent whether the party member can act or use spells.  
`xact_name`: The name of the default X-Action displayed in battles for the party member.  
`spells`: A table of strings, each referring to a spell ID (see [Spells](Items-and-Spells#defining-a-spell) for more detail). Saved to the save file.  
`stats`: A table representing the base stats for the party member. Contains the fields `health`, `attack`, `defense`, and `magic`. Saved to the save file.  
`health`: The current health of the party member. Saved to the save file.  
`equipped`: A table representing the default equipment the party member starts with. Contains `weapon`, a string referring to a weapon ID, and `armor`, a table of IDs of armor. (See [Items](Items-and-Spells#types-of-items) for more detail.) Saved to the save file.  
`color`: Color used by the action bar and HP bar in battles.  
`dmg_color`: Color used for the numbers when attacking enemies.  
`attack_bar_color`: Color used by the target bar that appears for determining damage to an enemy.  
`attack_box_color`: Color used by the attack box that appears for determining damage to an enemy.  
`xact_color`: Color of the X-Action name.  
`menu_icon`: Path to the sprite used to represent the party member in the Equip / Power overworld menus.  
`head_icons`: Path to the sprite used as the icon in battle UI.  
`name_sprite`: Path to the sprite used for the name of the party member in battle UI.  
`weapon_icon`: Path to the sprite used for the weapon type for this party member.  
`attack_sprite`: The path to the sprite used when the party member attacks.  
`attack_sound`: The path to the sound effect used when the party member attacks.  
`attack_pitch`: The [pitch](https://love2d.org/wiki/Source:setPitch) of the sound effect used when the party member attacks.  
`battle_offset`: An optional table of 2 values, indicating the x and y offset the party member will have when in battles.  
`head_icon_offset`: An optional table of 2 values, indicating the offset the head icon used in battles will have.  
`menu_icon_offset`: An optional table of 2 values, indicating the offset the menu icon used in the overworld menu will have.  
`gameover_message`: An optional string or table of strings, referring to dialogue that will be displayed in the game over screen. Dialogue is randomly selected from a party member with `gameover_message` defined, if the party member is not the member with the highest soul priority.  
`flags`: A table of any arbitrary fields, used for storing extra data about the party member for gameplay. Should not be referenced directly, see `setFlag()` and `getFlag()` below. Saved to the save file.

Additionally, when creating a PartyMember in this way, you can save the instance as a local variable. This allows you to change the variable before returning it, which results in the ability to override PartyMember functions. An example of this would be:

```lua
local party = PartyMember{...}

function party:onLevelUp(level)
  print("leveled up to "..level.."!")
end

return party
```

Functions that can be overridden for PartyMembers include:

`getTitle()`: Returns the title used in the overworld menu. By default, returns `level` + `title`.  
`getGameOverMessage()`: Returns dialogue used for the game over screen. By default, returns `gameover_message`.  
`onAttackHit(enemy, damage)`: Called when the party member damages an enemy. `enemy` refers to the [EnemyBattler](Battlers-and-Enemy-Creation#creating-an-enemy) that was damaged, and `damage` is the amount of damage dealt.  
`onLevelUp(level)`: Called when the party member levels up. `level` is the new level they are at.  
`onPowerSelect(menu)`: Called when the party member's Power menu is hovered over in the overworld menu. `menu` is the current Menu instance.  
`onPowerDeselect(menu)`: Called when the party member's Power menu stops being hovered over in the overworld menu. `menu` is the current Menu instance.  
`drawPowerStat(index, x, y, menu)`: Called every frame for each stat in the party member's Power menu. `index` refers to the index of the stat, `x` and `y` refer to the position of the text, and `menu` is the current Menu instance.  

# Using Functions
Party members are used by `Game.party`, which is a table referring to a list of the current party members. Other objects can also have a variable that refers to their personal PartyMember instance, as a method of storing data about themself. [PartyBattlers](Battlers-and-Enemy-Creation#partybattlers-and-enemybattlers) have a `chara` variable that refers to their PartyMember instance. Overworld [characters](World-Objects#characters) don't currently have a way to access their PartyMember; this will be implemented in the future.

By referencing a PartyMember, you can access all of the information defined above. You can also call functions for the PartyMember:

`heal(amount, playsound)`: Heals the party member. If `playsound` is not false, the heal sound effect will play.  
`increaseStat(stat, amount, max)`: Increases the specified stat by the specified amount, not allowing it to exceed `max` if defined.  
`getEquipment()`: Returns a table of the currently equipped weapons and armors, in that order.  
`getWeapon()`: Returns the currently equipped weapon, if the party member has one.  
`getArmor(index)`: Returns the armor equipped at the specified index, if it exists.  
`getEquipmentBonus(stat)`: Returns the summed equipment bonus based on all equipment for the specified stat.  
`getStats()`: Returns a table of stat names and their values, accounting for equipment bonuses.  
`getStat(stat, default)`: Returns the stat value for the specified stat, accounting for equipment bonuses. If `default` is defined, it will return that if the player does not have the specified stat.  
`setFlag(flag, value)`: Sets a save data flag for the party member to the specified value.  
`addFlag(flag, amount)`: Adds to the value stored to the specific flag.  
`getFlag(flag, default)`: Gets a save data flag for the party member, returning `default` if the flag doesn't exist.  