# Defining a Spell
Spells are created similarly to [party members](Party-Members), where you create an instance of the Spell class, passing in a table of data, and return it. However, unlike party members, spells need functions overridden for them; thus, you'll want to save the instance as a variable. A basic spell file looks something like this:

```lua
local spell = Spell{
  ...
}

function spell:getCastMessage(user, target)
    return "* "..user.chara.name.." cast Spell!"
end

return spell
```

The following are fields that the table can contain:

`id`: The ID of the spell, used by party members.  
`name`: The name that displays in menus.  
`effect`: A brief description of the spell, used in battles.  
`description`: The description used in the overworld menu.  
`cost`: The TP cost of the spell.  
`target`: A string representing the side of the battle this spell effects, either `party`, `enemy`, or `none`. If `party` or `enemy`, then selecting the spell will bring up the respective party member / enemy select menu; otherwise, it is assumed the spell doesn't target a specific object.  
`pacify`: Will cause the spell to be suggested if an enemy is tired.  

All functions that can be overridden for spells have the arguments `user` and `target`. `user` is the PartyBattler that is casting the spell, and `target` will be either a PartyBattler, an EnemyBattler, or `nil`, depending on what the spell's target is. (Note that PartyBattler is not the same as PartyMember; the [Enemies page](Enemies#overridable-functions) clarifies the difference between these.)

Functions that can be overridden include:

`getCastMessage(user, target)`: Text that's used when the spell is cast.  
`onCast(user, target)`: Code that gets run when the spell is cast. This is where you would want to handle the effects of the spell, such as damage or healing.  