Item is mostly just a wrapper for ItemStack and ItemMeta allowing easier editing of Items.

# Package
carslo.mods.custom_content_api.ItemSystem

# Properties

## itemStack
The Item use for editing.\
Type: [org.bukkit.inventory.ItemStack](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html)\
Getter: public\
Setter: private

## itemMeta
The ItemMeta of [Item.itemStack](#itemstack).\
Type: [org.bukkit.inventory.meta.ItemMeta](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/meta/ItemMeta.html)\
Getter: public, returns the `ItemMeta` of itemStack\
Setter: protected, Sets the `ItemMeta` of itemStack

## persistentDataContainer
The PersistentDataContainer of [Item.itemStack](#itemstack).\
Type: [org.bukkit.persistence.PersistentDataContainer](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/persistence/PersistentDataContainer.html)\
Getter: public, Returns the `PersistentDataContainer` of itemMeta

## type
The Material of the Item.\
Type: [org.bukkit.Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/material/package-summary.html)\
Getter: public, Returns `itemStack.type`\
Setter: public, Sets `itemStack.type`

## displayName
The Name of the Item.\
Type: [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)\
Getter: public, Returns `itemMeta.displayName`\
Setter: public, Sets `itemMeta.displayName`

## lore
The Description of the Item.\
Type: [List](https://kotlinlang.org/docs/collections-overview.html#list)\<[String](https://kotlinlang.org/docs/strings.html)\>\
Getter: public, Returns `itemMeta.lore`\
Setter: public, Sets `itemMeta.lore`

# Methods

## Constructors

### Item(ItemStack item)
Create an Item with an ItemStack.\
item: [org.bukkit.inventory.ItemStack](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemStack.html) The ItemStack to use.

### Item(Material item)
Create an Item with a Material.\
item: [org.bukkit.Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/material/package-summary.html) The Material to use.