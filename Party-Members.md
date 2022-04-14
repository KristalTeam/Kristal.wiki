*Relevant files: [partymember.lua](https://github.com/KristalTeam/Kristal/blob/main/src/engine/game/common/data/partymember.lua)*

### _Before reading this page, it is recommended to read [Actors](Actors) first._

# Creating a Party Member
Party members are classes that define information for characters that can be a part of the mod's party. All party member files should be located in `scripts/data/party`. Party member files should extend the global `PartyMember` class.

The following is a list of values that can be defined for PartyMember. Some values for party members get saved to the save file, and can be updated through gameplay. These fields will be specified.

`name`: The string Kristal uses when displaying the name of this party member.  
`level`: The current level of the player. Saved to the save file.  
`title`: Used by the overworld menu to describe the party member. Saved to the save file.  
`soul_priority`: A number indicating which character the soul will originate from when it animates. The party member with the highest number will be the character the soul originates from.  
`has_act`, `has_spells`: Booleans that represent whether the party member can act or use spells.  
`has_xact`: Whether the party member will have an X-Action in their spells menu.  
`xact_name`: The name of the default X-Action displayed in battles for the party member.  
`stats`: A table representing the base stats for the party member. Contains the fields `health`, `attack`, `defense`, and `magic`. Saved to the save file.  
`health`: The current health of the party member. Saved to the save file.  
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

Additionally, since PartyMembers are used throughout gameplay, some values for them need to be defined via functions instead of setting variables so that it updates the game correctly. The following are functions that should be used during initiation to define these kinds of values:

`setActor(actor)`: Sets the party member's Actor. `actor` can be either a string referring to an actor ID, or an Actor instance.  
`setLightActor(actor)`: Sets an Actor for the party member to be used during light world rooms. `actor` can be either a string referring to an actor ID, or an Actor instance.  
`addSpell(spell)`: Adds a [spell](Items-and-Spells#defining-a-spell) to the party member's spell list. `spell` can be either a string referring to a spell ID, or a Spell instance.  
`setWeapon(item)`: Sets the party member's current equipped weapon to the specified item. `item` can be either a string referring to an item ID, or an Item instance.  
`setArmor(i, item)`: Sets the party member's specified armor slot to the specified item. `item` can be either a string referring to an item ID, or an Item instance.  

Functions that can be overridden for PartyMembers include:

`getTitle()`: Returns the title used in the overworld menu. By default, returns `level` + `title`.  
`getGameOverMessage()`: Returns dialogue used for the game over screen. By default, returns `gameover_message`.  
`onAttackHit(enemy, damage)`: Called when the party member damages an enemy. `enemy` refers to the [EnemyBattler](Battlers-and-Enemy-Creation#creating-an-enemy) that was damaged, and `damage` is the amount of damage dealt.  
`onLevelUp(level)`: Called when the party member levels up. `level` is the new level they are at.  
`onPowerSelect(menu)`: Called when the party member's Power menu is hovered over in the overworld menu. `menu` is the current Menu instance.  
`onPowerDeselect(menu)`: Called when the party member's Power menu stops being hovered over in the overworld menu. `menu` is the current Menu instance.  
`drawPowerStat(index, x, y, menu)`: Called every frame for each stat in the party member's Power menu. `index` refers to the index of the stat, `x` and `y` refer to the position of the text, and `menu` is the current Menu instance.  

# Using Functions
Party members are used by `Game.party`, which is a table referring to a list of the current party members. You can get a specific party member by calling `Game:getPartyMember(id)`, where `id` is a string referring to a party member ID. Other objects can also have a variable that refers to their personal PartyMember instance, as a method of storing data about themself. [PartyBattlers](Battlers-and-Enemy-Creation#partybattlers-and-enemybattlers), for example, have a `chara` variable that refers to their PartyMember instance. Overworld [characters](World-Objects#characters) don't currently have a way to access their PartyMember; this will be implemented in the future.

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