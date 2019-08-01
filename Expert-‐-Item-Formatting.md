**Warning:** This information is intended for advanced users. Proceed with caution!

When you create and save a quest, Quests remembers this in one of two ways: as a List or as an ItemStack. Although it is not recommended to edit quests.yml manually, this information may be useful for rare situations such as fixing a broken file or [updating from older versions of Quests](https://github.com/PikaMug/Quests/wiki/Ye-Ol'-Legacy-Documentation).

If you are ever unsure about whether or not your edits are correct, or you receive errors on startup, try using an online YAML parser to check your quests file. One such parser can be found [here](http://yaml-online-parser.appspot.com/).

## List

Here is an example of Quests saving the data from a quest Stage in a list.

````
break-block-names:
  - stone
break-block-amounts:
  - 10
break-block-durability:
  - 1
````

The name can be nearly any Material name from [this page](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html), except for a select few. For example, prior to MC 1.13, WOOD_DOOR would not work as it refers to the item, not the block (use WOOD**EN**_DOOR for this). Note that using a quests.yml made during MC 1.12 or earlier may require updating item names. For example, WOOD_DOOR was changed to OAK_DOOR for MC 1.13. You can see the full list of name changes [here](https://minecraft.gamepedia.com/1.13/Flattening#Block_and_Item_IDs).

The amount simply refers to the number of blocks and the durability determines which variation of the block is affected (in this case, a data value of '1' indicates Granite rather than Stone, which would be '0'). Durability is unused on MC 1.13 and above.

Such lists are also used for mob and location data, among other things.

## ItemStack

Here is an example of Quests saving the data from a quest Reward in an ItemStack.

````
items:
  - name-DIAMOND_SWORD:amount-1:enchantment-Sharpness 3:enchantment-Looting 2:displayname-Eviscerator:lore-It is said that this sword is:lore-so sharp that it can cut through:lore-obsidian.
````

While this may look daunting, it is easier to read when broken down. Each part is made of a _key_ and a _value_, all of which are separated by colons (':'). Note that as of Quests 3.2.5, you may use colons in your item lore. However, you _cannot_ use the value of the `charSemi` string in your language file, which is a semicolon (';') by default. If you wish to use semicolons in lore, you must change the `charSemi` value to something that you do not intend to ever use, or risk breaking your quests.yml file.

Back to the example: The first key/value pair describes the item name, designated by the leading "name-" key. The value is "DIAMOND_SWORD", which, as you might have guessed, informs Quests that this item is a Diamond Sword. Next we have the "amount-" of items involved in this ItemStack, followed by any enchantments placed on the it. The "displayname-" is the same as what you would get if you renamed an item with a Name Tag - just a custom name for the item. Finally, any lore associated with the item is saved with each "lore-" key representing a new line of lore.

You may also see a "data-" key on some items. This is also known as the damage or durability value and is used throughout Quests (and Minecraft) to determine the variation of an item. For example, a data value 1 on Coal will give Charcoal instead, because Charcoal is just Coal with a damage value of 1. It may also be used to state the amount of damage to a weapon or tool (hence the aka, damage value). Here's an example:

````
items:
  - name-DIRT:amount-3:data-2:displayname-Spectacular Dirt:lore-Top notch topsoil!
````