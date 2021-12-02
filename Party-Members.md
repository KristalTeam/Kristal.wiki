### _Before reading this page, it is recommended to read [Actors](Actors) first._

# Creating a Party Member
Party members are special actors that the player can control. They do a lot more than actors do by default, and as such, making one is slightly more complicated than making an actor. Party members are made through making an instance of the PartyMember class.

All party member files should be located in `scripts/data/party`. These files are similar in structure to actor files, but you return a PartyMember class instance instead of a table. The `Init` function for PartyMember takes a single table as an argument, with that table containing all of the important information for the unique party member. You can use Lua's syntax `Function{...}` to make this simple:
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
`title`: Used by the overworld menu to describe the party member. Saved to the save file.  
`color`: Color used by the action bar and HP bar in battles.  
`dmg_color`: Color used for the numbers when attacking enemies.  
`fightbar_color`: Color used by the bar that appears for determining damage to an enemy.  
`menu_icon`: Path to the sprite used to represent the party member in the Equip / Power overworld menus.  
`head_icons`: Path to the sprite used as the icon in battle UI.  
`name_sprite`: Path to the sprite used for the name of the party member in battle UI.  
`has_act`, `has_spells`: Booleans that represent whether the party member can act or use spells.  
`spells`: A table of strings, each referring to a spell ID (see [Spells](Items-and-Spells#defining-a-spell) for more detail). Saved to the save file.  
`stats`: A table representing the base stats for the party member. Contains the fields `health`, `attack`, `defense`, and `magic`. Saved to the save file.  
`weapon_icon`: Path to the sprite used for the weapon type for this party member.  
`equipped`: A table representing the default equipment the party member starts with. Contains `weapon`, a string referring to a weapon ID, and `armor`, a table of IDs of armor. (See [Items](Items-and-Spells#types-of-items) for more detail.) Saved to the save file.  
`vars`: A table of any arbitrary fields, used for storing extra data about the party member for gameplay. Saved to the save file.