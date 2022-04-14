*Relevant files: [item.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/game/scripts/item.lua), [spell.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/game/scripts/spell.lua), [inventory.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/game/inventory.lua)*

# Types of Items
There are multiple kinds of items available to make in Kristal. These types are `armors`, `weapons`, `items`, and `key`, and their files go in `scripts/data/items/[type]`, with `[type]` being one of the four mentioned. All items are created by extending the global `Item` class.

The following variables can be defined when creating the item:

`name`: The name that displays in menus.  
`type`: A string, being either `item`, `key`, `weapon`, or `armor`.  
`icon`: The sprite path used for the item's icon, if it's an equippable item.  
`effect`: A brief description of the item, used in battles.  
`shop`: A brief description of the item, used in shops.  
`description`: The description used in the overworld menu.  
`buy_price`: The price the item can be bought for in shops.  
`sell_price`: The price the item can be sold for in shops. If `sell_price` is 0, the object cannot be sold.  
`target`: If the item is consumable, describes who the item affects, being either `party`, `enemy`, `noselect`, or `none`/`nil`.  
`usable_in`: If the item is consumable, describes where the item can be used, being either `world`, `battle`, `all`, or `none`/`nil`.  
`result_item`: If defined, then the item will transform into the item with this ID when consumed.  
`instant`: If true, then if the item is consumed in battle, it will occur instantly, without describing the action.  
`bonuses`: A table of values, with indexes referring to stat names (either `defense`, `attack`, or `magic`), and values referring to the change the item gives.  
`bonus_name`: An extra name that can be used for another bonus (such as Cuteness).  
`bonus_icon`: The sprite path used for the bonus name's icon.  
`can_equip`: A table of values, with indexes referring to party member IDs, and values being a boolean determining whether the party member can equip it. For armors, this defaults to true for every party member; for weapons, this defaults to false for every party member.  
`reactions`: A table of values, with indexes referring to party member IDs, and values being either a string, or another table. When it's a string, the associated party member will display this dialogue when given the item. When it's a table, the table must follow the same format as this table, with indexes being party IDs; when the associated party member is given the item, each party member will display their dialogue from this table.  

In order for items (particularly consumables) to perform actions, functions must be overridden so they have behavior that gets run at certain events. All functions that occur during battles for items have the arguments `user` and `target`. `user` is the PartyBattler that is using the item, and `target` will be either a PartyBattler, an EnemyBattler, or `nil`, depending on what the item's `target` is. (Note that PartyBattler is not the same as PartyMember; the [Battlers page](Battlers-and-Enemy-Creation#partybattlers-and-enemybattlers) clarifies the difference between these.) The functions that are available for being called and overridden are:

`getName()`, `getDescription()`, `getBattleDescription()`, `getBuyPrice()`, `getSellPrice()`, `getStatBonuses()`, `getBonusName()`, `getBonusIcon()`, `getReactions()`: Called to retrieve values. By default, returns their respective values.  
`getShopDescription()`: Called to retrieve the item's shop description. By default, it returns a string combining the type of item it is, and its `shop` variable.  
`onBattleUse(user, target)`: Called when the item is consumed in battle.  
`onBattleSelect(user, target)`: Called when the item is selected for use in battle.  
`onBattleDeselect(user, target)`: Called when the item selection is undone in battle.  
`getBattleText(user, target)`: Returns a string used when the item is consumed in battle.  
`onEquip(character)`: Called when the item is equipped to a party member. `character` refers to a PartyMember instance, since this function is called in the overworld.  
`onWorldUse(character)`: Called when the item is consumed in the overworld.  
`applyGoldBonus(gold)`: Returns how much gold the party will earn from a battle, taking in the current amount they'll receive as an argument. Useful if items affect how much gold the party should receive.  
`canEquip(chara, slot_type, slot_index)`: Whether the specified party member is able to equip the item. `chara` is the [PartyMember](Party-Members) instance that is attempting to equip the item, `slot_type` is a string referring to the type of item it is, and `slot_index` is a number referring to the slot the item is being applied to. This function is sometimes called without `slot_type` or `slot_index` being passed in. By default, if the item is an armor, it will return true for all party members that do not specify otherwise; if the item is a weapon, it will return false for all party members unless specified otherwise.  
`getReaction(user, reactor)`: Returns the reaction a party member will have to another party member using an item. `user` is the ID of the party member using the item, and `reactor` is the ID of the party member that is reacting. By default, returns a string based on `getReactions()`.  
`getTypeName()`: Returns a string describing the type of the item. By default, it returns `Item`, `Key Item`, `Weapon`, or `Armor` if its type is one of those four, or `Unknown` otherwise.  

Additionally, there exists an extension of `Item` called `HealItem`. This functions the same as `Item`, but has an extra variable called `heal_amount` that heals the target of the item by that amount of health. Useful as shorthand for making healing consumables.

# Default Items

Kristal has implemented many of Deltarune's items as items available for any mod to use. These item IDs are globally available, and can be used by anything that refers to items:

### Items
`dark_candy`, `darkburger`, `dd_burger`, `glowshard`, `manual`, `revivemint`, `tensionbit`

### Key items
`cell_phone`

### Weapons
`mane_ax`, `red_scarf`, `snow_ring`, `wood_blade`

### Armors
`amber_card`, `royal_pin`, `silver_watch`

# Inventory
The Inventory is a class that keeps track of all items the party has for a save file. `Game.inventory` is a global reference to the current save file's inventory, and the default inventory of a mod can be set in the [mod.json](Mod-Information#modjson-and-modlua). Inventory is split up into 4 tables (called storages), each correlating to a type of item: `item`, `key`, `weapon`, and `armor`.

Inventory has the following functions available for usage:

`addItem(item, index)`: Adds an item to the inventory, putting it in the appropriate storage, if the storage is not full. `item` can be either an Item instance, or a string referring to the ID of an item. If `index` is defined, it will insert the item into that specific index; otherwise, it'll insert into the first open index. Returns whether the item was successfully added.  
`addItemTo(storage, item, index)`: Adds an item to the specified storage if it's not full, with the same rules as `addItem()`. Returns whether the item was successfully added.  
`removeItem(storage, index)`: Removes the item at the specified index from the specified storage. Returns the removed item if successful.  
`replaceItem(storage, item, index)`: Replaces the item at the specified index with a new item. `item` can be either an Item instance, or a string referring to the ID of an item. `storage` is optional if `item` is an Item instance. Returns whether the replacement successful, and the original item if it was.  
`getItem(storage, index)`: Returns the item at the specified index from the specified storage.  
`isFull(storage)`: Returns whether the specified storage is full.  
`tryGiveItem(item)`: Adds the item to the appropriate storage if it's not full. Returns whether the item was successfully added, as well as a string depending on success. The string can be one of two possibilities:
* If successfully added: `"* ([ITEM NAME] was added to your [ITEM LOCATION].)"`  
* If failed to add: `"* (You have too many [ITEM LOCATION] to take [ITEM NAME].)"`  

# Defining a Spell
Spells are created by extending the global `Spell` class, very similarly to items. The following are fields that `Spell` can take:

`name`: The name that displays in menus.  
`effect`: A brief description of the spell, used in battles.  
`description`: The description used in the overworld menu.  
`cost`: The TP cost of the spell.  
`target`: A string representing the side of the battle this spell effects, either `party`, `enemy`, or `none`. If `party` or `enemy`, then selecting the spell will bring up the respective party member / enemy select menu; otherwise, it is assumed the spell doesn't target a specific object.  
`tags`: A table of strings, listing properties of the spell. These tags can be checked by code in other places, to apply effects to certain kinds of spells. Example tags used in Kristal's code are `rude`, `ice`, and `spare_tired`. If a spell has the `spare_tired` tag, it will be highlighted when an enemy is tired.  

Similarly to items, all spells have `user` and `target` variables, referring to PartyBattlers or EnemyBattlers. Functions that can be overridden or called include:

`getCastMessage(user, target)`: Text that's used when the spell is cast.  
`onCast(user, target)`: Code that gets run when the spell is cast. This is where you would want to handle the effects of the spell, such as damage or healing.  
`hasTag(tag)`: Returns whether the spell has the specified tag.  