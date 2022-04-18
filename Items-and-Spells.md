*Relevant files: [item.lua](https://github.com/KristalTeam/Kristal/blob/main/src/engine/game/common/data/item.lua), [spell.lua](https://github.com/KristalTeam/Kristal/blob/main/src/engine/game/common/data/spell.lua), [inventory.lua](https://github.com/SylviBlossom/kristal/blob/main/src/engine/game/inventory.lua)*

# Types of Items
There are multiple kinds of items available to make in Kristal. These types are `armor`, `weapon`, `item`, and `key`, and their files go in `scripts/data/items/[type]`, with `[type]` being one of the four mentioned. All items are created by extending the global `Item` class.

The following variables can be defined when creating the item:

`name`: The name that displays in menus.  
`type`: A string, being either `item`, `key`, `weapon`, or `armor`.  
`icon`: The sprite path used for the item's icon, if it's an equippable item.  
`effect`: A brief description of the item, used in battles.  
`shop`: A brief description of the item, used in shops.  
`description`: The description used in the overworld menu.  
`buy_price`: The price the item can be bought for in shops.  
`sell_price`: The price the item can be sold for in shops.  
`can_sell`: Whether the item is able to be sold in shops.  
`target`: A string defining who would be targeted by using the item. Options are: `ally`, referring to a single party member; `party`, referring to every party member; `enemy`, referring to a single enemy in a battle; `enemies`, referring to every enemy in a battle; and `none`, which means the player cannot select a target. Defaults to `none`.  
`usable_in`: If the item is consumable, describes where the item can be used, being either `world`, `battle`, `all`, or `none`. Defaults to `all`.  
`result_item`: If defined, then the item will transform into the item with this ID when consumed.  
`instant`: If true, then if the item is consumed in battle, it will occur instantly, without describing the action.  
`bonuses`: A table of values, with indexes referring to stat names (either `defense`, `attack`, or `magic`), and values referring to the change the item gives.  
`bonus_name`: An extra name that can be used for another bonus (such as Cuteness).  
`bonus_icon`: The sprite path used for the bonus name's icon.  
`can_equip`: A table of values, with indexes referring to party member IDs, and values being a boolean determining whether the party member can equip it. For armors, this defaults to true for every party member; for weapons, this defaults to false for every party member.  
`reactions`: A table of values, with indexes referring to party member IDs, and values being either a string, or another table. When it's a string, the associated party member will display this dialogue when given the item. When it's a table, the table must follow the same format as this table, with indexes being party IDs; when the associated party member is given the item, each party member will display their dialogue from this table.  

In order for items (particularly consumables) to perform actions, functions must be overridden so they have behavior that gets run at certain events. All functions that occur during battles for items have the arguments `user` and `target`. `user` is the PartyBattler that is using the item, and `target` will be either a PartyBattler, an EnemyBattler, or `nil`, depending on what the item's `target` is. (Note that PartyBattler is not the same as PartyMember; the [Battlers page](Battlers-and-Enemy-Creation#partybattlers-and-enemybattlers) clarifies the difference between these.) The functions that are available for being called and overridden are:

`getName()`, `getDescription()`, `getBattleDescription()`, `getBuyPrice()`, `getSellPrice()`, `getStatBonuses()`, `getBonusName()`, `getBonusIcon()`, `getReactions()`, `isSellable(): Called to retrieve values. By default, returns their respective values.  
`getShopDescription()`: Called to retrieve the item's shop description. By default, it returns a string combining the type of item it is, and its `shop` variable.  
`hasResultItem()`: Returns whether the item has `result_item` defined.  
`createResultItem()`: Returns a new Item instance based on `result_item`.  
`onBattleUse(user, target)`: Called when the item is consumed in battle.  
`onBattleSelect(user, target)`: Called when the item is selected for use in battle.  
`onBattleDeselect(user, target)`: Called when the item selection is undone in battle.  
`onWorldUpdate(chara, dt)`: Called every frame during overworld gameplay, if the item is equipped to a party member. `chara` is the [Character](World-Objects#characters) instance that has the item equipped, and `dt` is the amount of time since the last update.  
`onBattleUpdate(battler, dt)`: Called every frame during battle gameplay, if the item is equipped to a party member. `battler` is the [PartyBattler](Battlers-and-Enemy-Creation#partybattlers-and-enemybattlers) instance that has the item equipped, and `dt` is the amount of time since the last update.  
`getBattleText(user, target)`: Returns a string used when the item is consumed in battle.  
`onEquip(character)`: Called when the item is equipped to a party member. `character` refers to a PartyMember instance, since this function is called in the overworld.  
`onWorldUse(character)`: Called when the item is consumed in the overworld.  
`applyGoldBonus(gold)`: Returns how much gold the party will earn from a battle, taking in the current amount they'll receive as an argument. Useful if items affect how much gold the party should receive.  
`canEquip(chara, slot_type, slot_index)`: Whether the specified party member is able to equip the item. `chara` is the [PartyMember](Party-Members) instance that is attempting to equip the item, `slot_type` is a string referring to the type of item it is, and `slot_index` is a number referring to the slot the item is being applied to. This function is sometimes called without `slot_type` or `slot_index` being passed in. By default, if the item is an armor, it will return true for all party members that do not specify otherwise; if the item is a weapon, it will return false for all party members unless specified otherwise.  
`getReaction(user, reactor)`: Returns the reaction a party member will have to another party member using an item. `user` is the ID of the party member using the item, and `reactor` is the ID of the party member that is reacting. By default, returns a string based on `getReactions()`.  
`getTypeName()`: Returns a string describing the type of the item. By default, it returns `Item`, `Key Item`, `Weapon`, or `Armor` if its type is one of those four, or `Unknown` otherwise.  
`setFlag(flag, value)`: Sets a save data flag for the item to the specified value.  
`addFlag(flag, amount)`: Adds to the value stored to the specific flag.  
`getFlag(flag, default)`: Gets a save data flag for the item, returning `default` if the flag doesn't exist.  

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
The Inventory is a class that keeps track of all items the party has for a save file. `Game.inventory` is a global reference to the current save file's inventory, and the default inventory of a mod can be set in the [mod.json](Mod-Information#modjson-and-modlua). Inventory has 5 tables, called "storages", by default: `items`, `key_items`, `weapons`, `armors`, and `storage`. The first 4 contain their respective items, and `storage` is an extra table where consumable items will go if the `items` storage is full.  

Inventory has the following variables and functions available for usage:

`storages`: A table of tables, each defining a storage in the player's inventory.  
`storage_enabled`: Whether the `storage` storage will be used when the `items` storage is full. By default, true if the mod's `chapter` is greater than 1.  

`addItem(item)`: Adds an item to the inventory, putting it in the appropriate storage, if the storage is not full. `item` can be either an Item instance, or a string referring to the ID of an item. Returns the item if it was succesfully added, and `nil` otherwise.  
`addItemTo(storage, item, allow_fallback)`, `addItemTo(storage, index, item, allow_fallback)`: Adds an item to the specified storage if it's not full. `storage` is either a storage table or a string referring to the ID of a storage, `index` is an optional value specifying which index the item should be added to (defaulting to the first open slot), `item` is either an Item instance or a string referring to the ID of the item to add, and `allow_fallback` is a boolean determining whether the item should be allowed to go to the specified storage's backup storage if it's failed to be added. Returns the item if it was successfully added, and `nil` otherwise.  
`removeItem(item)`: Removes the specified item from the inventory. `item` is either an Item instance or a string referring to an item ID to be removed from the inventory. Returns the item if it was successfully removed, and `nil` otherwise.  
`removeItemFrom(storage, index)`: Removes the item found in the specified storage at the specified index. `storage` is either a storage table or a string referring to the ID of a storage, and `index` is the index to remove the item from. Returns the item if it was successfully removed, and `nil` otherwise.  
`setItem(storage, index, item)`: Sets the specified index in the specified storage to the item, overwriting the previous item there if one existed. `storage` is either a storage table or a string referring to the ID of a storage, `index` is the index of the storage to set, and `item` is either an Item instance or a string referring to an item ID. Returns the item. If `item` is not defined, it will set the specified storage slot to be empty.  
`getItemIndex(item)`: Gets the index the specified item takes in the inventory if it exists. `item` is either an Item instance or a string referring to an item ID. Returns the storage table and index the item was found at, if it exists, and `nil` otherwise.
`replaceItem(item, new)`: Replaces the specified item with a new item. `item` is either an Item instance or a string referring to an item ID of an item in the inventory, and `new` is either an Item instance or a string referring to an item ID to replace the old `item` with.  
`swapItems(storage1, index1, storage2, index2)`: Swaps the items at the specified storages and indexes. `storage1` and `storage2` are either storage tables or strings referring to the IDs of storages, and `index1` and `index2` are the indexes of the items to swap.  
`getItem(storage, index)`: Returns the item at the specified storage and index. `storage` is either a storage table or a string referring to the ID of a storage, and `index` is the index of the storage to check.  
`hasItem(item)`: Returns whether the inventory has the specified item in any of its storages. `item` is either an Item instance or a string referring to an item ID.  
`isFull(storage, allow_fallback)`: Returns whether the specified storage and its fallback storage is full. `storage` is either a storage table or a string referring to the ID of a storage, and `allow_fallback` determines whether the storage should check fallback storages too.  
`getItemCount(storage, allow_fallback)`: Returns the number of items in the specified storage and its fallback storage. `storage` is either a storage table or a string referring to the ID of a storage, and `allow_fallback` determines whether the storage should check fallback storages too.  
`getFreeSpace(storage, allow_fallback)`: Returns how many empty spaces are in the specified storage and its fallback storage. `storage` is either a storage table or a string referring to the ID of a storage, and `allow_fallback` determines whether the storage should check fallback storages too.  
`getStorage(type)`: Returns the storage table for the specified ID.  
`getDefaultStorage(type)`: Returns the storage table used for the specified item type.  

# Defining a Spell
Spells are created by extending the global `Spell` class, very similarly to items. The following are fields that `Spell` can take:

`name`: The name that displays in menus.  
`cast_name`: The name used by default in `getCastMessage()`. If undefined, `getCastMessage()` will just use `name` in full uppercase.  
`effect`: A brief description of the spell, used in battles.  
`description`: The description used in the overworld menu.  
`cost`: The TP cost of the spell.  
`target`: A string defining who would be targeted by using the item. Options are: `ally`, referring to a single party member; `party`, referring to every party member; `enemy`, referring to a single enemy in a battle; `enemies`, referring to every enemy in a battle; and `none`, which means the player cannot select a target. Defaults to `none`.  
`tags`: A table of strings, listing properties of the spell. These tags can be checked by code in other places, to apply effects to certain kinds of spells. Example tags used in Kristal's code are `rude`, `ice`, and `spare_tired`. If a spell has the `spare_tired` tag, it will be highlighted when an enemy is tired.  

Similarly to items, all spells have `user` and `target` variables, referring to PartyBattlers or EnemyBattlers. Functions that can be overridden or called include:

`getName()`, `getCastName()`, `getDescription()`, `getBattleDescription()`: Called to retrieve their associated values.  
`getTPCost(chara)`: Called to retrieve the TP cost of the spell. `chara` is the [PartyMember](Party-Members) instance using the spell.  
`getCastMessage(user, target)`: Text that's used when the spell is cast. Returns a combination of the user's name and `getCastName()`.  
`hasTag(tag)`: Returns whether the spell has the specified tag.  
`onCast(user, target)`: Code that gets run when the spell is cast. This is where you would want to handle the effects of the spell, such as damage or healing.  