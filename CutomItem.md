CustomItem adds functionality to [Item](https://github.com/Cardlo45/Custom-Conten-API/wiki/Item)

# Package
package carslo.mods.custom_content_api.ItemSystem

# Properties

## customID
The Custom ID of the Item. Saved in the PersistentDataContainer.\
Type: [String](https://kotlinlang.org/docs/strings.html)\
Getter: public\
Setter: public

## itemVersion
The Version of the Item. Used to Updated Inventory Items in case of changes. Saved in the PersistentDataContainer.\
Type: [Int](https://kotlinlang.org/docs/numbers.html#integer-types)\
Getter: public\
Setter: public

# Methods

## Constructors

### CustomItem(ItemStack item)
Create an CustomItem with an ItemStack.\
item: [org.bukkit.inventory.ItemStack](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html) The ItemStack to use.

### CutomItem(Material item)
Create an CustomItem with a Material.\
item: [org.bukkit.Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/material/package-summary.html) The Material to use.